# Soft Collapse — Challenge Analysis

## 1. Overview & Files
- **Challenge:** Soft Collapse (`crypto`, 500 pts, author: `@sif`)
- **Archive (`soft-collapse.zip`):**
  - `unlock.py`: Verifier expecting an `evidence_file` of `EXPECTED_SIZE = 141` bytes. Computes `k = SHA256(b"BANK26/V3/SOFT/EVIDENCE/KEY" + bytes.fromhex(vault["salt"]) + raw)` and decrypts `vault.json` via AES-256-GCM (`aad = "VESPER-BANK/V3/01_SOFT_COLLAPSE"`).
  - `vault.json`: AES-GCM encrypted flag (`ciphertext_tag` = 75 bytes -> 59-byte plaintext flag).
  - `telemetry.json`: Sensor calibration and measurement logs over $\mathbb{F}_{257}$:
    - `"q": 257`
    - `"width": 132` (dimension of the hidden state vector $x$)
    - `"support_size": 5` (number of positions tapped per measurement)
    - `"rigs": ["cinnabar", "verdigris", "ultramarine"]`
    - `"error_supports"`:
      - `"cinnabar": [-2, -1, 0, 1, 2]`
      - `"verdigris": [-3, -2, -1, 0, 1, 2, 3]`
      - `"ultramarine": [-3, -2, -1, 0, 1, 2, 3]`
    - `"calibration"`: 60 entries (20 per rig) of `{"sensor", "probe", "observed"}`.
    - `"measurements"`: 445 entries (`194` cinnabar, `154` verdigris, `97` ultramarine) of `{"sensor", "positions", "weights", "cross_gain", "reading"}`.

---

## 2. Key Finding 1: Affine Sensor Calibration & Fault Outliers
Inspecting the 60 `"calibration"` entries (`probe` $\in [-76, 80]$, `observed` $\in [0, 256]$) reveals that each sensor rig applies a signed affine transformation modulo $q = 257$ with small additive noise $e \in \text{error\_supports}[\text{sensor}]$, plus occasional random fault/corruption outliers:

| Sensor Rig | Gain $a_s$ | Bias $b_s$ | Calibration Formula ($\bmod\,257$) | Inliers (out of 20) | Calibration Outliers |
|---|---|---|---|---|---|
| `cinnabar` | $-1$ (`256`) | $-3$ (`254`) | $\text{observed} \equiv -\text{probe} - 3 + e$ | 17 / 20 ($e \in \{-1,0,1\}$) | 3 (`cal[24], cal[28], cal[42]`) |
| `verdigris` | $+1$ | $+6$ | $\text{observed} \equiv +\text{probe} + 6 + e$ | 19 / 20 ($e \in \{-1,0,1\}$) | 1 (`cal[58]`) |
| `ultramarine` | $+1$ | $+6$ | $\text{observed} \equiv +\text{probe} + 6 + e$ | 20 / 20 ($e \in \{-1,0,1\}$) | 0 |

---

## 3. Key Finding 2: Quadratic Measurement Model (`cross_gain`)
In `"measurements"`, each record $i \in \{0, \dots, 444\}$ specifies:
- 5 distinct indices $p_i = [p_{i,0}, p_{i,1}, p_{i,2}, p_{i,3}, p_{i,4}] \in \{0, \dots, 131\}^5$
- 5 integer weights $w_i = [w_{i,0}, w_{i,1}, w_{i,2}, w_{i,3}, w_{i,4}] \in \{\pm 1, \pm 2, \pm 3, \pm 4\}^5$
- A coupling coefficient $\text{cross\_gain}_i \in \{\pm 2, \pm 3, \pm 4\}$
- A sensor reading $\text{reading}_i \in \mathbb{Z}_{257}$

De-calibrating the readings via $\hat{y}_i \equiv a_s^{-1}(\text{reading}_i - b_s) \pmod{257}$ (centered in $[-128, 128]$) shows that $>88\%$ of all de-calibrated readings lie in $[-20, 20]$, suggesting that the hidden state $x$ is a **ternary vector** (subsequently confirmed by authenticated decryption) $x \in \{-1, 0, 1\}^{132}$.

Crucially, regressing the linear residual $\hat{y}_i - \sum_{j=0}^4 w_{i,j} x_{p_{i,j}}$ against all candidate cross-terms reveals a massive correlation ($r = +0.955$ on `cinnabar`, $r = +0.792$ on `verdigris`) with $\text{cross\_gain}_i \cdot x_{p_{i,0}} x_{p_{i,1}}$. Thus the exact probe equation is:
$$\text{probe}_i = \sum_{j=0}^{4} w_{i,j}\, x_{p_{i,j}} + \text{cross\_gain}_i \cdot x_{p_{i,0}}\, x_{p_{i,1}}$$
$$\text{reading}_i \equiv a_s \cdot \text{probe}_i + b_s + e_i \pmod{257}$$

---

## 4. Key Finding 3: Recovery of the 132-Coordinate Secret State $x \in \{-1, 0, 1\}^{132}$
Using robust Cauchy least-squares followed by discrete coordinate descent over $\{-1, 0, 1\}^{132}$ recovers a unique ternary vector $x \in \{-1, 0, 1\}^{132}$ (with `40` entries equal to `-1`, `48` entries equal to `0`, and `44` entries equal to `+1`):
```python
x = [
  -1,  1,  1,  0, -1,  1, -1, -1,  1,  0, -1, -1,  0,  0,  1,  1,  0,  1,  0,  1,  1,  1,
   1, -1,  1,  1,  0,  1,  1,  0,  0, -1,  1, -1,  1, -1, -1, -1,  1, -1, -1,  0,  0,  0,
   1,  1, -1, -1,  0,  0,  0,  0,  1,  1,  1, -1, -1, -1,  1, -1,  0,  0,  0,  1, -1,  1,
   0,  0,  0,  0,  0, -1, -1,  1, -1,  0,  1,  0, -1,  0,  1,  1,  0,  1, -1,  0,  1,  0,
   1,  1,  0,  0, -1,  1,  1, -1,  0, -1,  0,  0,  1,  0,  0,  0, -1,  0, -1,  1,  0,  1,
  -1,  0,  0,  1,  1, -1,  1, -1,  0, -1, -1,  0, -1, -1,  0,  0,  1, -1,  0,  0, -1,  1
]
```
Verification of $x$:
- Every single coordinate $x_k$ ($k \in \{0, \dots, 131\}$) participates in between **8 and 28** satisfied inlier equations and has a strict margin of at least $\ge 2$ inliers over any alternative value in $\{-1, 0, 1\}$.
- Even if $x$ is fitted using **only** `cinnabar` and `verdigris` measurements, it recovers the exact same vector $x$ and satisfies 75/97 of `ultramarine` measurements.
- Across all 445 measurements, **396 / 445** satisfy $|e_i| \le \max(\text{error\_supports}[s])$:
  - `cinnabar`: 184 / 194 inliers (`140` with $e = 0$, `40` with $e = \pm 1$, `4` with $e = \pm 2$), 10 fault outliers ($|e| \ge 21$).
  - `verdigris`: 137 / 154 inliers ($e \in [-3, 3]$ centered at $0$), 17 fault outliers ($|e| \ge 22$).
  - `ultramarine`: 75 / 97 inliers ($e \in [-3, 3]$ centered at $0$), 22 outliers.

---

## 5. Next Step: Understanding "Soft Collapse" & the 141-Byte Evidence Encoding
- `unlock.py` requires `EXPECTED_SIZE = 141` bytes, which is `132 + 9` bytes (`width = 132` plus `9` bytes).
- We need to determine:
  1. Whether the apparent "outliers" in `calibration` and `measurements` (and the wider error spread in `verdigris` / `ultramarine`) come from a deeper sensor phenomenon ("soft collapse" — e.g., non-unit sensor gain $g_s \in \mathbb{F}_{257}^\times$ where $g_s \cdot \text{probe} \bmod 257$ or a piecewise/collapsed transfer function is involved, or whether each of the 3 rigs has 3 parameters totaling 9 bytes).
  2. The exact 141-byte binary serialization format (`132` state bytes + `9` rig/metadata bytes) expected by `unlock.py`.

### Encoding search progress
- The user confirmed there are no additional supplied files or organizer hints: only the ZIP.
- `try_encoding.py` tested 14,160,960 concrete candidates: 24 ternary byte maps, both metadata placements, and 295,020 distinct metadata values/layouts. None authenticated.
- `try_packing.py` tested another 312,624 candidates using independently signed/mod-257 gain and bias encodings, one-/two-byte field sizes, byte order changes, and transposed layouts. None authenticated.
- `try_compact.py` tested 33,552 candidates packing each affine parameter pair into a three-byte integer with radix 256, 257, 512, or 65536. None authenticated.
- A compiled OpenSSL search (`search_metadata.c`, templates generated by `build_search.py`) is exhaustively testing three unrestricted unknown metadata bytes per layout. It checks the known `DUCTF{` prefix via the first AES-GCM counter block; any match must subsequently pass the original GCM verifier. This search assumes the recovered state and six known gain/bias bytes are encoded directly.

### Independent recovery check
- Implemented `recover_state.py`: independently estimated the affine calibration by exhaustive robust regression, then used eight nonlinear Cauchy-loss fits from different initializations plus discrete coordinate refinement.
- Every restart recovered exactly the prior 132-coordinate state. Calibration independently matched `cinnabar=(-1,-3)`, `verdigris=(1,6)`, `ultramarine=(1,6)`.
- Corrected a numerical error in the original notes: the displayed vector has **40 negative, 48 zero, 44 positive** coordinates, not 35/58/39. The vector itself is reproduced consistently.
- Verified the compiled prefix-checking search on a synthetic known-key fixture; it recovered the exact expected 141-byte evidence.

### Exhaustive metadata search, pass 1
- Completed all 288 `search_templates.bin` layouts: **4,831,838,208** candidates, in about 194 seconds. No candidate matched the six-byte known plaintext prefix.
- These tests cover both canonical shifted and signed ternary state bytes, four sign/gain byte maps, grouped/interleaved three-byte rig records, rig permutations, and every possible value of three appended unknown bytes. This rules out this family of direct encodings for the recovered affine parameters.
- A second pass adds prepended metadata and six affine parameter bytes followed/preceded by a separate three-byte field.
- Another 7,256,520 candidates tested gain/bias sign changes, common value offsets, and plausible numerical third-parameter values, including unsigned/signed/ASCII state mappings. None authenticated.

### Further format checks
- Tested typed parameter arrays (three 8-bit gains plus three 16-bit biases, and vice versa), including split placement around the state: 443,520 candidates in each pass; none authenticated.
- Swept all 256 common additive byte offsets for the state with the typed-array metadata variants: 3,784,704 candidates; no match.
- Tested nonzero-field encodings of gains (`a-1` over F257*), float16/integer mixtures, and short decimal representations of sensor parameters. No match.
- The absence of a match remains a serialization/model uncertainty, not a proof that the provided vault cannot be decrypted.


## 7. SOLVED — authenticated vault decryption and user acceptance

### Exact evidence encoding
The successful 141-byte encoding is:
1. **132 bytes:** each state coordinate encoded as `x_i + 1`, in coordinate order.
2. **9 bytes:** one three-byte record for each rig in `telemetry["rigs"]` order. Each record is `struct.pack(">BH", (gain + 1) // 2, bias % 257)`.

| Rig | Gain | Bias in F257 | Sign byte | Full three-byte record |
|---|---:|---:|---:|---|
| cinnabar | -1 | 254 | 0 | `00 00 fe` |
| verdigris | +1 | 6 | 1 | `01 00 06` |
| ultramarine | +1 | 6 | 1 | `01 00 06` |

Thus the metadata suffix is `0000fe010006010006`. The previously unknown bytes in the successful search template were simply the zero high bytes of the three 16-bit biases. The essential combination was **a Boolean sign flag** and **a field residue stored as a two-byte integer**, rather than a signed one-byte bias.

The second exhaustive pass completed 480 layouts without a match. The broader third pass found its match at template 1662, with unknown bytes `(0,0,0)`.

### Reproducible solver and validation
- `solve.py` reads the supplied telemetry and vault, independently calibrates the sensors, recovers the ternary state, constructs the evidence, and authenticates/decrypts the flag. It does not depend on a state copied from this analysis or on the brute-force search artifacts.
- Command: `~/.venv/bin/python solve.py` from this challenge folder.
- Independently verified its 141-byte `evidence.bin` with the original `extracted/soft-collapse/unlock.py`; both print the same flag.
- User confirmed acceptance (`ac`) and requested the writeup, saved as `Soft_Collapse.md`.
- No flag was submitted using credentials.

**Flag:** `DUCTF{7ff139213ba04a6aa4bfff01e7ff3db4b000501d55ab6cba33a2}`
