===============================================================================
DUCTF 2026 - Silent Pool Writeup
Category: Cryptography
Points: 458
Author: Tauseef
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
The pool published 40 valid ECDSA signatures and an encrypted payout. Recover
the payout key from the audit capture and decrypt the sealed flag. The challenge
is entirely offline.

FILES PROVIDED:
--------------
- desc.txt
- files/silent pool.zip (instance.json, challenge.py, protocol.py)

SOLUTION:
---------

1. INSPECT THE NONCE GENERATOR

   protocol.py uses secp256k1 ECDSA. Each job ID deterministically provides nine
   polynomial terms t_ij, a mixing value m_i, and bounds for two random offsets.
   challenge.py generates every signing nonce as

       k_i = sum_j(c_j * t_ij) + u_i + m_i * v_i  (mod N).

   The nine coefficients c_j are shared across all signatures. Both offsets
   are small signed integers: their bounds are among 48, 56, 64, and 72 bits.
   The public job IDs reveal which bound applies to each offset.

2. TURN ECDSA INTO LINEAR CONGRUENCES

   For private key d, message hash z_i, and signature (r_i, s_i), ECDSA gives

       s_i * k_i = z_i + r_i * d  (mod N).

   Multiplying by the inverse of s_i and substituting the nonce formula gives

       sum_j(c_j * t_ij) - r_i*s_i^(-1)*d + u_i + m_i*v_i
           = z_i*s_i^(-1)  (mod N).

   Write this as A_i*g + u_i + m_i*v_i = b_i, where g contains the nine
   coefficients and d. All A_i and b_i are computable from instance.json.

3. ELIMINATE THE TEN GLOBAL UNKNOWNS

   The first ten rows of A are invertible modulo N. For the remaining 30 rows,
   compute F = A_tail * A_head^(-1) and t = b_tail - F*b_head. Then the only
   unknowns in the remaining equations are the small offsets:

       u_tail - F*u_head + diag(m_tail)*v_tail
           - F*diag(m_head)*v_head = t  (mod N).

   This is an affine lattice condition on the 80 offsets (40 u values and 40 v
   values). For each dependent u coordinate, multiples of N account for the
   modular reduction.

4. RECOVER THE SMALL OFFSETS WITH LLL

   Build a lattice basis with 40 free v rows, ten free u rows, 30 modulus rows,
   and one affine embedding row. This produces an 81-dimensional lattice.
   Scale each u_i and v_i by 2^(72 - its_bit_bound), so all valid offsets have
   similar coordinate sizes. Set the embedding coordinate to 2^72.

   The true offset vector is far shorter than an ordinary lattice vector.
   Running fpylll's LLL reduction exposes a row whose embedding coordinate is
   +/-2^72 and whose other coordinates satisfy every published offset bound.

5. RECOVER THE KEY AND OPEN THE VAULT

   Substitute the recovered offsets into the first ten equations and solve
   A_head*g = b_head - u_head - diag(m_head)*v_head modulo N. This yields d and
   all nine coefficients. The private key is

       a4a99a0ec9d1dfca33850d36b66be6cf1b7d2eb4cefebbeac9756f1371de5e98

   Its derived public key matches instance.json. The recovered nonces satisfy
   all 40 ECDSA equations. protocol.py derives the AES-GCM key from d, the nine
   coefficients, and the published salt using HKDF-SHA256. Decrypting the vault
   with the published nonce and associated data authenticates successfully and
   returns the flag.

6. REPRODUCE

   Extract the ZIP into this folder's extracted/ directory, then run:

       /home/abdullah790/.venv/bin/python solve.py

   The script prints the recovered private key, coefficients, and flag. Its
   source is in solve.py beside this writeup.

TOOLS USED:
-----------
- Python 3.13
- fpylll (LLL lattice reduction)
- cryptography (public-key verification, HKDF, AES-GCM)

FLAG: DUCTF{silent_pool_b62aafb4c54c20a6ccb84fbd804594b93160fc02}
