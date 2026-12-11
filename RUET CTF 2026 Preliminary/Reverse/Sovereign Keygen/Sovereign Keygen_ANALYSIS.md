# Sovereign Keygen — Analysis (IN PROGRESS, not solved)

## Recon
- `files/attachment`: ELF 64-bit x86-64, dynamically linked, stripped (GCC 14.2, Debian).
- Usage: `./attachment <operative_id> <convergence_key>`; with no arguments it prompts for both.
- Strings: `[ANCHOR CONFIRMED] Key: %s`, `Access denied.`, `Verification check failed.`,
  `Invalid key encoding.`, `Seal integrity verification failed.`
- Decompiled with Ghidra headless. main = `FUN_004011c0`.

## main (FUN_004011c0)
- argc == 0x717 (1815): prints the `%llu` of `FUN_00403670()` (a chain of ~22 mixing functions,
  FUN_00402950..FUN_004035e0, seeded with ^0x717). Purpose unknown; not yet explored.
- Anti-analysis flag byte (later passed as the "flags" argument):
  - bit0: `TracerPid:` != 0 in `/proc/self/status`
  - bit1: `LD_PRELOAD` or `LD_AUDIT` is set
  - bit2: `frida` / `gum-js` appears in `/proc/self/maps`
  - bit3: timing check (an LCG loop of 0x1000 steps that takes > 250 ms)
  - Strings are decoded with rolling XOR (key k, k += step).
- The operative ID must be 18 chars. Two profiles are tried in order: FUN_00406980, then FUN_00406860.
  Each calls FUN_00406720(profile, argv0, id, key, flags).

## Profiles (FUN_00406720)
- 17-byte profile key = rolling-XOR decode of the profile blob.
- FUN_00401ea0 = RC4-like KSA over that key, with initial j = seed + flags + S[0].
  **The flags feed the S-box**, so anti-debug changes every derived value.
- Expected ID = S-box bytes XOR two encrypted tables (10 + 8 bytes); compared with FUN_00401da0
  (constant-time compare).

| profile | key | seed | operative ID |
|---|---|---|---|
| FUN_00406980 (A) | `N3xus_C0r3_828_K1` | 0x2b | `v1ct0r_616_c0r3_v4` |
| FUN_00406860 (B) | `D00m_Ch40s_M4tr1x` | 0x5d | `d00m_717_s0v3r31gn` |

(Derived with flags = 0; script `ids.py`.) Profile B (`d00m_717_...`) was confirmed to reach the key
checker FUN_004049e0. "717" matches the hidden argc mode and the 0x717a CRC seed, so B is likely the real one.

## Key checker (FUN_004049e0)
1. **Format:** strlen == 94 (0x5e). 18 groups of 4 UPPERCASE hex + `-` (= 36 bytes), then a 4-hex checksum.
   Checksum = CRC16-CCITT (poly 0x1021, init 0x717a) over the 36 bytes, XOR 0x1337. Generator: `mkkey.py`.
2. **Self-integrity:** opens `/proc/self/exe` (falls back to argv0), parses the ELF section headers,
   finds the section named by a decoded 5-char string (likely `.text`), and hashes it with
   FUN_00401d00/FUN_00402750 (hash update/final, 64-byte blocks, IV @ 0x4307f0).
3. FUN_00402000(profile params, flags, ...) is a decrypt/authenticate step over the profile's blobs
   (profile+0x30/0x38/0x40); FUN_00403c40 = KDF/expand using 4-char decoded labels.
4. **Bignum stage:** modulus bit-length must satisfy 0x3c <= bits <= 0xb4 (60..180 bits).
   key[0:26] must not be all zero. Then modular exponentiation (FUN_00403770 = modmul,
   square-and-multiply over the key bytes from high to low): base^key[0:26] mod N == target.
   => This looks like a **discrete log over a small modulus** (try Pohlig-Hellman / factor N).
5. After that: a second hash over (4 bytes, key[0:26], ...), the KSA again with seed ^ 0x33,
   a second FUN_00402000, then a 16-byte MAC compare, then 128-bit modular arithmetic
   (FUN_00404010, FUN_00406aa0 = 128-bit mod, FUN_00401df0 = mulmod) on the remaining key bytes.
   The success path prints `[ANCHOR CONFIRMED] Key: %s`.

## Status
- With ID `d00m_717_s0v3r31gn` and a well-formed dummy key (valid CRC), the binary prints
  `Verification check failed.` **before** the modexp. The exact failing gate (strcmp of the section
  name, the first FUN_00402000, or the bit-length gate) is not yet confirmed.

## Next steps (static, no debugger needed)
1. Reimplement the hash (FUN_00401940 compression; check whether it is standard SHA-256) and hash the
   on-disk section.
2. Reimplement FUN_00402000 / FUN_00403c40 with flags = 0 to decrypt N, base and target.
3. Factor N, solve the discrete log for key[0:26], then handle the 128-bit stage for the remaining
   10 bytes.
4. Explore the argc == 0x717 mode (FUN_00403670 output); it may leak a seed.

---

## UPDATE 2 (deeper analysis via Qiling emulation)

### Hashing is standard SHA-256
IV @ 0x4307f0 = `6a09e667 bb67ae85 …` (SHA-256). So:
- FUN_00401940 = SHA-256 compression, FUN_00401d00 = update, FUN_00402750 = final.
- FUN_00401ea0 = RC4 KSA keyed by a SHA-256 digest (j0 = seed + flags + S[0]); flags feed the S-box.
- FUN_00403c40 = SHA-256-CTR stream: `out[k] = in[k] ^ SHA256(key32 ‖ label4 ‖ counter)[k]`.

### Emulation harness (no ptrace ⇒ anti-debug reads clean, flags=0)
`emu_dump_operands.py` runs the binary under Qiling with a rootfs whose `/proc/self/exe`
is the real binary (so the .text self-hash matches a normal run). Hooks dump the modexp operands.
With operative id `d00m_717_s0v3r31gn` and any CRC-valid dummy key, the binary reaches the key check
and **first fails at 0x405377** — the modexp comparison. All earlier gates (format, CRC,
first FUN_00402000 auth) pass regardless of the key, i.e. the modexp is the FIRST key-dependent gate.

### The modexp gate (FUN_00403770 = the group multiply)
Square-and-multiply over key[0:26] as the exponent, acc0 = 1:
```
for each exponent byte high→low:
  for bit 0..7 (LSB first): if bit: acc = MUL(acc, base);  base = MUL(base, base)
compare acc == target
```
Operands captured (little-endian raw buffers, L=131 passed as the word/▒half-bit count):
- modulus m (stored plainly by FUN_00402d00) = `0x260a92816a04895408158289499441a44265440656884225694106a2142080455a`
- base   = `0x628888a42696a14549906a240104a0218aa218a89504a8568820092a951821298`
- target = `0x810160099804590519a982418a4aa9199a00209a9a6a5811824112a404506a065`
- identity (acc init) = 1 (buffer 0x430810 = 01 00 …)

**FUN_00403770 is NOT plain `a*b mod m`.** It uses radix-4 digit scan of the multiplier and
0x5555…/0xaaaa… lane masks — a **redundant-binary / radix-4 bignum** (operands live in an encoded
domain; "multiply by digit 2" swaps even/odd bit lanes). `sq0^2 mod m != sq1` for m and for every
factor of m, confirming the raw-integer reading is not the true value.

- Raw m factors as `2 · 3 · 271 · p`, p a 251-bit prime ⇒ if this were the true modulus, the
  discrete log would be infeasible. So either the redundant encoding hides a smaller/smooth true
  modulus, or the intended attack is not a generic dlog.

### What success produces (the flag)
On full success the only `printf` (fmt @0x430035 `[ANCHOR CONFIRMED] Key: %s`) prints a **0x60-byte
blob decrypted by FUN_00403c40** (SHA-256-CTR). Its 32-byte key is `SHA256(... ‖ key_string(94 bytes) ‖ ...)`
— it incorporates the raw key string, so **forcing the compare gates open does NOT reveal the real
flag**; the exact valid key is required.

### Remaining gates after the modexp (all key-dependent)
0x4055f3 (FUN_00401da0 16-byte MAC), 0x40643c / 0x40645b (128-bit stage via FUN_00404010 /
FUN_00406aa0 = 128-bit mod, FUN_00401df0 = mulmod, on key[26:36]), then the final 8-byte MAC at
0x406679 gating the flag decrypt.

## Status: NOT SOLVED — blocked at the custom redundant-binary group dlog
To finish: fully decode FUN_00403770's radix-4/redundant representation to recover the TRUE modulus
and group, confirm its order is smooth (expected for a keygen), Pohlig-Hellman dlog ⇒ key[0:26];
then solve the 128-bit stage ⇒ key[26:36]; append CRC; verify against the real binary
(`./attachment d00m_717_s0v3r31gn <key>` → `[ANCHOR CONFIRMED]`). The flag is the decrypted blob.

---

## UPDATE 3 — Arithmetic model recovered (DLP still running)

The two-bit lanes are coefficients in **GF(3)**: lane values 0, 1, and 2 are field coefficients; lane value 3 is unused. The `0x5555…` / `0xaaaa…` masks implement coefficient-wise GF(3) addition and multiplication by 2, while the radix-4 scan is polynomial multiplication.

Interpret the values above as ordinary integers with coefficient `c_i = (value >> (2*i)) & 3`. The modulus passed to the helper contains the lower coefficients `m(x)`; the leading monic term is implicit. The true field polynomial is:

```text
P(x) = x^131 + m(x)
```

`P` is irreducible over GF(3), and independent polynomial multiplication modulo `P` matches `FUN_00403770`'s native output. Thus the first key-dependent gate is `base^e = target` in GF(3^131), not an integer discrete log. The multiplicative order of the base is the full field order:

```text
3^131 - 1 = 2 * 263 * 605199588591144003100881306574406851660288427740394885828171
```

The target is in the base's subgroup. Generic Sage discrete log is not viable because of the large prime-order factor. PARI/GP's finite-field `fflog` (Adleman–Lenstra index calculus) is being tried for this small-characteristic field. Next: recover the exponent/key bytes, then solve the remaining 128-bit check and final MAC/decryption gates.
