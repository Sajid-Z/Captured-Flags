===============================================================================
DUCTF 2026 - Soft Collapse Writeup
Category: Cryptography
Points: 500
Challenge Author: @sif
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
Three sensors observed a hidden signing-machine state. Recover the state from
noisy telemetry and construct the binary evidence needed to decrypt the sealed
incident report. The challenge is entirely offline.

FILES PROVIDED:
--------------
- soft-collapse.zip
  - telemetry.json: calibration probes and 445 sparse state measurements
  - vault.json: AES-256-GCM encrypted flag and key-derivation parameters
  - unlock.py: verifier requiring exactly 141 evidence bytes
  - requirements.txt

SOLUTION:
---------

1. CALIBRATE THE THREE SENSORS

   Work modulo q = 257. Each calibration sample approximately satisfies:

       observed = gain * probe + bias + error  (mod 257)

   Exhaustively test gains and biases, scoring each pair with a capped squared
   residual. Capping the loss prevents a few corrupted readings from dominating
   the fit. Center field residues in [-128,128]. The recovered parameters are:

       cinnabar:    gain = -1, bias = -3  (254 mod 257)
       verdigris:   gain = +1, bias = +6
       ultramarine: gain = +1, bias = +6

2. RECOVER THE HIDDEN TERNARY STATE

   A measurement touches five positions. The small corrected readings suggest
   small state coordinates, and the cross_gain field introduces a quadratic term:

       probe_i = sum_j weights[i,j] * x[positions[i,j]]
                 + cross_gain[i] * x[positions[i,0]] * x[positions[i,1]]

       reading_i = gain[sensor_i] * probe_i + bias[sensor_i] + error_i
                   (mod 257)

   Undo each sensor's affine transformation, then fit the 132 state coordinates
   using nonlinear least squares with Cauchy loss. This robust loss limits the
   influence of random sensor faults. Round the result to {-1,0,1}, then refine
   each coordinate by testing all three values against its incident measurements.

   The recovered vector has 40 negative, 48 zero, and 44 positive coordinates.
   Eight independent fitting initializations recovered the same state. It agrees
   with 396 of 445 readings within the published error supports. The final GCM
   authentication confirms the recovered state and evidence together.

3. RECONSTRUCT THE 141-BYTE EVIDENCE

   unlock.py refers to a README encoding, but the supplied ZIP contains no README.
   Test candidate binary layouts against the encrypted vault. The successful
   layout is:

       bytes(x_i + 1 for every coordinate i)
       followed by, for each rig in telemetry["rigs"] order:
           one byte:  (gain + 1) // 2
           two bytes: bias mod 257, unsigned big-endian

   The three rig records are:

       cinnabar:    00 00 fe
       verdigris:   01 00 06
       ultramarine: 01 00 06

   Therefore the suffix is 0000fe010006010006, and the total length is
   132 + 3 * 3 = 141 bytes. The sign uses a Boolean flag, while the bias uses
   its field residue: -3 becomes 254, rather than the signed-byte value 253.

4. DERIVE THE KEY AND VERIFY

   The verifier derives:

       key = SHA256(b"BANK26/V3/SOFT/EVIDENCE/KEY" || salt || evidence)

   Decrypt ciphertext_tag with AES-GCM using the supplied nonce and AAD.
   The standalone solver below starts from the provided telemetry, constructs
   evidence.bin, and prints the authenticated flag. No encoding search is needed
   once the recovered layout is known.

COMPLETE SOLVER (solve.py):
---------------------------

```python
#!/usr/bin/env python3
"""Recover Soft Collapse's state, serialize the evidence, and authenticate the flag.

Run with ~/.venv/bin/python solve.py. Uses the supplied extracted challenge files.
"""
import hashlib
import json
from pathlib import Path

import numpy as np
from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from scipy.optimize import least_squares
from threadpoolctl import threadpool_limits

ROOT = Path(__file__).resolve().parent
DATA = ROOT / "extracted" / "soft-collapse"
DOMAIN = b"BANK26/V3/SOFT/EVIDENCE/KEY"


def calibrate(telemetry):
    """Fit each affine sensor robustly, treating large residuals as faults."""
    q = telemetry["q"]
    result = {}
    biases = np.arange(q)
    for sensor in telemetry["rigs"]:
        rows = [r for r in telemetry["calibration"] if r["sensor"] == sensor]
        probe = np.array([r["probe"] for r in rows])
        observed = np.array([r["observed"] for r in rows])
        best = None
        for gain in range(q):
            errors = (observed[:, None] - gain * probe[:, None] - biases + q // 2) % q - q // 2
            scores = np.minimum(errors * errors, 9).sum(axis=0)
            bias = int(np.argmin(scores))
            candidate = (int(scores[bias]), gain, bias)
            if best is None or candidate < best:
                best = candidate
        _, gain, bias = best
        result[sensor] = ((gain + q // 2) % q - q // 2, (bias + q // 2) % q - q // 2)
    return result


def state_candidates(telemetry, calibration):
    rows = telemetry["measurements"]
    q, width = telemetry["q"], telemetry["width"]
    positions = np.array([r["positions"] for r in rows])
    weights = np.array([r["weights"] for r in rows])
    cross = np.array([r["cross_gain"] for r in rows])
    gains = np.array([calibration[r["sensor"]][0] for r in rows])
    biases = np.array([calibration[r["sensor"]][1] for r in rows])
    assert np.all(np.abs(gains) == 1)
    target = (gains * (np.array([r["reading"] for r in rows]) - biases) + q // 2) % q - q // 2
    scales = np.array([{"cinnabar": 1.0, "verdigris": 2.0, "ultramarine": 3.0}[r["sensor"]] for r in rows])
    affected = [np.flatnonzero(np.any(positions == i, axis=1)) for i in range(width)]

    def model(state):
        return (weights * state[positions]).sum(axis=1) + cross * state[positions[:, 0]] * state[positions[:, 1]]

    def jacobian(state):
        jac = np.zeros((len(rows), width))
        indices = np.arange(len(rows))
        for j in range(positions.shape[1]):
            jac[indices, positions[:, j]] += weights[:, j]
        jac[indices, positions[:, 0]] += cross * state[positions[:, 1]]
        jac[indices, positions[:, 1]] += cross * state[positions[:, 0]]
        return jac / scales[:, None]

    def score(state, indices):
        residual = (model(state)[indices] - target[indices]) / scales[indices]
        return np.minimum(residual * residual, 12).sum()

    for seed in range(8):
        initial = np.zeros(width) if seed == 0 else np.random.default_rng(seed).uniform(-1, 1, width)
        fit = least_squares(
            lambda state: (model(state) - target) / scales,
            initial, jac=jacobian, loss="cauchy", f_scale=1,
            bounds=(-1.25, 1.25), max_nfev=250,
        )
        state = np.clip(np.rint(fit.x), -1, 1).astype(int)
        for _ in range(30):
            changed = False
            for i in range(width):
                old = state[i]
                options = []
                for value in [-1, 0, 1]:
                    state[i] = value
                    options.append((score(state, affected[i]), value))
                state[i] = min(options)[1]
                changed |= state[i] != old
            if not changed:
                break
        yield state


def evidence_bytes(state, calibration, rigs, q):
    evidence = bytes(int(value) + 1 for value in state)
    for sensor in rigs:
        gain, bias = calibration[sensor]
        assert gain in (-1, 1)
        evidence += bytes([(gain + 1) // 2]) + (bias % q).to_bytes(2, "big")
    assert len(evidence) == 141
    return evidence


def main():
    telemetry = json.loads((DATA / "telemetry.json").read_text())
    vault = json.loads((DATA / "vault.json").read_text())
    calibration = calibrate(telemetry)
    print("Calibration:", calibration)
    for state in state_candidates(telemetry, calibration):
        evidence = evidence_bytes(state, calibration, telemetry["rigs"], telemetry["q"])
        key = hashlib.sha256(DOMAIN + bytes.fromhex(vault["salt"]) + evidence).digest()
        try:
            flag = AESGCM(key).decrypt(bytes.fromhex(vault["nonce"]), bytes.fromhex(vault["ciphertext_tag"]), vault["aad"].encode())
        except InvalidTag:
            continue
        (ROOT / "evidence.bin").write_bytes(evidence)
        (ROOT / "state.json").write_text(json.dumps(state.tolist()) + "\n")
        (ROOT / "flag.txt").write_bytes(flag + b"\n")
        print(flag.decode())
        return
    raise SystemExit("No recovered state authenticated against the vault")


if __name__ == "__main__":
    with threadpool_limits(limits=1):
        main()
```

REPRODUCE:
----------
From the Soft Collapse challenge folder, with the archive extracted under
extracted/soft-collapse:

```bash
~/.venv/bin/python solve.py
~/.venv/bin/python extracted/soft-collapse/unlock.py evidence.bin
```

Both commands print:

```text
DUCTF{7ff139213ba04a6aa4bfff01e7ff3db4b000501d55ab6cba33a2}
```

The flag was accepted by the competition.

TOOLS USED:
-----------
- Python 3.13
- NumPy, SciPy least_squares, threadpoolctl
- cryptography AESGCM and Python hashlib
- OpenSSL/C for the original evidence-format search

FLAG: DUCTF{7ff139213ba04a6aa4bfff01e7ff3db4b000501d55ab6cba33a2}
