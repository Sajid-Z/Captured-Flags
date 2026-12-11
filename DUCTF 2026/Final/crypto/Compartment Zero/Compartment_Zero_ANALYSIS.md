# Compartment Zero - Analysis

## Overview
- **Category:** Crypto
- **Author:** @sif
- **Files:** `unlock.py`, `vault.json`, `ledger.json`, `requirements.txt`

## Initial Findings
1. `unlock.py` expects an `evidence_file` of `EXPECTED_SIZE = 164` bytes, hashes `DOMAIN + bytes.fromhex(vault['salt']) + raw` with SHA-256 (where `DOMAIN = b'BANK26/V3/COMPARTMENT/EVIDENCE/KEY'`), and decrypts `vault.json` using AES-GCM.
2. `ledger.json` specifies:
   - `"field": 257`
   - `"secret_degree_less_than": 64`
   - `"max_forged_helper_records": 18`
   - `"policy": "Two officials per compartment, at least 8 officials total; only 3 bona-fide shares leaked."`
   - `"trusted_shares"`: 3 records with `ticket`, `vault_group` (`ANODE`, `DIODE`, `CATHODE`), `m` (monic irreducible degree-3 polynomial over $\mathbb{F}_{257}$), `r` (polynomial of degree $< 3$).
   - `"public_helpers"`: 67 records with `ticket`, `vault_group` (`ANODE`, `DIODE`, `CATHODE`, `GATE`), `m` (monic irreducible degree-3 polynomial), `u`, `v`, `omega` (polynomials of degree $< 3$).

## Key Finding 1: Share Recovery & Welch-Berlekamp Decoding over $\mathbb{F}_{257}[x]$
- All 70 polynomials $m_i(x)$ (3 trusted + 67 public helpers) are distinct irreducible cubic polynomials over $\mathbb{F}_{257}$.
- In the public helper records, the share $r_i(x) \equiv S(x) \pmod{m_i(x)}$ satisfies the affine masking relation:
  $$\omega_i(x) \equiv u_i(x) r_i(x) + v_i(x) \pmod{m_i(x)} \implies r_i(x) \equiv (\omega_i(x) - v_i(x)) u_i(x)^{-1} \pmod{m_i(x)}$$
- Formulating the Chinese Remainder Code Welch-Berlekamp linear system:
  $$N(x) - r_i(x) E(x) \equiv 0 \pmod{m_i(x)}$$
  with $\deg(E) \le 18 \times 3 = 54$ and $\deg(N) < 64 + 54 = 118$ yields a $210 \times 173$ matrix over $\mathbb{F}_{257}$ with rank $172$ (unique 1D kernel!).
- Dividing $S(x) = N(x) / E(x)$ exactly (`rem == 0`) recovers the degree-63 secret polynomial $S(x)$ (64 coefficients):
  `[40, 175, 125, 187, 179, 93, 189, 163, 16, 97, 112, 248, 177, 135, 191, 243, 143, 84, 133, 41, 0, 148, 6, 116, 211, 218, 93, 117, 45, 192, 200, 227, 239, 214, 117, 170, 219, 211, 85, 202, 179, 73, 170, 255, 86, 232, 248, 133, 7, 97, 149, 117, 84, 76, 202, 183, 23, 207, 240, 117, 2, 246, 53, 240]`
- Exactly 52 records (3 trusted + 49 helpers) match $S(x) \bmod m_i(x)$, and **18 helper records are forged**:
  Sorted ascending by ticket: `['0647', '0EFC', '14CA', '2C02', '3A85', '5D59', '68F5', '71AA', '7D46', '85FB', '88E2', '8BC9', '947E', 'A301', 'A8CF', 'AE9D', 'B184', 'B752']`

## Key Finding 2: 164-Byte Binary Attestation Format & Vault Decryption
- The 164-byte `evidence.bin` consists of:
  1. 128 bytes: The 64 coefficients of $S(x)$ in ascending degree order (`s_0, ..., s_63`), packed as big-endian unsigned 16-bit integers (`>64H`).
  2. 36 bytes: The 18 forged helper `ticket` IDs sorted in ascending numerical order, packed as big-endian unsigned 16-bit integers (`>18H`).
- Passing `evidence.bin` to `unlock.py` successfully authenticates and decrypts `vault.json`:
  - **Flag:** `DUCTF{b749e2f3369df26f02303c208f4063746e7a3924adc13e1edfb5}`
