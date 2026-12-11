# Doomsday Ledger — Analysis

## Initial triage
- Description identifies a Latverian ledger daemon and an encrypted shard manifest (`shard_index.barf`).
- Attachment archive contains `chrono_ledger` (stripped x86-64 ELF, PIE, dynamically linked) and `shard_index.barf` (binary data).
- Protections: partial RELRO, NX enabled, no stack canary, PIE enabled.
- Remote endpoint currently supplied by user: `chal.ctfruetcsefest2k27.site:32057` (three connection attempts timed out; the previous port `30268` also timed out).

## Current work
- Remote endpoint responds with the banner and waits at `BARF-SYNC-HANDSHAKE>`.
- `chrono_ledger --diag` prints a diagnostic fallback token: `STARK-838-ILLUMINATI-AUTH`.
- Static strings show a second-stage `DOOM-ID` / `VAULT-CHALLENGE` signature exchange and `/flag.txt` / `/flag` targets.
- The main handshake is capped at 0x200 input bytes. It builds `BARF-V2:` and `VM:` prefixed strings, then validates them through a custom `BRF2` shard decoder; the later VM path contains a timeline heap-overflow error string.
- **Authentication bypass:** submitting `STARK-838-ILLUMINATI-AUTH` directly is accepted locally and selects Branch 838. Remote connectivity is currently timing out, so this has not been revalidated on the current endpoint.
- The diagnostic token is therefore the intended handshake credential; the complex shard parser is not required for the active branch.
- Mapping the interactive VM handle/register commands and finding the memory corruption primitive.

## VM and seal path findings
- Recovered the authenticated Branch-838 VM image locally: 0x551 bytes (1361 bytes). The VM dispatches at bytecode PC 0 and calls its main ledger routine at PC 0x23a.
- Traced menu choice 6: it takes a fixed branch to the `UNAUTHORIZED MEMORY FRAME` message, then returns to the menu. Handles tested so far do not change this branch.
- The VM image itself only invokes built-in operations 0x11–0x1a and 0x17–0x19; it contains no direct call to the signature verifier (0x1b) or flag reader (0x1c). Those native handlers exist in the binary, so the remaining path likely requires a VM memory/control-flow corruption.
- The signature verifier uses a hardcoded 1024-bit modulus and exponent 65537. Trial small-factor and Pollard p−1 checks did not factor the modulus; Wiener’s small-private-exponent attack also did not recover a key.
- Confirmed the input helper caps lines and drains excess bytes safely. Repeated small and max-size neural imprints remain accepted; 4100 small imprints did not change the choice-6 denial.
- Decrypted `shard_index.barf` with the binary’s built-in manifest key. The recovered SHRD records include a second candidate credential, `DOOM-ANCHOR-616-CHRONO-9C4E2A7F`, along with timeline metadata. Testing whether this selects the alternate VM image.

## Branch 616 vault path and RSA key
- `DOOM-ANCHOR-616-CHRONO-9C4E2A7F` selects the `EARTH-616 (ANCHOR-ZERO SEC-04)` VM image. Its hidden menu choice is `616`; that reaches VM PC `0x4e5`, where two frame checks guard native ops `0x1b` (vault signature) and `0x1c` (flag reader).
- The frame checks compare frame-vector element 3 with `0xd000` and require element 2 (credits) to be at least `616`. A newly registered ordinary frame has element 3 equal to 1 and 100 credits, so it fails these checks. The preloaded frame object has the needed `0xd000` marker and ample credits; still investigating how to select it through the session.
- Forced the two checks locally under GDB to inspect the vault prompt. It prints a 16-byte random challenge as 32 lowercase hex digits and requests exactly 256 hex characters for the signature.
- The decrypted manifest ends with a 128-byte value at plaintext offset `0xae`. Interpreted as a big-endian private exponent `d`, it matches the embedded 1024-bit modulus `n` and exponent 65537: factoring via `k = 65537*d - 1` recovers two 512-bit primes. This is the vault’s RSA private key material.
- Reproduced the verifier's message encoding: SHA-256 of `DOOM-FDH:` + one counter byte (`0..3`) + the 16-byte challenge, concatenated four times; mask the top two bits of the first byte. Signing that 128-byte value with the recovered `d` passes the local RSA verifier. Local execution then reports that the chronicle mount is absent, as expected on the diagnostic node.
- **Frame grooming route:** repeated 65,536-byte neural imprints cross the large-frame GC threshold. After 448 imprints, detaching the ordinary frame and registering `victor_von_doom_616_s04` binds the preloaded authorized frame (100,000,000 credits); 447 imprints are insufficient. The VM then reaches the vault verifier without debugger patches. A remote solver is saved in `solve.py`.
- Remote instance ports `31142`, `30216`, and `31867` were reachable, but each 30-second temporal window closed before the 448-imprint threshold could be reached. The current solver sends the full input stream in one connection; the target still expires during grooming. A faster frame-state bypass is needed before the next instance can yield the flag.


## Follow-up on the 30-second limit
- Port `31869` reached Branch 616 and registered the ordinary `x` frame, but the alarm fired while the server was consuming max-size imprints (about six completed before disconnect). No vault prompt or flag was reached.
- Local checks ruled out shorter alternatives tried so far: invalid and valid long mint-amount strings, repeated short imprints, empty imprints after one long imprint, and numeric imprint strings did not make the preloaded handle selectable. Minting also rejects amounts above the current balance. Current-frame fields remain credits at vector index 2, marker `1` at index 3, and the neural imprint at index 4.
- The usable local route remains the 448 × 65,536-byte imprint collection path. Its raw input volume is too slow for the remote alarm, so a direct way to trigger the major collector or change the marker is still required.
- Port `30220` behaved the same: queuing the full auth/menu stream immediately and draining output concurrently still reached the 30-second alarm after about five max-size imprints. This confirms handshake round trips were not the bottleneck. `solve.py` now uses this early-stream transport, but the collector bypass remains unresolved.

## Identifier check and stopping point
- The two 64-bit identifier words in a frame come from `SHA256(b"DOOM-ID:" + handle)`: the first and second 8-byte digest chunks are interpreted little-endian. This matches `x` (`db380eb7bbf9ba21`, `6655798c6796badc`) and `victor_von_doom_616_s04` (`fa8cae44bb71aa20`, `d7198561fbe06857`). It confirms the identifiers seen in GDB are the VM's prefixed SHA-256 IDs; it did not bypass the active-frame check.
- No direct marker-write or shorter VM/input route has been established. The known local path still relies on the 448 large-imprint collector threshold, and remote attempts expired before reaching it.
- Work is paused at the user's direction. No flag has been captured, and `solve.py` is not a completed remote exploit. Before using another short-lived instance, revisit the VM/frame lookup path or an alternate manifest route; do not repeat the large-imprint attempt without a materially faster trigger.

## 2026-12-08 session — groom path proven remotely IMPOSSIBLE; new lead found

### The grooming path is mathematically infeasible on the remote (proven, not a tuning issue)
- **Unbuffered stdin.** `main`/handshake `FUN_00102a40` (ELF 0x2a40) calls `setvbuf(stdout, NULL, _IONBF, 0)` and `setvbuf(stdin, NULL, _IONBF, 0)` at ELF 0x2a66 / 0x2a7b. The only input reader `FUN_001056f0` (ELF 0x56f0) loops on `getc(stdin)` one char at a time (single `getc` callsite, ELF 0x5728). Unbuffered ⇒ **one `read(0,&c,1)` syscall per byte sent**.
- **GC threshold = ~28 MB.** The VM is one giant function `FUN_00107300` (ELF 0x7300). Its generational mark-sweep GC is `FUN_00106790(vm, major_flag)` (ELF 0x6790). The allocator triggers a **major** GC (which performs the authorized-frame rebind) when the old-gen accumulator exceeds `0x1BFFFFF` (29,360,127) — compare at ELF 0x4907. GDB trace of a 448×64 KB groom: minor GC at young=0x3ffbe/old=0x1164610, then **major GC at old=0x1bf7050 (≈28 MB)** → rebind. old-gen is fed ~1:1 only by persisted large string objects (imprints).
- **Nothing cheap inflates the accumulator.** Confirmed by local tests (all `authbound=False`): inspect ×500 000, mint ×300 000, register/detach ×800 000, one 32 MB imprint (capped to 65536), 448× small imprints, a failed huge `mint 29000000` (GDB showed old stayed at 0x90 across repeated minor GCs — the mint number does not persist as a GC root). Imprint allocation is strictly `min(len,65536)` per call, 1:1 into old-gen. So reaching 28 MB old-gen requires **sending ~28 MB of imprint bytes** — no amplifier found.
- **Server read rate ≈ 300 KB/s, hard 30 s alarm.** `alarm(0x1e=30)` is set ONCE at ELF 0x2adf (handler `FUN_001052d0`, ELF 0x52d0, prints "TEMPORAL WINDOW EXPIRED" and exits); not re-armable. Measured on ports 30220 and 31850: server processes ~136–142 imprints (~9 MB) in 30 s then closes (syscall-bound, ~3.3 µs/getc). 28 MB ⇒ **~95 s ≫ 30 s**. RTT is only ~2.8 ms, so it is NOT latency — it is the server's per-byte syscall cost, which the client cannot change. **Conclusion: the 448-imprint groom can never complete remotely.**
- The RSA material (`N`, `d` in `solve.py`) and FDH signing are correct and still needed for the vault once an authorized frame is reached. Mint only *deducts* credits (100→N), so an ordinary frame can never reach the required ≥616; the authorized frame (0xd000 marker, 100,000,000 credits) is mandatory.

### NEW LEAD (unexplored): the `BARF-V2:` / `VM:` second handshake path — a pre-menu bytecode parser
The handshake `FUN_00102a40` has a second protocol beyond the simple `DOOM-ANCHOR-616...` / `STARK-838...` credentials. After the `BARF-SYNC-HANDSHAKE>` prompt it reads one line (cap 0x200) and:
- Splits the line on prefix `"BARF-V2:"` (ELF 0x2b80, string @0xa3fd) → `local_748`, and on prefix `"VM:"` (string @0xa406) → `local_728` (`FUN_00106c50` / `FUN_00105aa0`).
- `memcmp(local_748, &DAT_0010bfe0, 0x20)` (line ~287). If equal → `FUN_001058a0(key=&local_7b8 built from the VM: field, &DAT_0010b420, 0xaff, out=&local_7a8)` **decodes an embedded VM image using the user-supplied `VM:` value as the key**, then runs a length-prefixed parser over the decoded image.
- Else `memcmp(local_748, &DAT_0010bfc0, 0x20)` (line ~523); if equal → `FUN_001058a0(&local_7b8, &DAT_0010a960, 0xaaa, &local_7a8)` (a second embedded image).
- The parser (handshake.c lines ~288–514) reads records with 16-bit counts/lengths and does `operator_new`+`memcpy` per field, with bounds checks that jump to `"[DOOM-VM] CORRUPT BYTECODE STREAM."` (ELF 0x33a0) on violation. A big `switch` (opcodes 0x09/0x14/0x18/0x1f/0x24/0x2a/0x33/0x38/0x3b/0x41/0x47/0x4e/0x52…) interprets the decoded bytecode BEFORE the menu, using small fixed-size stack frames indexed by `(reg & 0xf)*0x20` (note the `&0xf` register masking — worth checking for stack/array aliasing).
- **Why this matters:** this path needs almost no I/O (one ≤0x200-byte line) so it fits in 30 s, and it decodes/executes a VM image keyed by *user input*. The realistic remote win is either (a) a memory-corruption bug in this parser (`operator_new`+`memcpy` on attacker-influenced sizes, or the `&0xf` register indexing), or (b) supplying a valid key so a custom/known VM image runs bytecode that calls the flag op `0x1c` directly, bypassing the frame checks. This explains why the RSA was shippable yet the groom is impossible.

### Concrete anchors for next session
- Giant VM interpreter: `FUN_00107300` (ELF 0x7300, Ghidra +0x100000). GC: ELF 0x6790. Alloc major-GC check: ELF 0x4907 (`cmp 0x1bfffff`); 48 MB hard cap `cmp 0x2ffffff` at 0x48ea/0x4940; HEAP COLLAPSE helper ELF 0x53f0.
- Handshake: `FUN_00102a40` (ELF 0x2a40). Image decoder: `FUN_001058a0`. Input reader: `FUN_001056f0`. Embedded images: `DAT_0010b420` (0xaff), `DAT_0010a960` (0xaaa). Required 32-byte tokens: `DAT_0010bfe0`, `DAT_0010bfc0` (compared against the `BARF-V2:` field — must be dumped). Manifest integrity constants: `DAT_0010bfa0`/`DAT_0010bfb0` (16-byte XOR/rotate in the shard check).
- Next steps: (1) dump `DAT_0010bfe0`/`DAT_0010bfc0` and `DAT_0010b420`/`DAT_0010a960` with `read_bytes`/objdump; (2) reverse `FUN_001058a0` to learn the key→image transform and what `VM:` key makes an image decode; (3) audit the parser switch for an OOB (`&0xf` reg index into `auStack_4a8`/`local_498`/`local_4a0`, and the per-field `operator_new`+`memcpy`); (4) if a custom image can be injected, emit bytecode that invokes op 0x1c (flag reader, `./flag.txt`/`/flag`, "SEAL RELEASED").
- Do NOT burn more short-lived instances on the imprint groom; it cannot finish in 30 s.
