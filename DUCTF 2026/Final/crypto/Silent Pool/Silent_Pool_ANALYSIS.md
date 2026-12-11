# Silent Pool analysis

## Challenge and artifacts

- `desc.txt` says to recover the payout key and open the sealed message offline.
- The ZIP contains `instance.json`, `challenge.py`, and `protocol.py`.
- The capture has 40 secp256k1 ECDSA signatures and an AES-GCM vault.

## Key finding: structured nonces

For share `i`, `challenge.py` forms `k_i = sum_j(c_j*t_ij) + u_i + m_i*v_i (mod N)`, where there are nine shared coefficients `c_j`. The values `u_i` and `v_i` are signed and bounded by 48, 56, 64, or 72 bits depending on the public job ID. ECDSA gives `s_i*k_i = z_i + r_i*d (mod N)` for the shared private key `d`.

Thus each signature supplies a modular linear equation in ten global unknowns (`d` and nine `c_j`) and two small per-signature unknowns. Forty shares provide enough constraints for a lattice recovery. The vault key uses *both* `d` and all nine coefficients, so recovery must include the full vector.

## Recovery method

Normalize by `s_i`, eliminate the ten global unknowns over `Z/NZ`, and build an 80-dimensional affine lattice for the 40 pairs `(u_i,v_i)`. Scale each coordinate by its public bound, then add a Kannan embedding row and run LLL. The resulting short vector gives every `u_i,v_i`. Back-substitution recovers `d` and all nine coefficients.

The implementation is in `solve.py`. Running it against the extracted capture recovers private key `a4a99a0ec9d1dfca33850d36b66be6cf1b7d2eb4cefebbeac9756f1371de5e98`. The key matches the supplied public key. All 40 recovered nonce equations satisfy ECDSA, and AES-GCM authentication succeeds with the recovered vault key.

**Recovered flag:** `DUCTF{silent_pool_b62aafb4c54c20a6ccb84fbd804594b93160fc02}`
