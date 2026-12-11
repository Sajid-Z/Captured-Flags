===============================================================================
DUCTF 2026 - The Last Lock Writeup
Category: Crypto
Points: 0
Author: Tauseef
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
The archive has finally arrived, but its contents are protected by one last lock.

Recover the flag from the values in the attached file.

Flag format: `DUCTF{...}`

FILES PROVIDED:
--------------
- values.txt

SOLUTION:
---------

1. INITIAL RECONNAISSANCE
   
   Inspected `values.txt`, which provides standard textbook RSA parameters:
   - Modulus `n` (72 decimal digits / 237 bits)
   - Public exponent `e = 65537`
   - Ciphertext `c`

2. ANALYZE THE MODULUS SIZE
   
   The RSA modulus `n = 126655250723894646323442774299885932161342924742361002145939381577871523`
   is only 237 bits long. A 237-bit semiprime is well within the reach of modern
   Multiple Polynomial Quadratic Sieve (MPQS) and Elliptic Curve Method (ECM)
   implementations such as PARI/GP.

3. FACTOR THE MODULUS
   
   Using `cypari2` (PARI/GP Python bindings) with an allocated 512 MB stack,
   `pari.factor(n)` factored `n` into its two prime components in ~30 seconds:
   - `p = 265240058789271407869404973899926291` (118 bits)
   - `q = 477511772927633189669390386841839153` (119 bits)

4. COMPUTE PRIVATE KEY AND DECRYPT
   
   With `p` and `q` recovered:
   - Computed Euler's totient: `phi = (p - 1) * (q - 1)`
   - Computed the modular inverse of `e` modulo `phi`: `d = inverse(e, phi)`
   - Decrypted the ciphertext: `m = pow(c, d, n)`
   - Converted the resulting integer `m` from big-endian bytes to ASCII string.

TOOLS USED:
-----------
- Python 3 (`pycryptodome`, `cypari2`)
- PARI/GP (MPQS factorization)

FLAG: DUCTF{a_long_awaited_prime}
