# Analysis: Stoic Bliss

## Challenge Overview
- **Category:** rev
- **Author:** k4w53r
- **Points:** 500
- **Files:** `stoic_bliss.zip` containing:
  - `stoic_bliss/bliss.sbc`
  - `stoic_bliss/stoic_vm`
  - `stoic_bliss/stoic_vm.wasm`
- **Description text:** Contains a large block of COW esoteric programming language code (`OOOMoOMoO...`).

## Key Findings & Reversing Progress

### 1. COW Code in `desc.txt`
- Extracted and simulated the COW esoteric language script from `desc.txt`.
- Output:
  > *"Legacy studio builds from the 2006 Stoic Bliss sessions used a fast-path acoustic dispatcher before the nominal WebAssembly bridge was deprecated. Maybe sometimes the simplest exported melody is the only one that survives the noise,who knows???"*
- Provided context on the relationship between the native VM dispatcher and the sibling WASM module.

### 2. Reconnaissance & Decoy Detection
- Executing `./stoic_vm bliss.sbc` reported:
  `[-] Invalid key length (expected 58 bytes).`
- Strings in `stoic_vm.wasm` revealed two candidate flag tokens:
  1. `DUCTF{5701c_Bl155_M4y4b1_Ch0kh3r_1sh4r4y_A4b4r_J_c72247f5}` -> `[-] Decoy soundtrack token detected (Track #035)`
  2. `DUCTF{1shq_M31n_D1l_B4n4_H41_1shq_M31n_D1l_F4n4__33f521b7}` -> `[-] Decoy soundtrack token detected (Track #107)`
- Analysis of `stoic_vm` confirmed that an internal FNV-1a 64-bit hash table at offset `0x1d22` holds 108 decoy track hashes (indices 0..107). Real verification bypasses this table.

### 3. SBLISS Bytecode Decryption
- `stoic_vm` inspects `stoic_vm.wasm` for magic needle `0x19c42d6ea053b791` and extracts calibration 64-bit word `0xe9fc838ab856a8ed`.
- Derives decryption seed:
  `seed = (len << 17) ^ wasm_seed ^ sbc_seed ^ 0x17137188ee952ff9`
- Decrypts `bliss.sbc` via a 64-bit PRNG (`x ^= x >> 12; x ^= x << 25; x = (x ^ (x >> 27)) * 0x2545f4914f6cdd1d`), modular subtraction, rotation, and XOR keystream.
- Header validation confirmed:
  - Magic: `SBLISS\x02\x06`
  - Tag: `SLBC10TS`
  - Flag length: 58 bytes (`0x3a`)
  - Instructions count: 115 instructions (`0x1cc` bytes / 4 bytes per instruction).

### 4. VM Architecture & Execution Flow
- State registers: `DAT_00105080` (8 entries).
- Setup instructions 0-4 initialize `DAT_001050b8 = 0x5354303143424c53` and `DAT_001050b0 = 0xa55a`.
- Instruction 5 (`op=0x1e`):
  - Checks integrity and anti-debugging (`DAT_00105064 == 0`).
  - Sets active track index `DAT_00105060 = 4` and guard `DAT_00105068 = 0x53424c32`.
  - Generates 256-byte S-box via xorshift32 Fisher-Yates shuffle seeded with `(4 * 0x1f3d5b79) ^ 0x7f4a9c13`.
  - Shuffles operation dispatch table `table = [2, 7, 6, 5, 1, 3, 4, 0]`.
- Rounds 0 to 11:
  - Total 12 rounds.
  - Each round starts with `op=0x18`, which updates the 8-element operation mapping `table` via SplitMix64 PRNG seeded with `(round, uVar3, DAT_00105060=4)`.
  - Followed by 8 instructions (`0x10`..`0x17`), mapping to actions 0..7:
    - **Action 0:** `buf[i] ^= Subkey_A[i]`
    - **Action 1:** `buf[i] = (buf[i] + Subkey_B[i]) mod 256`
    - **Action 2:** `buf[i] = (buf[i] - Subkey_B[(i & 0x1f) ^ 0x11]) mod 256`
    - **Action 3:** `buf[i] = Sbox[buf[i]]`
    - **Action 4:** `buf[i] = ROL(buf[i], ((round + i) % 7) + 1)`
    - **Action 5:** `buf[i] = GF_MUL(buf[i], [3, 5, 9, 11, 13, 14, 17, 19][(round + i) & 7])` over $GF(2^8)$ poly $0x11b$
    - **Action 6:** Prefix-XOR loop followed by `buf[0] ^= buf[57]`
    - **Action 7:** Conditional symmetric swap `(i, 57 - i)` if `(round ^ i) & 1 == 0`
- Instruction 114 (`op=0x1f`):
  - Compares transformed buffer against Target 4 at offset `0x1c00 + 4 * 0x3a` (58 bytes):
    `2104ddb5925aff8a7baa1cf8ff3caeaede3fd114157a5cb6d948922e589e6e3ad2c5310e083c69ef559bdcc6b6a73aba06a32096a434e3b05c16`

### 5. Inversion & Key Recovery
- Every round operation is fully invertible:
  - Inverted Action 0: XOR Subkey A.
  - Inverted Action 1: Subtract Subkey B.
  - Inverted Action 2: Add Subkey B with indexed offset.
  - Inverted Action 3: Inverse S-box lookup.
  - Inverted Action 4: Rotate right by `((round + i) % 7) + 1`.
  - Inverted Action 5: $GF(2^8)$ multiply by multiplicative inverse: `[246, 82, 79, 192, 225, 229, 180, 75]`.
  - Inverted Action 6: Recover `b0 = buf[0] ^ buf[57]`, then invert prefix-XOR `buf[i+1] = b[i+1] ^ b[i]`.
  - Inverted Action 7: Same conditional symmetric swap (involution).
- Executed `solve.py` reversing from round 11 down to round 0 on Target 4.

### 6. Result & Verification
- Recovered flag:
  `DUCTF{M41n3_maUL4_53_73r1_MerI_Dun1y4_h4iN_mAng1_5bccf307}`
- Verification against native binary:
  ```bash
  $ ./stoic_vm bliss.sbc "DUCTF{M41n3_maUL4_53_73r1_MerI_Dun1y4_h4iN_mAng1_5bccf307}"
  [+] STOIC VM: Authentic master signature verified! Flag accepted.
  ```

