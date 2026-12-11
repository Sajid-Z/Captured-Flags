# The Last Lock - Analysis

## Step 1: Initial Inspection
- Read `desc.txt` and `files/values.txt`.
- Standard RSA parameters provided:
  - `n = 126655250723894646323442774299885932161342924742361002145939381577871523` (72 decimal digits, 237 bits)
  - `e = 65537`
  - `c = 31588244710519996921798267089600679723293990651221135487790575039624949`

## Step 2: Factorization of `n` and Decryption (Key Finding)
- Since `n` is a 237-bit (72-digit) RSA modulus, it is small enough to be factored directly using PARI/GP (`cypari2`) with MPQS/ECM after increasing the PARI stack (`pari.allocatemem(512 * 1024 * 1024)`).
- Prime factors recovered in ~30 seconds:
  - `p = 265240058789271407869404973899926291` (118 bits)
  - `q = 477511772927633189669390386841839153` (119 bits)
- Computed Euler's totient $\phi(n) = (p - 1)(q - 1)$, private exponent $d \equiv e^{-1} \pmod{\phi(n)}$, and plaintext $m \equiv c^d \pmod n$.
- Recovered plaintext / flag: `DUCTF{a_long_awaited_prime}`

