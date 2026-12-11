# Small Bits, Big Leak - Analysis

## Step 1: Problem Statement & Initial Recon
- **Challenge:** Small Bits, Big Leak (crypto, 500 pts, Author: Kaiser)
- **Description:** We have an RSA public key and ciphertext, and the lowest 640 bits of $\varphi(N)$ have leaked: $T = \varphi(N) \bmod 2^{640}$.
- **Instance URL:** `https://rtf-93d007bd9de5.inst.ductf.com`
- Downloaded `rsa_totient_leak.txt` from the instance URL into `files/rsa_totient_leak.txt`.
- Parameters:
  - $N$: 2048-bit RSA modulus (hex encoded)
  - $e$: `0x10001` (65537)
  - $c$: ciphertext (hex encoded)
  - $T$: $\varphi(N) \bmod 2^{640}$ (hex encoded)

## Step 2: Mathematical Vulnerability & Attack Plan
1. Since $\varphi(N) = (p-1)(q-1) = N - (p+q) + 1$, knowing $T = \varphi(N) \bmod 2^{640}$ directly reveals:
   $$S = (p + q) \bmod 2^{640} = (N + 1 - T) \bmod 2^{640}$$
2. Since $p \cdot q = N$, $p \bmod 2^{640}$ and $q \bmod 2^{640}$ satisfy the quadratic congruence:
   $$x^2 - S x + N \equiv 0 \pmod{2^{640}}$$
3. Using Hensel lifting (bit-by-bit recovery of $x$ from LSB to MSB), we can solve $x^2 - S x + N \equiv 0 \pmod{2^{640}}$ to obtain the lowest $638$ bits of $p$ uniquely (up to swapping $p$ and $q$), say $p_0 = p \bmod 2^{638}$.
4. Since $p \approx 2^{1024}$ and we know $638 > 512$ LSBs of $p$, we can write $p = 2^{638} x + p_0$ where $|x| < 2^{386}$.
5. Applying Coppersmith's method (`small_roots` on $f(x) = x + p_0 \cdot (2^{638})^{-1} \pmod N$ with $\beta = 0.49$) recovers $x$ and factors $N$.

## Step 3: Exploitation & Flag Recovery (KEY FINDING)
- Ran `solve.py` using SageMath (`sage solve.py`).
- Hensel lifting produced 8 candidates modulo $2^{640}$, which collapse to 2 unique candidates modulo $2^{638}$ (corresponding to $p \bmod 2^{638}$ and $q \bmod 2^{638}$).
- Coppersmith's `small_roots` recovered the upper 386 bits on the first candidate:
  - `p = 0xd6d7902553d743302d66de140792beae8c4d85c39c8fd5197bd31fdc749a16361ae7ac7d506281d82b7107a532881398a7edde7b4497cdd37707df8d01677a0d11bb7e639256c77bdfadd2b44ae681d2ad19a5c984c272455048c9e90eb6576a8d14cac8f93f313a93127f003fc287717823025737042ebd916e333e99afa247`
  - `q = 0xcd17348e57923d0f8a17150934582583a3d05e1202b5f7034d97e91bf3155725934872c4134e3eb7fb6a7ab029d314eae998185c7b57339b21424477aaa4559d134837965685207d1b46b288a522bb21ce690de736e0fd57f70007850aacbd6ae69f53539a8e8c27d5fe245bc79d860eabac8c8c3a0a4d5c2c2929bfe940cc2b`
- Decrypted the ciphertext $c$ using $d = e^{-1} \bmod (p-1)(q-1)$:
  - **Flag:** `DUCTF{th3_sMalles7_bits_of_a_53cr37_Can_Revea1_7H3_whole_key_anD_3v3RY_le4k_1eaves_4_f00tprin7}`

