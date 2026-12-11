# ChromeForge — Analysis

## Challenge
- PWN, 1000 pts (dynamic; 500 at first solve), instance: `nc 20.124.118.133 6000`
- Files: Google Drive folder → `chromeforge.zip` (212 MB) — CEF app + service
- desc: headless Chromium renders submitted HTML → PDF returned. Secret lives in
  "the browser's own process" (back office); renderer↔browser talk through
  "one narrow hatch"; renderer "trusted to ask only for what it's allowed to see".
  Forge a document that makes the printout carry the secret.

## Service (`service/serve.py`)
- socat → serve.py: PoW (sha256, 24 bits), then base64 HTML (<=512KB), then it:
  - writes `in.html` to temp dir, env: `FORGE_FLAG=<flag>`, `FORGE_HTML_FILE`,
    `FORGE_OUT=out.pdf`, `FORGE_CACHE`
  - runs `xvfb-run -a ./forge` cwd=Release, timeout 60s
  - returns base64 of out.pdf
- Flag is NOT on disk — it's an env var of the `forge` (browser) process.
- "The flag is not on disk and not reachable from JS." (banner)

## Dockerfile
- ubuntu:24.04, user `forge`, FORGE_RELEASE=/opt/forge/Release.

## The binary (`Release/forge`)
- ELF x86-64 PIE, **stripped**, 748 KB — thin CEF wrapper; libcef.so is stock CEF
  (272 MB). Same binary used for browser + renderer processes (CEF-style).
- Key strings:
  - `__forge` JS bridge in renderer; demo page (data: URL, "ChromeForge phase1"):
    ```js
    let h=__forge.open(8);
    __forge.store(h,0,42.5); __forge.store(h,3,7.0);
    let a=__forge.load(h,0), b=__forge.load(h,3);
    __forge.seal(h);
    try{__forge.store(h,99,1.0);}catch(e){oob=''+e;}
    r='ping='+__forge.ping()+' load0='+a+' load3='+b+' store99='+oob;
    ```
  - Bridge API docs string: `open(n:uint)`, `store(h:int,i:uint,x:number)`,
    `load(h:int,i:uint)`, `seal(h:int)`, `reopen(h:int)`, (ping)
  - IPC message names: `forge.sync`, `forge.sync.reply`, `forge.print`,
    `forge.cfg`, `forge.cfg.reply`
  - `bad handle` error string; `/forge_cache`, `FORGE_CACHE`, `/out.pdf`
  - `window.__forgeReply={index:...}` and something like `__forgeMerge` / second
    reply var `window.__forgeReply` variant — need decompile to confirm.
- Reads env: FORGE_FLAG, FORGE_HTML_FILE, FORGE_OUT, FORGE_CACHE.

## Ghidra decompile results (decomp @ /tmp/ghidra_cf/decomp_all.c, base 0x100000)

### Renderer V8 handler (FUN_0011faf0) + OnContextCreated (FUN_0011c430)
- `__forge` object registered in every V8 context, methods:
  ping/open/store/load/seal/grow/clear/reopen/close/query/dispatch/finish.
- Handler state object (0x3218 B): 0x200 handle slots @ +8 (stride 0x18),
  0x200 busy bytes @ +0x3008, `pending` ptr @ +0x3208.
- Handle struct {int state(1=open,2=sealed); int seal_count; uint length; uint capacity; double* data}
- open(n): n in 1..0x10000, malloc(n*8) zeroed, length=capacity=n.
- store/load: bound check **index < length** (NOT capacity!). State 1 or 2 both OK.
- **BUG (seal trim)**: seal requires state==1; seal_count<6 → count++ else TRIM:
  scan data[0..length) for last nonzero idx → trim = max(idx+1,1);
  `realloc(data, trim*8)`, capacity=trim — **length stays unchanged**.
  → after 7th seal, indices [capacity, length) are OOB read/write doubles.

### query/dispatch — the "narrow hatch" (asm 0x20a9c-0x20aee)
- `query(i:uint)`: `if (i > 7) → "config index out of range"` (renderer-side ONLY);
  lazy `pending = malloc(0x1000)`; pending[0]=i; pending[1]=ck=(u32(P)+0x9e3779b9)^i;
  **returns P (raw pointer bits of pending) as a double** (`movsd xmm0,[rbp+0x3208]` →
  cef_v8_value_create_double).
- `dispatch()`: validates `pending[1] == (u32(P)+0x9e3779b9) ^ pending[0]`, then
  frame->SendProcessMessage(PID_BROWSER, "forge.cfg" {int index=pending[0]}).
- `finish()`: sends "forge.print" (only print trigger; browser prints once to
  FORGE_OUT via CefPrintToPdf, FUN_0011ddb0, deferred via UI task FUN_0011e1e0).

### Browser process
- Config table FUN_0011b8c0 (lazy, on first forge.cfg): calloc(0xc0)=12 entries
  stride 0x10 {char* s; int len; int tag}. Entries 0..7 visible (tag i+0xc0),
  8,9,11 decoys; **entry 10 = FORGE_FLAG** (getenv → malloc, len@0xa8, tag@0xac=0xf1a6);
  then `unsetenv("FORGE_FLAG")` — flag only lives in browser heap.
- Browser OnProcessMessageReceived FUN_0011e250:
  - "forge.cfg": `entry = index*0x10 + base`; only check `s && len<0x1001` —
    **NO index bounds check** (renderer trusted). Replies "forge.cfg.reply"
    {int index, string base64(entry bytes)} (cef_base64_encode).
  - "forge.sync" → reply "forge.sync.reply"{"CONFIG-OK-154"}.
- Renderer OnProcessMessageReceived FUN_0011ea50: on "forge.cfg.reply" executes
  `window.__forgeReply={index:N,b64:'<b64>',raw:atob('<b64>')};` in the frame.

## Exploit plan
1. `h=open(16000)` (128000 B < mmap threshold → main heap, from top).
2. `store(h,0,1.0)` (only nonzero), then 7×(seal;reopen) → capacity=1, length=16000
   → OOB r/w window [1,16000) = heap after data (freed realloc tail).
3. `P=query(0)` → pointer leak; pending={0,ck0} lands in the freed tail right
   after data (expect index ~4).
4. Scan load(h,i) for qword == (ck0<<32)|0 → offset of pending struct.
5. Write forged qword: store(h,i, f64_from_u32(10, ck10)) with ck10=(u32(P)+G)^10
   → pending={10, ck10}. (NaN edge: if ck10 >= 0x7ff00000 exponent — retry w/ shifted heap.)
6. `dispatch()` → browser reads config[10]=flag → b64 → `window.__forgeReply.raw`.
7. Poll __forgeReply, put raw flag in DOM, `finish()` → PDF → flag in printout.

## Final exploit chain (work/exploit5.html) — SOLVED ✅
1. **Drain**: 300 × `__forge.open(512)` — each malloc(0x1000) best-fit-eats every
   free chunk ≥ 0x1010, smallest first (ascending), so none survive below the tail.
2. **Window**: `h = open(16380)` (8·N < mmap threshold → main heap, from top);
   `store(h,0,1.0)`; 7 × (seal;reopen) → seal-trim bug: `realloc(data,8)`,
   capacity=1, **length stays 16380** → OOB r/w window [1,16380) doubles.
   Tail merges with top → top front = data+0x20.
3. **Leak**: `p = __forge.query(0)` → pending = malloc(0x1000) (top front,
   chunk header at idx 3 = 0x1011, struct at **idx 4**) = {0, ck0}; returns raw
   pointer P as double. ck0 = (u32(P)+0x9e3779b9)^0.
   ⚠ JS gotcha: `^0`/`^10` yield *signed* int32 — compare/store must `>>> 0`
   (first remote attempt failed exactly on this: ck0 0xe9a41fa9 negative).
4. **Forge**: `store(h, 4, u2d(10, (add32(plo,G)^10)>>>0))` — OOB write sets
   pending = {10, ck10} (checksum valid for the same buffer → dispatch accepts).
5. **Hatch**: `__forge.dispatch()` → "forge.cfg"{10} → browser: entry = 10*0x10
   + config_base, only check `ptr && len<0x1001` (renderer trusted, no bounds) →
   config[10] = FORGE_FLAG (copied from env at startup, then unsetenv'd) →
   base64 → "forge.cfg.reply" → renderer executes
   `window.__forgeReply={index:10,b64:'…',raw:atob('…')};` in our frame.
6. **Exfil**: poll `window.__forgeReply`, write raw into DOM, `__forge.finish()`
   → "forge.print" → CefPrintToPdf(FORGE_OUT) → service returns PDF → flag.

## Flag (remote, verified via b64 RFVDVEZ7…fQ== = 40 bytes)
```
DUCTF{f0rg3d_4_pdf_fr0m_br0ws3r_m3m0ry}}
```
(doubled `}}` is genuinely in the hosted FORGE_FLAG env — confirmed by the
browser process's own cef_base64_encode output.)

## Artifacts
- work/exploit5.html — final exploit (drain + window + forge + dispatch + finish)
- work/run_local.py — local repro (serve.py flow minus PoW); run_local confirmed
- work/run_remote.py — PoW (24-bit sha256) + b64 upload + PDF capture
- work/diag.html — OOB window hexdump diagnostic (used to locate pending remotely)
- Ghidra project /tmp/ghidra_cf (decomp_all.c); forge.asm objdump

## Status
- [x] Local repro → flag DUCTF{l0c4l_t3st_fl4g_123}
- [x] Remote (nc 20.124.118.133 6000) → flag captured 2026-10-26
- [ ] User submits flag (never via creds.txt per workflow)
- [ ] writeup.md after user confirmation
