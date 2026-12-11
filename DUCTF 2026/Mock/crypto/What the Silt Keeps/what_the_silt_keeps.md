===============================================================================
DUCTF 2026 Mock - What the Silt Keeps Writeup
Category: crypto
Points: 500
Author: ductf
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
The old gauge pillars at Sadarghat have measured the river since before any of us were born.
Two of them stand in the current, and the ghat-master chalks only their product on the board
each dawn, never the heights themselves.

This monsoon the silt rose and swallowed the lower marks of one pillar; only its upper reaches
still show above the waterline. The boatmen swear the river keeps its own ledger and will not be
hurried, least of all by a gonoroom arguing over cha money at the jetty.

Read the drowned pillar to its full height and the ghat will let you pass.

FILES PROVIDED:
--------------
- None (Network target: `ncat --ssl silt-f87b0398bd0d.inst.mock.ductf.com 1337`)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE
   
   Connecting to the remote service over TLS (with SNI enabled) gives the Sadarghat gauge-house prompt:
   - `board total`: a 1024-bit integer representing the modulus $N = p \cdot q$.
   - `submerged marks`: $k = 180$, denoting the number of missing lower bits.
   - `reading above the silt`: a 512-bit integer $p_{upper}$ where the lowest 180 bits are zeroed out.
   - Prompt expects the full recovered prime factor: `mark <number>`.

2. MATHEMATICAL MODELING
   
   The challenge presents an RSA modulus $N = p \cdot q$ where $p$ and $q$ are balanced 512-bit primes,
   and the upper $512 - 180 = 332$ bits of $p$ are revealed.
   
   We have:
     $p = p_{upper} + x_0 \quad \text{with } 0 \le x_0 < 2^{180}$
   
   According to Coppersmith's theorem for finding roots of modular univariate polynomials (and
   Howgrave-Graham's lattice-based reformulation), an unknown portion of size $X$ of an RSA prime
   factor $p$ can be recovered in polynomial time whenever:
     $X < N^{0.25} \approx 2^{256}$
   
   Here, $X = 2^{180} \ll 2^{256}$, placing the challenge well within the theoretical Coppersmith bound.

3. CONSTRUCTING THE POLYNOMIAL AND LATTICE
   
   Define the monic linear polynomial:
     $f(x) = x + p_{upper} \pmod N$
   
   Since $f(x_0) = p \equiv 0 \pmod p$, where $p \mid N$ and $p \ge N^{\beta}$ (with $\beta \approx 0.5$),
   $x_0$ is a small root modulo an unknown divisor $p$ of $N$.
   
   Using SageMath's built-in `f.small_roots(X=2**180, beta=0.45)`:
   - Constructs a Howgrave-Graham lattice of polynomials whose roots modulo $p$ are preserved.
   - Reduces the lattice basis via LLL to find short vectors corresponding to polynomials over $\mathbb{Z}$.
   - Finds integer roots over $\mathbb{Z}$ via standard root finding.

4. RECOVERY AND VALIDATION
   
   Running the LLL reduction in SageMath finishes in less than 1 second, returning the exact 180-bit integer:
     $x_0 = \text{int}(\text{roots}[0])$
     $p = p_{upper} + x_0$
   
   We verify that $N \pmod p == 0$, fully factoring $N$.

5. SUBMISSION
   
   Sending `mark <p>\n` to the service prompts the gate to open:
     `the ghat opens: DUCTF{7h3_5il7eD_p11laRs_oF_54Dargh47_571ll_mU17iP1y_to_7H3_moN5ooN_7iDe}`

TOOLS USED:
-----------
- Python 3 (`ssl`, `socket`, `re`)
- SageMath 10.9 (univariate polynomial `small_roots` / LLL lattice reduction)

FLAG: DUCTF{7h3_5il7eD_p11laRs_oF_54Dargh47_571ll_mU17iP1y_to_7H3_moN5ooN_7iDe}

