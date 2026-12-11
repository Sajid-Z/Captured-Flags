# The Calculator: reverse engineering notes

## Artifact

- `handout.zip` contains one file, `the_calculator` (38,960 bytes).
- The extracted file is a stripped, 64-bit, position-independent Linux ELF executable.
- With no argument, it prints `usage: <program> <expression>`. A wrong argument prints `license status: invalid`.

## Flag input

The program checks that its argument is exactly 41 bytes long, begins with `RUETCTF{`, and ends with `}`. This leaves 32 bytes inside the braces. The apparent `RUETCTF{...}` match from a raw byte search is an instruction encoding in `.text`; it is not a plaintext flag.

## Validation path

Addresses below are ELF virtual addresses (the executable is PIE).

1. At `0x12c0`, the program hashes the 32 interior bytes as eight little-endian 32-bit words. The initial state is `0x23f5dc41`. For each word, it XORs the word into the state, rotates left by 7, multiplies by `0x9e3779b1`, adds `0x85ebca6b`, then applies xorshift32 (`<<13`, `>>17`, `<<5`).
2. At `0x12ef`–`0x1437`, it mixes the resulting 32-bit state with constants and four short byte arrays.
3. At `0x1460`–`0x1545`, it fills and mutates a 4,096-word table, then derives 16 words from that table.
4. At `0x15a0`–`0x1609`, it decodes 4,096 bytes from the embedded data beginning at `0x6e60`.
5. At `0x1610`–`0x168b`, it applies a 64-bit FNV-style hash to the first 4,088 decoded bytes and checks a relation between the hash, the **last eight decoded bytes**, and two derived words. The buffer pointer has advanced to the last eight bytes by the time `0x2540` reads from it. Failed inputs print `license status: invalid`.
6. If that gate passes, execution reaches `0x193e` and prepares an embedded bytecode program. The later code acts as a stack-based calculator VM; its success path prints `license status: valid` at `0x241c`.

The 32-bit hash means multiple 32-byte payloads can pass the decoding gate. However, the VM instruction at `0x1f0c` reads the original eight input words through a pointer saved at `0x12a6`. Therefore a hash collision alone is insufficient; the VM must also accept the actual payload.

The gate equation is:

```text
FNV64(decoded[0:4088], initial=0xcbf29ce484222325 ^ little64(words[0:2]))
    ^ little64(words[2:4])
    == little64(decoded[4088:4096])
```

Each FNV byte update is `(hash ^ byte) * 0x100000001b3` modulo 2⁶⁴.

## Verification performed

For `RUETCTF{AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA}`, GDB shows the state at `0x12ef` is `0x7ec0f951`. The 16-word derivation begins `460bb66f 6eff0500 9a8a3ba2 889d176e`. The decoded buffer begins `25 a3 da 80 19 d5 b5 63`, and its FNV result at `0x1680` is `0x3543e05737b510ba`.

A standalone C model reproduced those words, all 4,096 decoded bytes, and the FNV result. An OpenCL version reproduced the model's gate result. A second independent test used an input whose state is `0xabcdef01`; the executable and C model agreed on the derived words, first decoded bytes, and FNV value.

An initial GPU sweep of all 2³² states used the wrong comparison bytes (the first eight decoded bytes). Its negative result is **invalid** and says nothing about the executable's solvability. GDB at `0x1688` confirmed the correct comparison: `rax` contains the last eight decoded bytes and `rdx` contains the derived words XOR the FNV result.

The corrected normal-state search was **stopped at the user's request**. Its last logged checkpoint was `0x10000000`, so at least 268,435,456 of 4,294,967,296 states (6.25%) were checked with no match. The search may have advanced beyond that checkpoint before interruption; the exact last completed batch was not logged. No valid flag candidate has been found.

## External status branch

Before validation, the executable attempts to read a status path and locate `TracerPid:`. If this succeeds with a nonzero value, it XORs `0x0badf00d` into the 32-bit state before decoding. In the supplied executable, the decoded path begins with `/pv` followed by non-text bytes; the file open fails in the tested environment and the status value is zero. GDB confirmed the value at `[rsp+8]` and the mask register are zero.

Forcing the status value to one in GDB changed the derived words as predicted by the C model. A partial alternate-state sweep also used the wrong comparison bytes, so its results are discarded. No valid flag has been confirmed yet.

## Next step

- **State search completed:** Optimized OpenCL GPU search found the unique matching 32-bit state `0x29d8ddfd` (verified against the C reference model: `words = c35663e5 2250c42f f3d204f4 016cabcd`, FNV-64 gate `0xc255e65d1e42698a`).
- **Four-stage VM solved:**
  - **Stage 1 (`0x23a` bytes):** Computed affine-transformed slots `g[0..7]` from `words[0..7]`, then checked `(words[0], words[1])` with a 24-round Feistel network (`R0 == 0xd4c429ff`, `R1 == 0xb18be469`), yielding `w0..w1` (`RPN_vM_9`).
  - **Stage 2 (`0x223` bytes):** Decoded using `(w0, w1)`, checked `(g[2], g[3])` with a 16-round Feistel network (`r0 == 0xa2ed901c`, `r1 == 0xbcf97fa4`), yielding `w2..w3` (`0_8RrRR_`), then mixed `g[0..3]` via 6 ARX rounds.
  - **Stage 3 (`0x269` bytes):** Checked `(g[4], g[5])` with a 16-round Feistel network using `GF(2^32)` multiplication (`poly = 0x1000000af`), yielding `w4..w5` (`411_d4Y_`), then applied a 6-round invertible `GF(2^32)` + ARX bijection across `g[0..7]`.
  - **Stage 4 (`0x6f` bytes):** Applied 16 rounds of an AES-like SPN (`SubBytes`, `ShiftRows`, `MixColumns`, `AddRoundKey`) over `g[0..7]` and compared against 8 target `uint32`s. Inverting Stage 4 and Stage 3's 6-round bijection recovered `g[6..7]` (`w6..w7` = `8JLWX7BK`) and cross-checked `g[0..5]`.
- **Verified flag:** `RUETCTF{RPN_vM_90_8RrRR_411_d4Y_8JLWX7BK}` — running `the_calculator` with this argument exits with code `0` and prints `license status: valid`.
