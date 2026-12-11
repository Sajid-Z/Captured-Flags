===============================================================================
DUCTF 2026 - Sorol Bijgonit Writeup
Category: Cryptography
Points: 500
Author: @sh (challenge author)
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
Recover an AES-CTR encrypted flag from a projective octonion produced by a
shuffled word of generator indices. The flag format is ductf{...}.

FILES PROVIDED:
--------------
- files/chall.py
- files/output.txt

SOLUTION:
---------

1. UNDERSTAND THE OCTONION CONSTRUCTION

   The challenge generates 1,024 integer octonions. Generator t consists of the
   first eight bytes of SHA-512(t.to_bytes(2, "big")). A word contains every
   index once, plus 20 random repeats, and is shuffled to length 1,044.

   Each six-entry block [g0,g1,g2,g3,g4,g5] builds an octonion u by left
   multiplying all six generators, then right multiplying g2,g3,g4,g5.
   The accumulator starts at 1 and is updated as x = x*u for all 174 blocks.

   The output removes the coordinate gcd, then publishes only the projective
   vector v = x / x[pivot] modulo q = 2^16384. Here pivot = 0 and v[0] = 1.
   The AES key is SHA-256 of the original word encoded as two-byte big-endian
   indices. Therefore both the repeated indices and their order are needed.

2. LIFT THE PROJECTIVE VECTOR BACK TO AN INTEGER OCTONION

   The octonion norm N(a) is the sum of the squares of its eight coordinates.
   Although multiplication is non-associative, the norm is multiplicative:

       N(a*b) = N(a) N(b)
       N(u) = N(g0) N(g1) N(g2)^2 N(g3)^2 N(g4)^2 N(g5)^2

   Every generator occurs at least once. This gives a large known divisor of
   the raw accumulator norm. Removing the coordinate gcd can remove norm
   factors, so I discarded small primes and used the candidate divisor

       D = product of p^e over all N(g_t), keeping only primes p > 31.

   D has 13,089 bits. This choice works for the supplied instance; it is not a
   general guarantee for arbitrary generated instances. The recovered integer
   satisfies the norm constraint, and the final word replay verifies it.

   Construct the lattice of integer vectors compatible with the output:

       L = { z in Z^8 : z_i = z_0*v_i (mod q) }.

   Its initial row basis is v followed by q*e1,...,q*e7. After LLL reduction,
   call the basis B and write the unknown integer vector as x = c*B.

   Plain LLL does not isolate x: unrelated lattice vectors have coordinates
   around 14,336 bits, while the true primitive x reaches 14,484 bits.
   The norm divisor supplies the extra condition

       c * (B*B^T) * c^T = 0 (mod D).

   Linearize this quadratic equation into the 36 monomials c_i*c_j, i <= j.
   Build their modular-kernel lattice and reduce it with LLL. For this output,
   the first short row has 295-bit entries, while the other rows are around
   365-366 bits. Reshape it into a symmetric 8x8 matrix M.

   M has rank one and equals c^T*c, up to sign. Taking an integer square root
   of a nonzero diagonal entry recovers c, hence x = c*B. All eight projective
   congruences match. Its norm factors completely over the generator-norm
   primes, providing another check.

3. PEEL GENERATORS USING MOUFANG IDENTITIES

   Ordinary right division by a candidate generator fails because parentheses
   cannot be freely moved. Instead, suppose the current state has the form

       X = A * (Y*g).

   A Moufang identity gives the useful transformation

       (conj(g)*X)*conj(g) = N(g) * ((conj(g)*A)*Y).

   Thus a genuine trailing right factor makes the sandwich numerator
   coordinatewise divisible by N(g). The test can be made very cheap using

       (h*X)*h = 2*Re(h*X)*h - N(h)*conj(X).

   With h = conj(g), Re(h*X) is the coordinate dot product of g and X.
   I test this dot product modulo N(g) after removing factors 2,3,5,7.
   Those small primes can be lost during primitive normalization. Occasional
   accidental hits are handled by branching and validating the whole block.

   Four sandwich steps discover g5,g4,g3,g2, stripping the four right factors
   from u. The remaining right operand begins with the corresponding four
   left factors. Because they are now known, shift them using the left
   Moufang identity:

       a*(b*(a*y)) = ((a*b)*a)*y.

   The right operand is then g1*g0. Two more sandwich steps reveal g0,g1.
   The reconstructed block is therefore

       [first_pair_hit, second_pair_hit, reverse(four_tail_hits)].

   Rebuild its exact u, calculate primitive(X*conj(u)), and keep a candidate
   only when it reduces the maximum coordinate length by more than 30 bits.
   Correct blocks reduce it by approximately 80 bits; a wrong candidate
   generally increases it. Exactly one block survives at each step here.

   The final block was [577,383,319,854,473,487]. Removing it reduces the
   coordinate length from 14,484 to 14,407 bits. Repeating backwards recovers
   all 174 blocks and finishes at the scalar unit, up to a global sign.

4. DERIVE THE AES KEY AND VERIFY

   The recovered word has length 1,044, includes all 1,024 indices, and has
   exactly 20 additional occurrences. Replaying the original octonion circuit
   reproduces all eight published projective coordinates exactly.

   Encode each recovered index as two big-endian bytes, hash the concatenation
   with SHA-256, and decrypt using AES-CTR with the supplied nonce.

   Result:

       ductf{134rN_s0M3_4lgebra_s0n}

5. REPRODUCE THE SOLUTION

   The existing multi-file solver can rerun recovery and verification with:

```bash
cd "crypto/Sorol Bijgonit"
~/.venv/bin/python solve.py --rebuild
```

   A standalone solver is also saved as solve_standalone.py. It reads only
   files/output.txt and does not use recovered_word.json or any .sobj cache:

```bash
sage -c 'import runpy; runpy.run_path("solve_standalone.py", run_name="__main__")'
```

   It needs SageMath for octonion arithmetic and LLL, plus PyCryptodome for AES.
   On this machine PyCryptodome lives in ~/.venv, so the script includes a
   fallback to that interpreter when it is unavailable inside Sage.

   Complete standalone solver:

```python
#!/usr/bin/env sage
"""Complete Sorol Bijgonit solve from files/output.txt, with no saved artifacts."""
from sage.all import *
from hashlib import sha256, sha512
from pathlib import Path
import ast
import subprocess
import sys

ROOT = Path(__file__).resolve().parent
sys.set_int_max_str_digits(0)
data = dict((k, ast.literal_eval(value))
            for line in (ROOT / 'files/output.txt').read_text().splitlines()
            for k, value in [line.split(' = ', 1)])
q = ZZ(1) << 16384
v = vector(ZZ, data['v'])
O = OctonionAlgebra(ZZ)
gens = [O(list(sha512(t.to_bytes(2, 'big')).digest()[:8])) for t in range(1024)]
norms = [sum(z*z for z in g.vector()) for g in gens]

def primitive(x):
    w = vector(ZZ, x.vector())
    return O(list(w / gcd(w)))

def block(word):
    u = O.one()
    for t in word:
        u = gens[t] * u
    for t in word[2:]:
        u *= gens[t]
    return u

# Recover the integer vector using its norm's known divisors.
D = prod(p**e for N in norms for p, e in factor(N) if p > 31)
B = diagonal_matrix(ZZ, [1] + [q]*7, sparse=False)
B[0] = v
B = B.LLL()
G = B * B.transpose()
pairs = [(i, j) for i in range(8) for j in range(i, 8)]
coeffs = [G[i, j] * (1 if i == j else 2) % D for i, j in pairs]
j = next(i for i, a in enumerate(coeffs) if gcd(a, D) == 1)
pairs[0], pairs[j] = pairs[j], pairs[0]
coeffs[0], coeffs[j] = coeffs[j], coeffs[0]
C = identity_matrix(ZZ, 36, sparse=False)
C[0, 0] = D
for i in range(1, 36):
    C[i, 0] = -coeffs[i] * inverse_mod(coeffs[0], D) % D

x = None
for row in C.LLL():
    M = matrix(ZZ, 8)
    for z, (i, j) in zip(row, pairs):
        M[i, j] = M[j, i] = z
    if M.rank() != 1:
        continue
    if next(z for z in M.diagonal() if z) < 0:
        M = -M
    k = next(i for i in range(8) if M[i, i])
    if not M[k, k].is_square():
        continue
    c = vector(ZZ, [z // M[k, k].isqrt() for z in M[k]])
    if c.column() * c.row() != M:
        continue
    x = primitive(O(list(c * B)))
    assert all((x.vector()[i] - x.vector()[0]*v[i]) % q == 0 for i in range(8))
    break
assert x is not None

# Primitive normalization can remove small-prime factors of generator norms.
cores = []
for N in norms:
    for p in [2, 3, 5, 7]:
        while N % p == 0:
            N //= p
    cores.append(N)

def candidates(state):
    sv = state.vector()
    for t, g in enumerate(gens):
        if sv.dot_product(g.vector()) % cores[t] == 0:
            h = g.conjugate()
            yield t, primitive((h * state) * h)

def recover_block(original):
    options = []
    def search(state, tail, pair=None):
        if pair is None:
            if len(tail) < 4:
                for t, z in candidates(state):
                    search(z, tail + [t])
                return
            for t in tail:
                state = primitive(gens[t] * state)
            search(state, tail, [])
        elif len(pair) < 2:
            for t, z in candidates(state):
                search(z, tail, pair + [t])
        else:
            word = pair + list(reversed(tail))
            back = primitive(original * block(word).conjugate())
            before_bits = max(abs(z).nbits() for z in original.vector())
            after_bits = max(abs(z).nbits() for z in back.vector())
            if after_bits < before_bits - 30:
                options.append((word, back))
    search(original, [])
    assert len(options) == 1
    return options[0]

blocks = []
for _ in range(174):
    word, x = recover_block(x)
    blocks.insert(0, word)
assert x == O.one() or x == -O.one()
word = sum(blocks, [])
assert len(word) == 1044 and set(word) == set(range(1024))

# Replay the original circuit as an independent check.
check = O.one()
for w in blocks:
    check *= block(w)
check = vector(ZZ, primitive(check).vector())
pivot = next(i for i, z in enumerate(check) if z % 2)
assert check * inverse_mod(check[pivot], q) % q == v
print('Verified all eight published coordinates.', flush=True)
key = sha256(b''.join(t.to_bytes(2, 'big') for t in word)).digest()
try:
    from Crypto.Cipher import AES
    flag = AES.new(key, AES.MODE_CTR, nonce=data['nonce']).decrypt(data['ct'])
except ImportError:
    # This machine keeps PyCryptodome in ~/.venv, separate from Sage.
    code = ('import sys; from Crypto.Cipher import AES; '
            'k,n,c=map(bytes.fromhex,sys.argv[1:]); '
            'sys.stdout.buffer.write(AES.new(k,AES.MODE_CTR,nonce=n).decrypt(c))')
    flag = subprocess.check_output([
        str(Path.home() / '.venv/bin/python'), '-c', code,
        key.hex(), data['nonce'].hex(), data['ct'].hex()])
assert flag.startswith(b'ductf{') and flag.endswith(b'}')
print(flag.decode())
```

   Verified output:

```text
Verified all eight published coordinates.
ductf{134rN_s0M3_4lgebra_s0n}
```

TOOLS USED:
-----------
- SageMath: integer octonions, factorization, matrix arithmetic, and LLL
- Python: parsing, word reconstruction, and SHA-256 key derivation
- PyCryptodome: AES-CTR decryption

FLAG: ductf{134rN_s0M3_4lgebra_s0n}
