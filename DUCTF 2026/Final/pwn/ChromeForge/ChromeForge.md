===============================================================================
DUCTF 2026 - ChromeForge Writeup
Category: Pwn
Points: 1000 (dynamic)
Author: Hemal
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
"Our print shop runs entirely in the browser. You hand it an HTML document, a
headless Chromium renders it exactly as written, prints the result to a PDF,
and hands that back. The PDF is the only thing that ever leaves the shop.

There's a secret in the back office — the browser's own process — that no page
we've ever served could reach. The renderer and the back office talk through
one narrow hatch, and the renderer is trusted to ask only for what it's allowed
to see.

Trust is such a fragile thing. Forge a document that makes the printout carry
something it was never meant to."

Instance: nc 20.124.118.133 6000 (24-bit sha256 proof of work, then a base64
HTML document; the service renders it with the bundled Chromium and returns a
base64 PDF).

FILES PROVIDED:
--------------
- chromeforge.zip (212 MB): custom CEF app `Release/forge` + stock `libcef.so`,
  service wrapper (`service/serve.py`, `pow.py`, `run_service.sh`), Dockerfile.

SOLUTION:
---------

1. MAP THE SERVICE

   `serve.py` writes the uploaded HTML to a temp dir and spawns
   `xvfb-run ./forge` with FORGE_FLAG (the flag), FORGE_HTML_FILE, FORGE_OUT and
   FORGE_CACHE in the environment. The flag is never written to disk — it lives
   only in the browser process (the CEF "back office"). Ghidra on the stripped
   748 KB `forge` (libcef is stock) shows it reads the env once at startup,
   stores it into an internal config table, and immediately `unsetenv`s it — so
   /proc/self/environ is a dead end. Everything must be read out of the browser
   process' heap and carried into the PDF.

2. RECONSTRUCT THE `__forge` BRIDGE

   Every renderer V8 context gets a native `window.__forge` object:
   open(n), store(h,i,x), load(h,i), seal(h), grow(h,n), clear(h), reopen(h),
   close(h), query(i), dispatch(), finish(). Stores are structs
   {state, seal_count, length, capacity, double* data} in a 512-slot table owned
   by the V8 handler. `finish()` is the only thing that triggers the print
   (browser sends itself "forge.print" -> CefPrintToPdf to $FORGE_OUT).

3. FIND THE MEMORY CORRUPTION (seal-trim)

   `seal()` requires an open store and counts seals; the first six just bump a
   counter. From the seventh seal on it "compacts": it scans data[0..length)
   for the last non-zero element, reallocs the buffer down to that index
   (minimum 1) and updates **capacity** — but never touches **length**. Since
   store()/load() bounds-check against `length` (not `capacity`), every index in
   [capacity, length) is now an out-of-bounds 8-byte read/write of raw doubles
   past the shrunken heap buffer. Sealed stores still accept store/load, so no
   reopen dance is needed afterwards.

4. FIND THE NARROW HATCH (confused deputy)

   `query(i)` is renderer-side-gated: i > 7 returns "config index out of
   range". It then lazily mallocs a 0x1000 "pending request" buffer, writes
   {index, checksum = (u32(ptr) + 0x9e3779b9) ^ index} into it — and returns
   the raw pointer of that buffer to JS as a double (a "handle" that is really
   an infoleak). `dispatch()` re-validates the checksum against the buffer it
   still points at, then sends the IPC message "forge.cfg" carrying
   pending[0] as the index. The browser-side handler computes
   `entry = index * 0x10 + config_base` and checks only
   `entry.ptr != NULL && entry.len < 0x1001` — no bounds check at all. The
   config table holds 12 entries: 0..7 are the ones the renderer is "allowed"
   to see; entry 10 is the flag. The reply comes back as "forge.cfg.reply"
   {index, base64(entry bytes)}, and the renderer executes
   `window.__forgeReply={index:N,b64:'…',raw:atob('…')};` inside our frame.

   So the plan: use the OOB write to overwrite the pending request with
   {10, valid_checksum} and let dispatch smuggle index 10 through the hatch.

5. MAKE THE HEAP DETERMINISTIC

   The pending buffer is malloc(0x1000) and lands wherever glibc best-fit
   wants; on Ubuntu 24.04 it landed in an early-heap leftover *below* the
   exploit's store, outside the forward-only OOB window. Fix: allocate 300
   throwaway stores of 512 doubles first — each malloc(0x1000) eats the
   smallest free chunk >= 0x1010, so every leftover below the eventual window
   is consumed. Then allocate the window store with open(16380): 8*N must stay
   under the 128 KB mmap threshold or the buffer leaves the main heap. After
   the 7-seal trim the freed tail merges into the top chunk, so the pending
   allocation is carved from the top front = data + 0x20 — always OOB index 4.

6. EXPLOIT (work/exploit5.html)

   - drain: 300 x `__forge.open(512)`
   - window: `h = __forge.open(16380)`, `store(h,0,1.0)`, then 7 x
     (seal; reopen) -> capacity=1, length=16380
   - leak: `p = __forge.query(0)` -> pending pointer bits as a double;
     checksum ck0 = (u32(p) + 0x9e3779b9) ^ 0; the dump at OOB index 4 shows
     {0, ck0} exactly where predicted
   - forge: `store(h, 4, u2d(10, ((u32(p)+0x9e3779b9) ^ 10) >>> 0))`
     -> pending = {10, valid checksum}
   - `__forge.dispatch()` -> browser leaks config[10] (the flag) back as base64
   - poll `window.__forgeReply`, put `raw` into the DOM, `__forge.finish()`
   - the returned PDF contains the flag

   One portability gotcha cost a remote attempt: JS `^` coerces to *signed*
   int32, so a checksum with the high bit set (0xe9a41fa9) compared unequal to
   the unsigned word read back out of the OOB window. Everything checksum- and
   index-shaped goes through `>>> 0`.

7. VERIFY

   Ran the same document locally (run_local.py, serve.py minus the PoW) against
   a test FORGE_FLAG, then remotely: PoW (~10 s), base64 upload, PDF back.
   pdftotext on the returned PDF prints the flag. The leaked base64
   (RFVDVEZ7…fQ==) decodes to 40 bytes ending in a doubled '}' — the hosted
   FORGE_FLAG really contains it; the platform accepts the single-brace form.

TOOLS USED:
-----------
- Ghidra 12.1.4 headless (decompile forge; libcef skipped as stock)
- objdump / strings for asm-level confirmation of query/dispatch/seal
- Python (pwntools-free stdlib scripts): local repro driver, PoW solver,
  remote driver (work/run_local.py, work/run_remote.py)
- pdftotext to read the returned PDF
- xvfb-run + the bundled CEF build for local reproduction

FLAG: DUCTF{f0rg3d_4_pdf_fr0m_br0ws3r_m3m0ry}
