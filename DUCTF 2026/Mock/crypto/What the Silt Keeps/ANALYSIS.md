# Analysis: What the Silt Keeps

## Challenge Overview
- **Category:** Crypto
- **Points:** 500
- **Service:** `ncat --ssl silt-f87b0398bd0d.inst.mock.ductf.com 1337`
- **Description:**
  > The old gauge pillars at Sadarghat have measured the river since before any of us were born.
  > Two of them stand in the current, and the ghat-master chalks only their product on the board each dawn, never the heights themselves.
  > This monsoon the silt rose and swallowed the lower marks of one pillar; only its upper reaches still show above the waterline. The boatmen swear the river keeps its own ledger and will not be hurried, least of all by a gonoroom arguing over cha money at the jetty.
  > Read the drowned pillar to its full height and the ghat will let you pass.

## Key Observations & Parameters
- Connection: TLS on `silt-f87b0398bd0d.inst.mock.ductf.com:1337` (requires SNI hostname).
- Server outputs:
  - `board total` ($N$): 1024-bit RSA modulus ($p \cdot q$).
  - `submerged marks` ($k$): 180 bits unknown.
  - `reading above the silt` ($p_{upper}$): 512-bit integer, with the lower 180 bits set to 0.
- Mathematical Model:
  - $p = p_{upper} + x_0$ where $0 \le x_0 < 2^{180}$.
  - Coppersmith's partial key/factor theorem (Howgrave-Graham formulation) states that we can find unknown low bits $x_0$ of prime factor $p$ of $N$ if $x_0 < N^{0.25} = 2^{256}$.
  - Here $k = 180 < 256$, comfortably below the theoretical limit.
  - Using SageMath's univariate polynomial `small_roots` on $f(x) = x + p_{upper} \pmod N$ with bound $X = 2^{180}$ and $\beta = 0.45 \approx 0.5$, the small root $x_0$ is recovered in under 1 second via LLL reduction.

## Solve Process & Verification
1. Created automated solver in `crypto/What the Silt Keeps/solve.py`.
2. Connects to the SSL socket with SNI, parses $N, k, p_{upper}$.
3. Constructs polynomial $f(x) = x + p_{upper} \in (\mathbb{Z}/N\mathbb{Z})[x]$.
4. Calls `f.small_roots(X=2**submerged, beta=0.45)`.
5. Extracts root $x_0$, computes $p = p_{upper} + x_0$, and verifies $N \pmod p == 0$.
6. Submits `mark <p>\n` to the server.
7. Server response:
   ```
   the ghat opens: DUCTF{7h3_5il7eD_p11laRs_oF_54Dargh47_571ll_mU17iP1y_to_7H3_moN5ooN_7iDe}
   ```

## Flag
`DUCTF{7h3_5il7eD_p11laRs_oF_54Dargh47_571ll_mU17iP1y_to_7H3_moN5ooN_7iDe}`
