===============================================================================
DUCTF 2026 - Ghost Witness Writeup
Category: Cryptography
Points: 363
Challenge Author: @sif
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
A signing floor uses fresh Boolean masks and swaps the two share wires on every
request. Two offline oscilloscope campaigns contain 9,200 traces. Recover the
witness and unlock the encrypted vault.

FILES PROVIDED:
--------------
- ghost-witness.zip
  - aurora.npz and umbra.npz: 4,600 traces each, with tweak, monitor, and power
  - scope.json: preamble pulses, slot timing, and maximum alignment shift
  - vault.json: AES-GCM ciphertext and key-derivation parameters
  - unlock.py: verifier requiring exactly 64 evidence bytes
  - requirements.txt

SOLUTION:
---------

1. ALIGN THE TRACES

   Each power trace has a global shift between -5 and +5 samples and may have
   its polarity inverted. Correlate both published preamble pulses with each
   candidate shift and select the shift with the largest absolute score. The
   20 physical slots then have paired samples at indices 47 + 12*j and
   47 + 12*j + 6, adjusted for the recovered shift.

2. COMBINE THE MASKED SHARE LEAKS

   A single sample does not reveal the key byte. For each slot, center both
   sample columns over the campaign and multiply them:

       CP_j = (S0_j - mean(S0_j)) * (S6_j - mean(S6_j))

   The product is unchanged when the two wires swap. A polarity inversion
   changes the sign of both samples, so their product is unchanged too. This
   gives a second-order leakage signal from the two masked shares.

3. RECOVER THE AES KEYS AND CABLING

   For logical tweak byte i and each key guess k, predict
   HW(Sbox(tweak[i] XOR k)). Correlate that prediction with CP_j for every
   physical slot j. The strongest absolute correlation identifies both the
   key byte and its slot. All 16 winning slots are distinct in each campaign;
   their correlations range from about 0.13 to 0.19 in magnitude.

       aurora key:   6dc9a812066329df1fd37c6827cff18b
       umbra key:    622e6cbf5a8d1de590ae386c8fe2980f
       aurora route: 13060e030b090a07110c120d01080204
       umbra route:  0d0e07060411000110090c0a0b0f1308

   Each route byte is a zero-based physical slot, listed in logical tweak-byte
   order. The four unused slots in each campaign are decoys.

4. ASSEMBLE THE EVIDENCE AND DECRYPT

   The 64-byte evidence is the two keys followed by the two routing maps:

       aurora_key || umbra_key || aurora_route || umbra_route

   unlock.py derives SHA256(DOMAIN || salt || evidence), then decrypts the
   ciphertext with AES-GCM using the supplied nonce and AAD. Authentication
   succeeds for this layout, and the supplied unlock.py independently prints
   the same flag. The earlier keys-only guesses lacked the 32 routing bytes.

COMPLETE SOLVER (solve.py):
---------------------------

Run from the challenge directory after extracting the ZIP with
`unzip -oq files/ghost-witness.zip -d .`:

```python
#!/usr/bin/env python3
"""Recover the masked AES witness lanes and test their 64-byte attestations."""
import hashlib
import json
from pathlib import Path

import numpy as np
from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers.aead import AESGCM


ROOT = Path(__file__).resolve().parent
DATA = ROOT / "ghost-witness"
DOMAIN = b"BANK26/V3/GHOST/EVIDENCE/KEY"


def gf_mul(a, b):
    out = 0
    for _ in range(8):
        if b & 1:
            out ^= a
        a = (a << 1) ^ (0x11B if a & 0x80 else 0)
        b >>= 1
    return out


def sbox(x):
    inv = 0 if x == 0 else next(y for y in range(1, 256) if gf_mul(x, y) == 1)
    return (inv ^ ((inv << 1) | (inv >> 7)) ^ ((inv << 2) | (inv >> 6))
            ^ ((inv << 3) | (inv >> 5)) ^ ((inv << 4) | (inv >> 4)) ^ 0x63) & 0xFF


SBOX = np.array([sbox(i) for i in range(256)], dtype=np.uint8)
HW = np.array([i.bit_count() for i in range(256)], dtype=np.float32)


def recover(name):
    capture = np.load(DATA / f"{name}.npz")
    power, tweak = capture["power"], capture["tweak"]
    scope = json.loads((DATA / "scope.json").read_text())
    shifts = np.arange(-scope["max_global_shift"], scope["max_global_shift"] + 1)
    scores = np.zeros((len(power), len(shifts)), dtype=np.float32)
    for pre in scope["preamble"]:
        pulse = np.array(pre["pulse"], dtype=np.float32)
        for j, shift in enumerate(shifts):
            scores[:, j] += power[:, pre["start"] + shift + np.arange(len(pulse))] @ pulse
    shift = shifts[np.abs(scores).argmax(axis=1)]
    sample = scope["data_start"] + np.arange(scope["physical_slots"]) * scope["slot_stride"]
    rows = np.arange(len(power))[:, None]
    a = power[rows, sample[None, :] + shift[:, None]].astype(np.float64)
    b = power[rows, sample[None, :] + scope["paired_sample_offset"] + shift[:, None]].astype(np.float64)
    cp = (a - a.mean(axis=0)) * (b - b.mean(axis=0))
    cp -= cp.mean(axis=0)
    cp /= np.linalg.norm(cp, axis=0)
    keys, routes = [], []
    guesses = np.arange(256, dtype=np.uint8)
    for i in range(tweak.shape[1]):
        h = HW[SBOX[tweak[:, i, None] ^ guesses[None, :]]].T.astype(np.float64)
        h -= h.mean(axis=1, keepdims=True)
        h /= np.linalg.norm(h, axis=1, keepdims=True)
        corrs = h @ cp
        key_byte, slot = np.unravel_index(np.abs(corrs).argmax(), corrs.shape)
        keys.append(int(key_byte))
        routes.append(int(slot))
        print(f"{name} byte {i:2}: key {key_byte:02x}, slot {slot:2}, corr {corrs[key_byte, slot]:+.4f}")
    assert len(set(routes)) == 16, routes
    return bytes(keys), bytes(routes)


def main():
    results = {name: recover(name) for name in ("aurora", "umbra")}
    for name, (key, route) in results.items():
        print(name, "key", key.hex(), "route", route.hex())
    vault = json.loads((DATA / "vault.json").read_text())
    prefix = DOMAIN + bytes.fromhex(vault["salt"])
    nonce = bytes.fromhex(vault["nonce"])
    ct = bytes.fromhex(vault["ciphertext_tag"])
    aad = vault["aad"].encode()
    raw = (results["aurora"][0] + results["umbra"][0]
           + results["aurora"][1] + results["umbra"][1])
    assert len(raw) == 64
    key = hashlib.sha256(prefix + raw).digest()
    try:
        flag = AESGCM(key).decrypt(nonce, ct, aad)
    except InvalidTag:
        raise SystemExit("Recovered evidence did not authenticate")
    (ROOT / "evidence.bin").write_bytes(raw)
    (ROOT / "flag.txt").write_bytes(flag + b"\n")
    print("Flag:", flag.decode())


if __name__ == "__main__":
    main()
```

Verification command:

```bash
OPENBLAS_NUM_THREADS=1 ~/.venv/bin/python solve.py
~/.venv/bin/python ghost-witness/unlock.py evidence.bin
```

TOOLS USED:
-----------
- Python 3, NumPy, cryptography
- unzip

FLAG: DUCTF{a71ac9b46c6d0db331b6a1dd6e959a180260688584eb71f78856}
