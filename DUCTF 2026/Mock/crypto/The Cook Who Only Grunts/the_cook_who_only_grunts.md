===============================================================================
DUCTF 2026 Mock - The Cook Who Only Grunts Writeup
Category: crypto
Points: 500
Author: ductf
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
The remote canteen returns an encrypted supper chit and accepts arbitrary chits in
hexadecimal. It replies `1` only when the decrypted chit is a valid “clean slip”,
otherwise it replies `0`.

FILES PROVIDED:
---------------
- None (Network target: `ncat --ssl cbccanteen-421a690adab5.inst.mock.ductf.com 1337`)

SOLUTION:
---------

1. IDENTIFY THE ORACLE

   The supplied ciphertext was 96 bytes: a 16-byte IV followed by five AES-sized
   ciphertext blocks. Submitting it unchanged returned `1`; changing its final byte
   returned `0`. This is a CBC PKCS#7 padding oracle.

2. RECOVER ONE BLOCK AT A TIME

   For a target block `C_i`, submit only `C'_(i-1) || C_i`. CBC decryption gives:

   ```
   P_i = D_k(C_i) XOR C_(i-1)
   ```

   Work from the last byte leftwards. To force a padding length `p`, set every solved
   suffix byte in `C'_(i-1)` to `I[j] XOR p`, where `I = D_k(C_i)`. Try all 256
   possibilities for the current predecessor byte. The sole ciphertext accepted by
   the oracle gives `I[pos] = guess XOR p`, and therefore the plaintext byte.

   At the final byte, a pre-existing longer padding sequence can create a false
   positive. Flip the preceding byte: a real forced `0x01` remains valid, while the
   false positive does not.

3. PIPELINE THE REQUESTS

   Each byte needs up to 256 oracle probes. The solver sends all candidate chits for
   one byte in a single TLS write and reads the ordered `0`/`1` responses. Repeating
   this for the IV/ciphertext pairs recovered all five plaintext blocks.

4. VERIFY AND UNPAD

   The recovered data ended in fifteen `0x0f` bytes, which is valid PKCS#7 padding.
   Removing it left the flag below. The complete solver is stored alongside this
   write-up as `solve.py`.

TOOLS USED:
-----------
- Python 3 (`socket`, `ssl`)
- Custom pipelined CBC padding-oracle solver (`solve.py`)

FLAG:
-----
DUCTF{7h3_c4nte3n_C00k_f11ps_0N3_Bl0Ck_0F_CHa_4ND_5P01ls_7h3_pot}
===============================================================================
