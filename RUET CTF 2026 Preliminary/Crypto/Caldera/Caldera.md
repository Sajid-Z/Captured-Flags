===============================================================================
RUET CTF 2026 Preliminary - Caldera Writeup
Category: Cryptography
Points: 500
Author: HULK
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
Recover `flag.png`.
Flag Format: RUETCTF{...}

FILES PROVIDED:
--------------
- handout.zip containing:
  - caldera (stripped 64-bit ELF binary)
  - handshake.txt
  - probes.enc
  - flag.png.encrypted

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   Decompiled the stripped `caldera` binary with Ghidra (via REA MCP) and
   inspected `.rodata`. The binary implements a two-stage custom cryptosystem
   over GF(2^128) with irreducible polynomial x^128 + x^29 + x^27 + x^2 + 1
   (0x28000005), using internal SHA-256 and SHAKE256 routines:
   - Stage 1: Two linked trace-based (XTR-style) Diffie-Hellman exchanges
     written to `handshake.txt`, whose shared secrets derive 16 round keys for
     a custom 16-round block cipher.
   - Stage 2: A degree-728 secret polynomial F(x) evaluated on 780 SHA-256
     probe inputs with 24 random errors injected, encrypted block-by-block
     into `probes.enc`, followed by sealing and CBC-encrypting `flag.png` into
     `flag.png.encrypted`.

2. BREAKING STAGE 1 (TRACE-DH HANDSHAKE)

   The handshake generates two 236-bit odd private keys `a` and `b`, and
   computes linked exponents `a' = 5*a + L` and `b' = 5*b + L` where
   `L = SHA256("caldera:link")[:16]`. For each public generator pair
   `(G1, G_inv)` and `(H1, H_inv)`, it computes Tr(M^e) and Tr(M^-e) where M
   is the 3x3 companion matrix of T^3 + X1*T^2 + X_inv*T + 1.

   Factoring the two generator polynomials over GF(2^128) revealed the flaw:
   - P_G(T) = T^3 + G1*T^2 + G_inv*T + 1 reduces over GF(2^128) into a linear
     factor (T + alpha) and an irreducible quadratic factor (T^2 + u*T + alpha^-1).
     Since ord(alpha) = 2^128 - 1 is smooth (largest prime factor 46 bits),
     solving DLP for alpha^a in GF(2^128)* recovers `a mod (2^128 - 1)`.
   - P_H(T) is irreducible over GF(2^128) with roots of order dividing
     2^256 + 2^128 + 1. Using Cantor-Zassenhaus in GF(2^128)[T]/(P_H) and
     Pohlig-Hellman on the smooth prime factors
     {3, 7, 13, 97, 193, 241, 673, 769, 22253377} gives `5*a + L mod M_H` up
     to 3 Frobenius conjugates, yielding `a mod (M_H / 3)`.
   - Combining with `a = 1 (mod 2)` via CRT fixes ~202 bits of `a`, leaving
     only ~34 unknown bits.
   - Baby-Step Giant-Step (BSGS) in GF(2^128)[T]/(Q_G) on beta^a recovers the
     exact 236-bit private key in ~13 seconds:
     a = 0xd92244674a095b369de5812da5cce17a0bcd9f88e21d2753ba88a112d65
   - Computing the companion matrix powers on (B1, B_inv) and (D1, D_inv)
     yields the four shared secrets (S1, S1_inv, S2, S2_inv).

3. INVERTING THE 16-ROUND BLOCK CIPHER

   SHAKE256("caldera:kdf:" || S1 || S1_inv || S2 || S2_inv) produces 16 round
   keys. Each round performs:
   - 16-byte XOR with round key
   - Trace of a conjugated 2x2 matrix power Tr((P^-1 * [[x, a], [1, 0]] * P)^e)
   - AES-like ShiftRows permutation
   - MixColumns over GF(2^8) (modulus 0x169) with circulant matrix [5, 9, 13, 2]

   Because trace is invariant under conjugation, the nonlinear layer simplifies
   to the Dickson polynomial D_e(x, a) over GF(2^128). Since gcd(e, 2^256 - 1) = 1,
   it is inverted directly by D_{e^-1 mod (2^256 - 1)}(y, a^e). Inverting
   MixColumns, ShiftRows, D_e, and the XOR round key across all 16 rounds
   decrypts all 780 blocks of `probes.enc`.

4. REED-SOLOMON DECODING OF PROBES

   Each decrypted probe block is y_i = F(x_i) (+ e_i for 24 random indices),
   where x_i = SHA256("caldera:probe:" || uint32_be(i))[:16] and F(x) has
   degree 13 * 7 * 8 = 728. Since 24 <= floor((780 - 729) / 2) = 25, Gao's
   Reed-Solomon decoder (product tree + Lagrange interpolation + polynomial
   EEA over GF(2^128)) uniquely recovers F(x) with zero remainder, all 24
   faulty indices, and the error XOR sum E_xor = XOR(e_i).

5. FUNCTIONAL DECOMPOSITION ("PEELING") OF F(x)

   F(x) has the nested structure:
   F(x) = L(D_7(D_13(c3*x + k0, c1) + k1, c2)) + k2
   where L(z) = z^8 + l2*z^4 + l1*z^2 + l0*z is an invertible linearized
   polynomial over GF(2^128).

   Peeling each layer algebraically in characteristic 2:
   - From F[728], F[364], F[182], F[91]: extract g91 = F[728]^(1/8) and
     l2, l1, l0 directly, then recover G(x) = D_7(H(x), c2) from top to bottom.
   - From degrees 91 down to 78 of G(x): only H(x)^7 contributes, so
     h13 = g91^(7^-1 mod (2^128 - 1)) and all coefficients h12..h0 of H(x)
     follow uniquely. Degree 65 of G + H^7 gives c2, and F(0) + L(G(0)) gives k2.
   - From H(x) = D_13(c3*x + k0, c1) + k1: h13 gives c3, h12 gives k0, and
     substituting x = (U + k0)/c3 reveals c1 (coeff of U^11) and k1 (constant).

6. DECRYPTING FLAG.PNG

   Hashing the recovered parameters, E_xor, and sorted 24 faulty indices with
   SHAKE256("caldera:seal:" || ...) yields (seal_a, seal_b). For each of the
   586 ciphertext blocks of `flag.png.encrypted`:
   - Invert the 16-round block cipher and undo CBC XOR with the previous block
   - Invert the sealing layer D_19(W, seal_a) + seal_b
   - Invert L (as a 128x128 GF(2) matrix), D_7, D_13, and c3*P + k0
   - Strip PKCS#7 padding (3 bytes of 0x03)

   The output is a valid 9,373-byte PNG displaying the flag.

TOOLS USED:
-----------
- Ghidra (via REA MCP) / objdump
- SageMath 10.9 (stage1.sage, stage2.sage)

FLAG: RUETCTF{C41d3r4_X7R_8595_FR083n1U5_p331_WVFU24UU}
