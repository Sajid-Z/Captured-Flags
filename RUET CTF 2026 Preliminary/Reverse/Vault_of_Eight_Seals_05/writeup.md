---
title: "Vault of Eight Seals"
ctf: "RUET CTF"
date: 2026-12-08
category: reverse
difficulty: hard
points: 500
flag_format: "RUETCTF{...}"
author: "STAR_LORD"
---

# Vault of Eight Seals

## Flag

```
RUETCTF{316h7_sE41eD_GA7es_5H4T7erEd_vi4_MU7Atin6_Vm_COUP1ed_4u7OM4TA_9410iS_fI3ldS_and_STRIdeD_1a7TiCe_rEduC7i0N}
```

```
./chal KsnWnJhfmh6JPN0f7sxUeg44yd2w 71c0172890a9858
```

| Piece | Value |
|---|---|
| key[0:12] (seal A, byte-code VM) | `KsnWnJhfmh6J` |
| key[12:20] (seal B, ARX automaton) | `PN0f7sxU` |
| key[20:28] (seal C, GF(2^8) cascade) | `eg44yd2w` |
| x0 (seal 8, truncated LCG) | `0x71c0172890a9858` |

## Summary

`chal` is a stripped, non-PIE x86-64 ELF. Its `main` is a flattened state
machine that walks through the "chambers". Each chamber's output is decrypted
with a seed that chains together:

* the previous chamber's seed,
* the key chunk checked in that chamber, plus the checker's pass/fail byte,
* an FNV-1a hash of the checker's own machine code (anti-patching),
* an anti-debug value: `getenv("LD_PRELOAD")` and `TracerPid` in
  `/proc/self/status`, and in stage 5 an `rdtsc` timing check.

A wrong key never aborts the program. It only changes the seed, so every later
stage prints garbage and the later checkers get garbage parameters ("forged
treasures… silently poisoning every key downstream"). The key therefore has to
be solved one seal at a time, in order, and each seal's parameters are only
correct once every earlier seal is right.

The binary also contains decoy `RUETCTF{...}` strings and several fake
"instructions to the AI assistant" strings. None of them are validated
anywhere, and I ignored them.

## Analysis

### Program layout

* `.init_array` → `0x4010f0` decodes a dispatch table at `0x40cec0`. Each entry
  is `addr ^ 0x43d4694566d6e769`.
* `main` (`0x401710`) first decrypts a blob store at `0x40b1a0`. `0x403460(id)`
  looks up a blob by id. Table entries `0x40d0a0`, `0x40d0a8` and `0x40d0b0`
  are the three key checkers:

| State | Work | Printed as |
|---|---|---|
| `0x660fa071` | 32 table rounds → seed₁; FNV of code at `0x403090` | – |
| `0x3d446a11` | **seal A** `0x403090(blob0, key[0:12])` → FNV(seed₁, key[0:12], ok) = h₂; decrypt | `token:` |
| `0x53553bc6` | rounds; decrypt blob1 with h₂; **seal B** `0x403310(key[12:20], blob1 params)` → h₄ | `checkpoint:` |
| `0x7d781603` | rounds; decrypt blob2 with h₄; rdtsc check; **seal C** `0x405c70(blob2, key[20:28])` → h₆ | `stage5_flag:` |
| `0x717e55b3` | decrypt blob7 with h₆ → LCG params + 12 leak words | `leak:` |
| (argc > 2) | check x0 against leaks; FNV(h₆, x0, ok) → decrypt final blob | `flag:` |

### Observing the binary without poisoning it

`ptrace` is blocked in this environment, and any byte patch changes the code
hashes. I used an `LD_PRELOAD` library (`work/solve/hook.c`) that:

1. interposes `getenv` and returns `NULL` for `"LD_PRELOAD"`, so the
   anti-debug check still yields 0;
2. in the `strncpy` hook (the first libc call in `main`), rewrites the three
   writable dispatch-table entries to point at logging wrappers. The wrappers
   dump every argument and then call the real checker. No code bytes change,
   so the integrity hashes stay correct;
3. hooks `strtoull` to dump the stage-7 parameter block from `main`'s stack.
   With modern glibc headers the symbol has to be pinned with
   `__asm__("strtoull")`. Otherwise the hook is silently renamed to
   `__isoc23_strtoull` and never fires.

The output with and without the preload is byte-identical, so the
instrumentation is transparent.

### Seal A: byte-code VM (`0x403090`) → `KsnWnJhfmh6J`

Blob 0 holds an 8-byte opcode map, a 256-byte S-box, a seed byte and about 1500
three-byte instructions. Each instruction is decoded with a rolling byte `dl`:
`op = map[(dl^b0)&7]`, `reg = (b1^dl)&15`, `imm = b2^(5*dl+1)`. The opcodes are:
set imm; load `key[imm%12]`; `r ^= S[r2 + k]`; `r += imm`; `r = S[r]`;
`r = rol(r, imm)`; check `r == imm`; exit. A set of register 15 also swaps
S-box and map entries.

`dl` is updated with `st[12]`, and taint tracking showed that `st[12]` (like
`st[13..15]`) never depends on the key. The control flow is therefore fixed.
Only registers 0–11 carry key data, each key byte is loaded exactly once, and
every op on them is invertible (the S-box is a permutation, and `a ^= S[b+k]`
always has a ≠ b). Instead of using a solver (z3 choked on the symbolic S-box
lookups), I recorded the op list with S-box snapshots and ran it **backwards**
from the 12 check constants (`work/solve/inv1.py`). The checker then returns
low byte `0x00`.

### Seal B: ARX automaton (`0x403310`) → `PN0f7sxU`

With seal A correct, blob 1 decrypts to real parameters: 250 rounds, rotations
`0x12/0x6/0x11/0x9`, constant `s3`, and four 64-bit targets. The state is
`(A, B)` with `A₀ = key`, `B₀ = key ^ s3`, and each round is:

```
A' = ((~ror(A,c1) & A) | (rol(A,c2) ^ A)) ^ X ^ B ^ s3 ^ i*φ
B' = (rol(B,s1) & B) ^ (ror(B,s2) | ~B) ^ Y ^ rol(s3,17) ^ i*C ^ A'
X, Y = A, B
```

The checker compares the last two states (A₂₄₉, A₂₅₀, B₂₄₉, B₂₅₀). Knowing two
consecutive states gives back the X and Y of the earlier round, so the whole
thing unrolls backwards without a solver (`work/solve/seal2.py`). The result is
self-consistent: the recovered round-0 X and Y equal the two pointer arguments,
and B₀ = A₀ ^ s3.

### Seal C: Galois polynomial cascade (`0x405c70`) → `eg44yd2w`

Blob 2 holds 4 reduction polynomials (`0x12d, 0x169, 0x1c3, 0x15f`), 8 rounds
of an 8×8 matrix with a constant, and an 8-byte target. Each round does
`s = M · inv(s) + c` in GF(2^8), with `inv(x) = x^254` computed by
square-and-multiply. Inverting a round means solving the matrix step as a 64×64
GF(2) linear system (multiplying by a constant is GF(2)-linear) and then taking
the inverse again. Exactly one key comes out (`work/solve/seal3.py`).

### Seal 8: truncated LCG → x0 = `0x71c0172890a9858`

With the full key, blob 7 gives:

```
a = 0x097546cad5535b4c  c = 0x0300478c16449043  m = 0x1254a48ab2c0cd1b
5 steps between outputs, output = x >> 47, 12 outputs (first one is x0 >> 47)
```

Each output reveals about 14 of the 61 bits, and the low 47 bits are unknown.
I wrote `xᵢ = Aᵢ·x0 + Cᵢ (mod m)` (Aᵢ = a^(5i), Cᵢ the matching constant
offset) and built the lattice `{m·eᵢ} ∪ {(A₀…A₁₁, 1)}`, weighted so that x0
(~2^60) and the 47-bit errors are on the same scale. LLL plus fpylll CVP
against `hᵢ·2^47 + 2^46 − Cᵢ` gives x0 directly (`work/solve/lcg.py`). It
reproduces all 12 leak words.

Running `./chal <key> 71c0172890a9858` on the unmodified binary prints the flag
above. The three intermediate outputs (`token`, `checkpoint`, `stage5_flag`)
decrypt to flag-shaped progress messages ("…seven deeper trials remain…", "…now
recover the truncated lattice seed"). They are checkpoints, not the answer.

## Files

`work/solve/`:

* `hook.c`: LD_PRELOAD logger. Build with
  `gcc -O1 -fno-omit-frame-pointer -shared -fPIC -o hook.so hook.c -ldl`, then
  run `HOOKLOG=log.txt LD_PRELOAD=./hook.so ../../files/chal <key> 0`.
* `vm1.py`, `inv1.py`: seal A emulator and backward solver.
* `seal2.py`: seal B forward model and inversion.
* `seal3.py`: seal C forward model and inversion.
* `lcg.py`: x0 recovery with fpylll.
* `log4.txt`: hook log captured with the correct key (the input to the scripts
  above).
