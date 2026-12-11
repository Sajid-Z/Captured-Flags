===============================================================================
DUCTF 2026 - Small Bits, Big Leak Writeup
Category: Crypto
Points: 500
Author: Kaiser
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
RSA is only as strong as the secrets it keeps. We have an RSA public key and
ciphertext, but a small part of the private key material has leaked: the
lowest 640 bits of phi(N).

Recover the RSA private key, decrypt the ciphertext, and submit the flag.

FILES PROVIDED:
--------------
- rsa_totient_leak.txt (contains `N`, `e`, `c`, and `T`, where `T = phi(N) mod 2^640`)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE
   
   Retrieved `rsa_totient_leak.txt` from the challenge instance, which provides
   hex-encoded RSA parameters:
   - `N`: 2048-bit RSA modulus (`p * q`, with 1024-bit primes `p` and `q`)
   - `e`: `0x10001` (65537)
   - `c`: 2048-bit RSA ciphertext
   - `T`: 640-bit integer equal to `phi(N) mod 2^640`

2. DERIVE SUM OF PRIMES MODULO 2^640
   
   Expanding Euler's totient function for `N = p * q`:
   - `phi(N) = (p - 1)(q - 1) = N - (p + q) + 1`
   
   Reducing modulo `2^640` using the leaked value `T`:
   - `S = (p + q) mod 2^640 = (N + 1 - T) mod 2^640`

3. RECOVER LOW BITS OF p VIA HENSEL LIFTING
   
   Since `p + q ≡ S (mod 2^640)` and `p * q ≡ N (mod 2^640)`, both `p` and `q`
   are roots of the quadratic congruence:
   - `x^2 - S * x + N ≡ 0 (mod 2^640)`
   
   Starting from `x ≡ 1 (mod 2)` (as `p` and `q` are odd primes) and lifting
   bit-by-bit from `k = 1` to `640` via Hensel's lemma yields 8 candidates
   modulo `2^640`. Because `2 || (p - q)`, these collapse to 2 unique values
   modulo `2^638`, corresponding to `p0 = p mod 2^638` and `q0 = q mod 2^638`.

4. FACTOR N WITH COPPERSMITH'S METHOD
   
   Knowing `k = 638` least significant bits of the 1024-bit prime `p` exceeds
   the 50% threshold (`638 > 512`) required by Coppersmith's partial prime
   exposure attack. Writing:
   - `p = 2^638 * x + p0`  (with `0 <= x < 2^386`)
   
   We construct the monic polynomial over `Zmod(N)`:
   - `f(x) = x + p0 * (2^638)^(-1) (mod N)`
   
   Running `f.small_roots(X=2^388, beta=0.49, epsilon=0.03)` in SageMath
   recovers the upper 386 bits `x` on the first candidate, yielding the exact
   factorization `N = p * q`.

5. DECRYPT THE CIPHERTEXT
   
   With `p` and `q` recovered, computed the full totient `phi(N) = (p - 1)(q - 1)`,
   derived the private exponent `d = e^(-1) mod phi(N)`, and decrypted
   `m = c^d mod N` to obtain the flag.

TOOLS USED:
-----------
- SageMath (`small_roots` / Coppersmith lattice reduction)
- Python 3 (Hensel lifting & RSA decryption script `solve.py`)

FLAG: DUCTF{th3_sMalles7_bits_of_a_53cr37_Can_Revea1_7H3_whole_key_anD_3v3RY_le4k_1eaves_4_f00tprin7}

