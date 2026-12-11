===============================================================================
DUCTF 2026 Mock - Stoic Bliss Writeup
Category: Reverse Engineering
Points: 500
Author: k4w53r
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
OOOMoOMoOMoOMoOMoOMoOMoOMoOMMMmoOMMMMMMmoOMMMMOOMOomOoMoOmoOmoomOo...
(Contains COW esoteric language payload and an attached archive stoic_bliss.zip)

FILES PROVIDED:
---------------
- `stoic_bliss.zip` containing:
  - `bliss.sbc`
  - `stoic_vm`
  - `stoic_vm.wasm`

SOLUTION:
---------

1. INITIAL RECONNAISSANCE & ESOLANG DECODING

   The challenge description consisted of a 9,700-token program written in the
   COW esoteric programming language. Executing this program using an interpreter
   yielded the following hint:

   "Legacy studio builds from the 2006 Stoic Bliss sessions used a fast-path
    acoustic dispatcher before the nominal WebAssembly bridge was deprecated.
    Maybe sometimes the simplest exported melody is the only one that survives
    the noise,who knows???"

   This pointed directly to the interaction between the native ELF VM (`stoic_vm`)
   and the sibling WebAssembly module (`stoic_vm.wasm`).

2. DECOY FILTERING & INPUT REQUIREMENTS

   Running `./stoic_vm bliss.sbc` without arguments or with invalid lengths returned:
   `[-] Invalid key length (expected 58 bytes).`

   Extracting strings from `stoic_vm.wasm` revealed two candidates:
   - `DUCTF{5701c_Bl155_M4y4b1_Ch0kh3r_1sh4r4y_A4b4r_J_c72247f5}`
   - `DUCTF{1shq_M31n_D1l_B4n4_H41_1shq_M31n_D1l_F4n4__33f521b7}`

   Testing these strings against `stoic_vm` triggered decoy alerts:
   `[-] Decoy soundtrack token detected (Track #035)`
   `[-] Decoy soundtrack token detected (Track #107)`

   Static analysis of `stoic_vm` revealed an embedded table of 108 FNV-1a 64-bit
   hashes at offset `0x1d22`. Any candidate whose hash matches this table is
   identified as an intentional decoy, confirming that the real flag must be
   derived by reversing the virtual machine's transformation path.

3. SBLISS BYTECODE DECRYPTION

   Before executing bytecode, `stoic_vm` scans `stoic_vm.wasm` for the 8-byte needle
   `0x19c42d6ea053b791` to extract a 64-bit calibration constant (`0xe9fc838ab856a8ed`).
   Combined with header metadata from `bliss.sbc`, it seeds a 64-bit PRNG:
     seed = (length << 17) ^ wasm_seed ^ sbc_seed ^ 0x17137188ee952ff9

   Each byte of `bliss.sbc` is decrypted via:
     x = xorshift64_mult(x)
     val = (enc_byte - index * 0x17 - (x >> 32)) mod 256
     dec_byte = ROR(val, (index % 7) + 1) ^ (x & 0xff)

   The decrypted bytecode image verified the header signature `SBLISS\x02\x06`, tag
   `SLBC10TS`, instruction count (115 instructions, 4 bytes each), and target hash tables.

4. VM STRUCTURE & DISPATCH ANALYSIS

   The virtual machine sets up state via initial instructions:
   - Sets internal registers `DAT_001050b8 = 0x5354303143424c53` and `DAT_001050b0 = 0xa55a`.
   - Opcode `0x1e` verifies integrity and anti-debugging (`DAT_00105064 == 0`).
   - Active track index is set to `DAT_00105060 = 4`.
   - Generates a 256-byte substitution box (S-box) using an xorshift32 Fisher-Yates shuffle.
   - Initializes an 8-entry operation dispatch permutation table.

   The main engine runs 12 rounds (rounds 0 to 11). Each round starts with opcode `0x18`,
   which mutates the dispatch permutation table using a SplitMix64 PRNG keyed by
   `(round_index, arg2, track_id=4)`.

   Following each round header, 8 instructions (`0x10` through `0x17`) execute in sequence,
   mapping to 8 distinct transformations on the 58-byte buffer:
   - Action 0: Bitwise XOR with Subkey A (`decrypted[0x2082 + r * 0x74]`)
   - Action 1: Byte addition modulo 256 with Subkey B (`decrypted[0x20bc + r * 0x74]`)
   - Action 2: Byte subtraction modulo 256 with Subkey B indexed by `(i & 0x1f) ^ 0x11`
   - Action 3: S-box byte substitution
   - Action 4: Circular bitwise left rotation by `((r + i) % 7) + 1` bits
   - Action 5: GF(2^8) field multiplication modulo polynomial `0x11b` by constants `[3, 5, 9, 11, 13, 14, 17, 19]`
   - Action 6: Forward prefix-XOR cascade followed by cyclic boundary XOR (`buf[0] ^= buf[57]`)
   - Action 7: Conditional symmetric index swap between `i` and `57 - i` if `(r ^ i) & 1 == 0`

   At instruction 114, opcode `0x1f` compares the processed buffer against Target 4
   at offset `0x1c00 + 4 * 0x3a` (58 bytes).

5. INVERTING THE VIRTUAL MACHINE

   Because the dispatch schedule and subkeys depend entirely on static bytecode parameters
   and do not depend on the input buffer data, the forward execution schedule across all
   12 rounds was completely deterministic and invertible:

   - Inverse Action 0: XOR with Subkey A (self-inverse)
   - Inverse Action 1: Subtract Subkey B modulo 256
   - Inverse Action 2: Add Subkey B indexed by `(i & 0x1f) ^ 0x11` modulo 256
   - Inverse Action 3: Inverse S-box lookup
   - Inverse Action 4: Circular bitwise right rotation by `((r + i) % 7) + 1` bits
   - Inverse Action 5: GF(2^8) field multiplication by modular inverses `[246, 82, 79, 192, 225, 229, 180, 75]`
   - Inverse Action 6: Compute original `b0 = buf[0] ^ buf[57]`, then invert prefix-XOR via `buf[i+1] = b[i+1] ^ b[i]`
   - Inverse Action 7: Identical conditional symmetric swap (involution)

   A Python solver (`solve.py`) executed these inverse transformations in reverse round order
   (from round 11 down to round 0) starting from Target 4, recovering the exact original flag.

6. VERIFICATION

   Passing the recovered flag string directly into `./stoic_vm`:
   ```bash
   $ ./stoic_vm bliss.sbc "DUCTF{M41n3_maUL4_53_73r1_MerI_Dun1y4_h4iN_mAng1_5bccf307}"
   [+] STOIC VM: Authentic master signature verified! Flag accepted.
   ```

TOOLS USED:
-----------
- Python 3 (COW interpreter, bytecode decryptor, and inverse VM solver)
- Ghidra 12.1.4 / REA CLI (decompilation and control flow reconstruction)
- objdump / rizin (instruction analysis and register mapping)
- wasm-decompile / wasm2wat (WASM data section and calibration needle extraction)

FLAG: DUCTF{M41n3_maUL4_53_73r1_MerI_Dun1y4_h4iN_mAng1_5bccf307}
