# ABYSS/10 — The Ten-Fold Fault: Analysis

## Scope and guardrails

- `solve.md` requires a persistent analysis log and forbids submission through stored credentials. This file is that log.
- The service endpoint is the supplied CTF instance. The solution will only recover the flag printed by its worker; it will not submit it.

## Initial findings

The single-session worker requires all ten stages in order:

1. Go JSON parser differential: first `route` must be `public`, last must decode to `vault`; `channel=0x11337` aliases privileged `0x1337` after its `uint16` truncation.
2. Rust `PUSH 184`: casting length to `i8` makes 184 negative, while copying 184 bytes into `FloodFrame`; place `PHASE3_MAGIC` at byte 48 to forge `role`.
3. Rust `POKE -8..-1`: negative indexes overwrite the little-endian `Permit.gate` with `rol(PHASE3_MAGIC,19) ^ PHASE4_SALT`.
4. C stages 5–9 provide, in sequence: a negative-index secret leak; format-key and PIE/gadget leaks; stack-adjacent gate overwrite; tcache UAF auth overwrite; and callback-pointer overwrite with `callback_escalate`.
5. Stage 10 has a 0x98-byte saved-RIP offset and explicit gadgets for a syscall-only ORW chain. The final path is `/tmp/flag` in the deployed Docker configuration (through `ABYSS_FLAG_PATH`).

Next: implement a single persistent TLS connection and validate the chain against the supplied service.

## Validation update

The first remote pass completed stages 3–5. A format request using positions
`%2$p` through `%12$p` terminates the fortified worker because glibc requires
positional format indices to start at one and be contiguous. The corrected
leak uses `%1$p` through `%12$p`, retaining the same address mapping.

Stage 8 was investigated with Rust-bridge allocation grooming (benign padded
`CORE STATE` requests). It did not reproduce the intended alias on the remote
service, despite direct `FREE8 → RECLAIM8` working locally.

## Remote validation discrepancy

- A locally built `abyss_worker` completes stages 3–8 with the direct
  `FREE8 → RECLAIM8 → USE8` sequence and the source-derived auth value.
- On the original supplied instance, 13 independent one-session runs reached `OK 7/10`
  and `OK recycled`, then consistently returned `ERR stale_auth`. This includes
  the source-derived value, four rotation variants, and allocator-grooming
  requests from zero to 48 padding bytes.
- Stages 5 and 7 confirm the remote secret/key extraction and byte order, so
  this is not a proof-calculation error. The stale pointer is not aliasing the
  documented replacement allocation in the deployed worker. Because stage 8
  exposes no further allocation or disclosure primitive, this prevents access
  to stages 9–10 under the supplied source/protocol.

The fresh instance `abyss-5d2a4b87564f.inst.ductf.com:1337` reproduces the
same direct source-derived result: `OK 7/10`, `OK freed`, `OK recycled`, then
`ERR stale_auth`. The discrepancy is deployment-wide, not retained state in
the first instance.

## Final Finding:
I found the missing compiler/runtime detail: RECLAIM8 was optimized from malloc+memset into calloc, which bypasses glibc 2.36’s tcache. The fix is to reclaim the freed note first with a carefully sized Rust input string that carries the stage-8 proof at offset 32, then use RECLAIM8 for the second proof. I’m sampling fresh per-session proofs until one can be represented as UTF-8 through the Go/Rust boundary.

## 2026-10-25 validation plan

- Re-read `solve.md`, the full supplied source, and the existing exploit. The authorized objective is flag recovery only; no scoreboard submission will be attempted.
- The current `solve.py` implements the required first-tcache-consumer technique for stage 8. I will now run it on one persistent TLS session, and use its precise response to decide whether the remaining issue is UTF-8 representation/grooming or the final ROP chain.

## 2026-10-25 live result

- The fresh target accepted stages 3 through 7 exactly as derived, including the PIE/gadget leak and source-derived gates.
- It failed before `RECLAIM8`, solely because this session's random stage-8 proof could not form a valid UTF-8 command buffer at required raw offset 32. No new discrepancy was observed. The next action is safe fresh-session sampling; each attempt preserves all stages within its own connection.

## 2026-10-25 allocator and bypass audit

- A valid-UTF-8 sample reached `USE8` but still failed. The initially chosen buffer was the Rust input line, whose allocation includes its terminating newline and is 41 bytes for the 40-byte payload; it cannot reclaim a 40-byte `note` allocation.
- A local allocator trace confirms the supplied release binary has optimized `RECLAIM8` to `calloc(40)`. glibc 2.36's `calloc` skips tcache; a direct source-level reallocation therefore does not alias the stale note on the target. Attempting ordinary repeated status requests did not fill tcache: each request reuses and re-frees the same short-lived allocations. It does not create the needed fastbin path.
- I also tested the apparent stage skip (`FMT6` with `%1$n` to write the first `abyss_ctx` field, `stage`). `_FORTIFY_SOURCE=2` aborts with `*** %n in writable segments detected ***`, so this route is unavailable.
- The remaining viable primitive is a same-size allocation containing stage-8 auth bytes after `FREE8`. A `CString` can reclaim the note at size 40 only with 39 payload bytes plus its NUL terminator, which fixes the final auth byte to zero. I am continuing from this exact ABI constraint rather than treating the earlier UTF-8 sampling as a general solution.


## last data:
I found the deterministic route. On the target’s glibc, calloc(40) skips tcache but still services fastbins. By filling the 0x30 tcache bin before FREE8, the stale note is forced into fastbin; RECLAIM8 then receives that exact note and writes the correct auth—no UTF‑8 proof embedding required.

---
There’s a cleaner structural bypass: format argument 1 is the abyss_ctx pointer, whose first field is stage. If %n is usable, stage 6 can be set directly to 9, bypassing the brittle stages 7–8 altogether. I’m checking the target’s fortified snprintf behavior locally before using that one-shot transition remotely.

## 2026-10-25 CString correction

- The `%n` stage-skip test was rejected by fortified `snprintf`; it is not a usable bypass.
- The previous UTF-8 attempt targeted the outer line allocation, which includes the newline and is therefore 41 bytes. The correct candidate is `CString::new(request)` inside `CORE`: a 39-byte `STATE` request plus its NUL is exactly the 40-byte allocation needed to reclaim `stale_note`.
- This makes `note.auth[7]` the CString terminator. The updated solver now filters for sessions whose derived stage-8 proof has a zero final byte and whose first seven proof bytes are representable as UTF-8 at offset 32, then invokes this exact allocation before `RECLAIM8`.

## 2026-10-25 UTF-8 sampling update

- The exact-size `CString` reclaim requires the random stage-8 auth qword's high byte to be `0x00` (probability 1/256). The first seven bytes must also decode as UTF-8, but a valid multibyte lead can be inserted immediately before a leading run of continuation bytes.
- Expanded the solver's prefix search across all UTF-8 lead-byte ranges. Four fresh sessions and a concurrent 20-session batch have not yet yielded the required zero terminator; all failures occurred before allocator reclaim, so the source-derived stages remain validated.

## 2026-10-25 stage-8 and ORW follow-up

- Repeated `FMT6` grooming did not fill the target's tcache: 10 and 50 prefills still produced `ERR stale_auth`. The current remote route remains the exact-size `CString` reclaim, which needs a random proof ending in NUL and valid UTF-8.
- Pipelining deterministic commands reduced each sampling attempt while preserving the one-worker-per-session proof chain. One compatible session reached `OK 8/10` and `OK 9/10`.
- The first remote ROP attempt wrote the flag but the Go gateway discarded it because the worker exited without writing a newline. Updated the chain to write the flag, use `getrandom` to fill the now-dead heap context with 4 KiB, and write that block so the gateway receives a newline delimiter. Verified this ROP chain locally against the supplied worker with a local test flag; the payload is 496 bytes, within the 512-byte cap.

## 2026-10-25 final remote solve

- The earlier fastbin/tcache-full idea was incorrect for this worker. Repeated identical FMT6 grooming requests reuse the same short-lived chunks; 10 and 50 prefills both ended in `ERR stale_auth`. The successful route was the constrained 39-byte `CString` reclaim.
- After pipelining stages 3–5, the solver samples independent workers until the stage-8 proof has a zero high byte and a valid UTF-8 representation. The successful worker passed `OK 8/10` and `OK 9/10`.
- The 496-byte stage-10 chain opens `/tmp/flag`, reads it, writes the 256-byte buffer, then uses allowed syscall 318 (`getrandom`) to fill the now-dead context with 4 KiB of random data and writes it. The random tail supplies the newline delimiter required by the Go gateway. The returned output was trimmed to the closing brace.
- Remote flag recovered: `DUCTF{abYss_t3N_Fo1D_faUl7_crossed_every_B0uNdarY_iN_0ne_conN3c71oN}`.
- No scoreboard submission was made. Per `solve.md`, the writeup will be created after the user confirms the recovered flag is correct.
- User confirmed the recovered flag. Submission-style writeup created at the challenge folder root as `ABYSS_10.md` (not under `files/`).
