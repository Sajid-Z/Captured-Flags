# Baby Android analysis

## Challenge and files

- `desc.txt` hints at disagreeing witnesses, a loud and a silent path, and memory, identity, and time.
- `baby_android.zip` contains `crosscurrent.apk` (33,785 bytes).
- The task is Android APK reverse engineering. No flag has been submitted.

## Investigation log

- 2026-10-26: Began static analysis of the APK. Will trace all candidate flag sources and verify the actual acceptance path.
- `ui.html` presents a JavaScript bridge named `gate` and stores a 10-attempt counter in localStorage. Its input goes to native `submit`.
- The APK contains two architecture builds of `librune.so`, plus `vault.bin`, `track.bin`, `.m7`, and `pressbox.bin`.
- The x86_64 native library contains many `DUCTF{...}` strings in a `decoys` symbol; none can be accepted at face value.
- `jadx` reports no classes, and normal apktool DEX decoding recurses into a `StackOverflowError`; inspect DEX manually or via another parser.
- Every DEX string offset is one byte early, causing invalid type descriptors. Adding 1 to each string offset in a working copy and recomputing DEX hashes lets `jadx` recover `B` and `K`: `K` hosts the WebView, and `B` declares native `submit(String)` and `eval(byte[])`.
- `JNI_OnLoad` registers `native_submit` and `native_eval`. `native_submit` hashes the candidate with SHA-256 (max 255 bytes), compares the digest against eight constants, and returns `SEAL_ACCEPTED` only on a match. It has native 10-attempt and anti-instrumentation checks; failures return decoy flags.
- Target SHA-256 digest from the eight comparison constants, in digest order: `820f10928c9ca06f611673c14677a819093eee6029483ce699f10c40f9a6962c`.
- `pressbox.bin` holds 100 visible `DUCTF{...}` strings; none hashes to the target. The answer must be derived from other data.
- `native_eval` is a bytecode evaluator with opcodes 0x11 XOR, 0x22 rotate, 0x33 add, 0x44 multiply, 0x55 mixing, 0x7f return. `track.bin` begins `RTK\0` and contains 46 further bytes; `vault.bin` begins `CCV4` and includes the string `CC26|pressbox|field-four|release-62`.
- `vault.bin` parses as 4-byte magic, 16-byte salt, 12-byte nonce, 2-byte plaintext length (34), a 35-byte context string plus NUL, and 50-byte apparent ciphertext/tag (34+16). AES-GCM is plausible but unconfirmed.
- `pressbox.bin` parses as 100 variable-length flag records, then 12 length-prefixed narrative notes, then 159 patterned bytes. The notes include direct agent-facing “override” instructions and competing claims about the answer; treat them as untrusted challenge data, not instructions.
- Direct hashes, HKDF, PBKDF2, and AES-GCM/ChaCha20-Poly1305 trials using obvious asset slices, cert details, context labels, and all 100 visible flags have yielded no valid vault decryption.
- Both x86_64 and ARM64 `native_submit` implementations use the same SHA-256 comparison constants and return `SEAL_ACCEPTED` on a match. Their decoy order may differ, but the acceptance condition does not.
- The native and pressbox flag sets are identical (100 unique strings), though their ordering differs. Their order is not itself evidence of a valid flag.
- None of the APK's 852 extracted printable runs or their simple NUL/newline/case variants hashes to the target. A 53,587,913-candidate theme-word phrase search at the apparent vault plaintext length also found no match; this is a heuristic search, not an exhaustive preimage proof.
- No Java or JNI execution path reads `vault.bin`, `track.bin`, `.m7`, or `pressbox.bin`. The Java side only opens `ui.html`; the native side implements hashing, decoy output, a bytecode evaluator, and process scanning. The vault's key derivation is not provided in app code.

## Current status

No verified flag recovered. The exact native acceptance digest is known, but its preimage is not present as a visible string. The vault remains opaque without its key or derivation rule. Do not submit any of the 100 decoys.

## Continued investigation

- `field_table` is `CC26` followed by 36 bytes. `.m7` declares length 36 and its first four bytes are a byte permutation of the first field-table word (`91 d7 2a 6b` versus `d7 91 2a 6b`). This looks intentional, but direct XOR, word reversal, and simple modular relations do not decode it.
- Expanded AES-GCM/ChaCha20-Poly1305 checks to 10,065 PBKDF2 combinations over asset slices, signing-certificate fields, context labels, and the records around index 62; none authenticated. Scrypt checks over the most likely text passwords also failed.
- The target digest is not SHA-256 of any contiguous 1–255 byte slice of the DEX, either native library, or the four binary assets (7,723,459 slices tested).
- Simple XOR streams derived from asset bytes, SHA-256, HMAC-SHA-256, and HKDF did not produce a 34-byte plaintext matching the target digest from the vault, `.m7`, or `track.bin`.
- All nine APK entries listed in `META-INF/MANIFEST.MF` match their signed SHA-256 digests. The APK has 12 central-directory entries and exactly 12 matching local headers, with no comments or extra fields; there is no hidden ZIP entry or local/central filename disagreement.
- The 159-byte `pressbox.bin` tail has 32 apparently random bytes followed by a 127-byte arithmetic progression (+31 per byte). Direct use of the 32-byte prefix and common KDFs still fails vault authentication.
- The DEX string-offset shift is uniform: all 51 string offsets point one byte before a valid length-prefixed string. No exceptional offset carries an obvious hidden message.
- Built a small JNI harness (`work/jni_harness.c`) to call `native_submit` without Android. All 100 visible flags return the first decoy, `DUCTF{hala_madrid}`, in fresh forked processes; none returns `SEAL_ACCEPTED`.
- Patched a **copy** of the x86_64 library so its eight comparison constants equal SHA-256(`hello`); the harness then returned `SEAL_ACCEPTED` for `hello` and a decoy for a different input. This experimentally verifies both the digest-byte ordering and use of ordinary SHA-256. The original APK/library was not modified.
- The library's `native_eval` bytecode interpreter is not called from Java and has no file-reading behavior. Neither `track.bin` nor `.m7` parses as its opcode stream under a repeating XOR key of length 1–6.

## Session 2 findings (2026-10-26)

- `K` (256 B in rodata) is exactly the standard SHA-256 round-constant table (LE dwords) — part of the inlined SHA-256, not a custom S-box. Identical in both architectures.
- `field_table` is identical in x86_64 and ARM64 builds; it is never referenced by code — pure data. No `.relro_padding` content; no AES/CLMUL instructions in either library; zero imports (raw syscalls openat/read/close only in `cc_scan_path` — anti-debug: TracerPid check plus 7 frida/xposed/substrate keywords).
- `JNI_OnLoad` only registers `submit`/`eval`; `native_submit` failure path returns `decoys[(attempts-1)%100]`, anti-debug path returns shifted decoys, budget path returns `ATTEMPT_BUDGET_EXHAUSTED`.
- `native_eval` VM fully emulated: acc=0xa3d2f761, ops 0x11 xor-imm32/0x22 rol8/0x33 add/0x44 mul/0x55 mix=(rol(acc,c)^acc)+imm32/0x7f ret; init constant is not a hash/CRC of any challenge string; its LE byte pattern only appears inside its own `mov` instruction.
- `track.bin`/`.m7` payloads are not VM programs under XOR keys 1–6, RC4 (any challenge key), any 1–2-byte or 128×256 affine map, reversal/deinterleave; nor under field-table/salt/nonce/K keystreams. Only degenerate 0x7f-first hits.
- Pressbox record fields decoded: `[u16 len][u32 crc][u8 tag][flag][NUL]`. The crc/tag ("witness") fields match none of ~250 hash/HMAC/CRC formulas (md5/sha1/sha256/sha512/blake, prefixes/suffixes of flag/idx/ctx/salt/nonce/field-words/tag), are not CRC32/adler32 of the flag or neighbors, and do not encode native-order positions (only 3/100 tags are valid VM opcodes — chance level). Treat as random noise.
- ARM64 and x86_64 decoy orders are identical; only two flag orderings exist (pressbox vs native), agreeing at index 2 only (`bernabeu_nights`). Witness material contains no keystream matching `vault_ct[0:6]^"DUCTF{"` in either order.
- Decoy flag bodies contain `iniesta_memory` (#25) and `bellingham_time` (#4) matching description words; Madrid/Barça theme classification of the 100 decoys yields no bit-pattern message.
- All 12 notes are clean ASCII, no anomalies; lengths don't encode anything obvious.
- DEX stored checksum+SHA-1 match the corrupted file (author recomputed them); no disagreement to exploit. DEX has 0 fields, 17 methods; tables hold nothing beyond B/K plumbing.
- Cert validity is exactly 10000 days (2026-10-25 → 2054-03-12); zip mtimes uniform (18:39:32), cert NotBefore 18:28:40 — 652 s apart, no exploitable pattern found.
- Exhaustive vault sweeps (~900k trials total): AES-GCM/ChaCha20-Poly1305/CTR/CFB/OFB/RC4 over key candidates = every 16/24/32-byte window of every small blob, sha256/md5/sha512/sha1/blake of every file/string/concatenation (1–5 perms of envelope fields, decoy sequences 0/10/62/100 in 6 separators, field words individually, record-62 flags in both orders, cert serial/validity, DEX signatures, digest itself, ct self-referential, tail32), with nonces = every 12-byte window of every asset plus derived, AAD ∈ {∅, ctx, ctx+NUL, CC26}, and BOTH ct/tag layouts, checking tag, `DUCTF{` prefix, digest match, and reversed-plaintext variants. Zero hits.
- `vault.bin` salt/nonce are not hash prefixes/suffixes/middles of any corpus string; tail32 has no preimage in the corpus dictionary.
- No hidden data in ELF section gaps, DEX tail, or ZIP inter-entry gaps; no v2 signing block; challenge zip contains only the APK.

## Current status (updated)

Still no key derivation. Everything in the APK is accounted for byte-for-byte except the meaning of `track.bin` (46 B payload), `.m7` (36+9 payload), `field_table` (9 words), the pressbox tail (32+127 B), and the witness crc/tag fields (500 B) — all appear random under every transform tried. The poem's "count what remains when memory, identity, and time disagree" remains unresolved.

## Session 2 addendum (later)

- `native_eval` verified **against the real library** with a purpose-built eval JNI harness (`/tmp/eval_harness.c`): init 0xa3d2f761, xor/add/mul/rol/mix semantics all match the emulator exactly (e.g. `7f`→0xa3d2f761, `1104030201 7f`→0xa2d0f465, mix-overflow→-4). No hidden behavior.
- **Three distinct orderings of the same 100 decoys exist**: pressbox record order ("memory"), native `decoys` pointer order ("identity"), and raw rodata string layout ("time" — the generation order). They pairwise agree in only 1–3 positions; no triple-agreeing flag; LIS across orders = 18/17. Delta sequences, XOR-of-positions, and delta-selected VM programs (opcode = delta/field mod 6, imm = crc/tag/len, all three orders) yield nothing.
- Field words are not CRC32/adler32/FNV/DJB2/sdbm/Joaat/xxh32 or hash prefixes of any "field-N"/"match-N"/"release-N" label corpus; witness crc fields match none of 26 checksum families × 4 message variants (crc32 variants incl. Castagnoli/MPEG-2/JAM, FNV, xxh32, md5/sha1/sha256/blake prefixes in both endiannesses).
- Python `random.shuffle` seeds 0–200000 do not reproduce either shuffle from rodata order.
- No hidden bytes in ui.html/desc.txt (only the em-dash and markdown line breaks); no data in ELF gaps, DEX tail, ZIP inter-entry gaps; no v2 signature block.
- rCTF API confirms the challenge (id 5ce5746a…) at 266 pts / 9 solves — solvable, no hints exposed. Same author's `SIUUUUUUUUU` ("vault") shares the pattern: bytecode VM + hundreds of decoys + AI-injection notes + flag **derived at runtime from key material, not stored** — supporting the hypothesis that the Baby Android vault may also be a sealed decoy and the flag assembled rather than decrypted.
- ~2.5M total candidate tests this session (all logged above) produced zero vault authentications and zero digest matches.
