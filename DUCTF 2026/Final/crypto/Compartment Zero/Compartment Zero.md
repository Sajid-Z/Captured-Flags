===============================================================================
DUCTF 2026 - Compartment Zero Writeup
Category: Crypto
Points: 428
Author: @sif
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
The escrow was built so that no one could open it alone: two officials to a
compartment, eight to turn the master key. The architects were proud of the
arithmetic. They were less careful about the ledger they published to help
everyone recover their share — and about the clerk who quietly salted it with
entries that were never true.

Three honest voices remain. The rest of the record argues with itself.

The ledger is attached. There is no server. Decide what to believe, and the
vault will tell you whether you were right.

Flag format: `DUCTF{...}`

FILES PROVIDED:
--------------
- compartment-zero.zip
  - `ledger.json`: Field parameters, 3 `trusted_shares`, and 67 `public_helpers`
  - `vault.json`: AES-GCM encrypted flag (`salt`, `nonce`, `aad`, `ciphertext_tag`)
  - `unlock.py`: Verifier expecting a 164-byte binary attestation (`evidence_file`)
  - `requirements.txt`: Python dependencies (`cryptography`)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE
   
   Inspecting `ledger.json` and `unlock.py` reveals a polynomial Chinese
   Remainder Theorem (CRT) secret-sharing scheme over `GF(257)[x]`:
   - `field`: `257`
   - `secret_degree_less_than`: `64` (so the secret polynomial `S(x)` has at
     most 64 coefficients in `GF(257)`)
   - `max_forged_helper_records`: `18`
   - `trusted_shares`: 3 honest share records `(ticket, vault_group, m, r)`,
     where each `m(x)` is a monic degree-3 irreducible polynomial over `GF(257)`
     and `r(x) = S(x) mod m(x)`.
   - `public_helpers`: 67 helper records `(ticket, vault_group, m, u, v, omega)`,
     where each `m(x)` is also a distinct monic degree-3 irreducible polynomial
     over `GF(257)`, and `u, v, omega` are polynomials of degree `< 3`.

2. UNMASKING THE PUBLIC HELPER SHARES
   
   Since every modulus `m_i(x)` is irreducible of degree 3 over `GF(257)`, each
   quotient ring `GF(257)[x] / (m_i(x))` is a finite field `GF(257^3)`.
   The helper ledger leaks all components of an affine masking relation over
   `GF(257)[x] / (m_i(x))`:
   - `omega_i(x) ≡ u_i(x) * r_i(x) + v_i(x) (mod m_i(x))`
   
   Inverting `u_i(x)` modulo `m_i(x)` immediately recovers the candidate share
   for each of the 67 public helper records:
   - `r_i(x) ≡ (omega_i(x) - v_i(x)) * u_i(x)^(-1) (mod m_i(x))`

3. POLYNOMIAL CRT ERROR CORRECTION (WELCH-BERLEKAMP)
   
   Combining the 3 trusted shares and 67 unmasked helper shares yields 70
   congruences `r_i(x) ≡ S(x) (mod m_i(x))`, of which at most `e = 18` helper
   records are forged.
   
   Let `E(x)` be the product of `m_i(x)` over the forged records, so
   `deg(E) <= 18 * 3 = 54`. Defining `N(x) = S(x) * E(x)` gives `deg(N) < 64 + 54 = 118`
   and satisfies the linearized Welch-Berlekamp congruence for all 70 records:
   - `N(x) - r_i(x) * E(x) ≡ 0 (mod m_i(x))`
   
   Each degree-3 modulus contributes 3 linear equations over `GF(257)`, giving
   `70 * 3 = 210` homogeneous linear equations in `118 + 55 = 173` unknown
   coefficients of `(N(x), E(x))`. Row reduction over `GF(257)` yields a matrix
   of rank `172` (nullity `1`).

4. RECOVERING S(x) AND IDENTIFYING FORGED TICKETS
   
   Extracting the unique basis vector `(N(x), E(x))` from the right kernel and
   computing the polynomial quotient `S(x) = N(x) / E(x)` leaves zero remainder
   and recovers the exact degree-63 secret polynomial `S(x)` (64 coefficients).
   
   Testing `S(x) mod m_i(x) == r_i(x)` across all 70 records confirms that all
   3 trusted shares and 49 helper shares are honest, and identifies the exact
   18 forged helper tickets (sorted ascending):
   - `['0647', '0EFC', '14CA', '2C02', '3A85', '5D59', '68F5', '71AA', '7D46', '85FB', '88E2', '8BC9', '947E', 'A301', 'A8CF', 'AE9D', 'B184', 'B752']`

5. CONSTRUCTING THE 164-BYTE EVIDENCE AND UNLOCKING THE VAULT
   
   `unlock.py` requires `EXPECTED_SIZE = 164` bytes:
   - `64 * 2 = 128` bytes: the 64 coefficients of `S(x)` in ascending degree
     order (`s_0, ..., s_63`), packed as big-endian `uint16` (`>64H`).
   - `18 * 2 = 36` bytes: the 18 forged `ticket` IDs sorted in ascending order,
     packed as big-endian `uint16` (`>18H`).
   
   Passing the resulting 164-byte `evidence.bin` to `unlock.py` derives the
   AES-256-GCM key `SHA256(DOMAIN || salt || evidence)` and decrypts `vault.json`
   to reveal the flag.

TOOLS USED:
-----------
- Python 3 (`solve.py` — polynomial arithmetic over `GF(257)`, Welch-Berlekamp
  linear solver, and `AESGCM` decryption via `unlock.py`)
- SageMath (initial algebraic verification)

FLAG: DUCTF{b749e2f3369df26f02303c208f4063746e7a3924adc13e1edfb5}

