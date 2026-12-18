---
title: "Rookfall: Before the End"
ctf: "RUET CTF (CSE Fest 2k27)"
date: 2026-12-08
category: crypto
difficulty: medium
points: 406
flag_format: "RUETCTF{...}"
author: "<your team>"
---

# Rookfall: Before the End

## Summary

The dispatch is wrapped in four cipher layers that are unlocked one at a time: a mod-36 Vigenère plus a keyed columnar transposition, then Bifid, then Nihilist, then XTEA-CTR whose key is sealed with HKDF and AES-GCM. The layer-4 output still ends in a masked tail. The key to unmask it is hidden in the tower JPEG: steghide (password `rookfall`), then an encrypted ZIP (password `mormoria`), then a gzipped `seal.txt`.

## Solution

### Step 1: Peel the four layers with the checkpoint API

`GET /rook` lists one file and one checkpoint at a time. Each correct `POST /rook/checkpoint/N {"value": ...}` unlocks the next stage's files. Every stage includes a small worked example ("drill"), which pins down the exact convention:

| Layer | File | Cipher | Notes |
|---|---|---|---|
| 1 | `lookout.json` | Vigenère over `A-Z0-9` (mod 36), key `dial_phrase`, then columnar transposition with key `shelf_header` | Columns are read digits-first, then letters, with ties left to right. Drill `B1A / ABCDEFGH / BEHCFADG` confirms it. Undo the transposition first, then the Vigenère. |
| 2 | `station-index.json` | Bifid, 6×6 square, period 7 | Drill `12 24 35 → 123245 → 12 32 45` is standard Bifid. |
| 3 | `meter-entries.json` | Nihilist: plaintext cell + key cell, written as 3 digits | Cell number = 10·row + col (1-based). 294 digits → 98 hex characters. |
| 4 | `final-index.json`, `sealed-key.bin` | HKDF-SHA256 → AES-GCM opens a 16-byte XTEA key and an 8-byte counter; then XTEA-CTR | IKM = `frame(UPPER(hex)) ‖ frame(ctx)`, where `ctx = frame(ver) ‖ frame(team u64) ‖ frame(instance) ‖ frame(salt)` and frame = 4-byte big-endian length. `ctx` is also the GCM associated data. The block-mixer drill is the standard XTEA test vector. |

Layer 4 gives `r0Ok_5t4NDs_831OrE_7HE_end_JjqygMh0bfOR7hlx-nL9gG`. Wrapping that in `RUETCTF{}` makes `/rook/submit` return **422**, while a junk flag returns 400. So the shape is right but the content isn't.

### Step 2: Recover the unmasking seal from the tower image

- The `last_tower.jpg` comment says the data comes out only "by pressing the right word into its grain" and that the word is "the name of this fallen place". That means steghide with the password `rookfall`. It extracts a ZipCrypto ZIP.
- The ZIP comment says the password is the riverside bazaar in "the cleanest city in the land" (Rajshahi) known for its roast duck: **`mormoria`** (Mormoria, on the Padma, known for *hasher mangsho*).
- `congrats.txt` holds a decoy line followed by a gzip stream containing `seal.txt`. It gives the seal `Tru5tN0b0dy-…` and the rule: for the j-th character after the 27-character prefix, subtract `sha256(seal + ":" + j)[0] % 64` in the alphabet `A-Za-z0-9-_`.

Apply that rule to the layer-4 tail, keeping the instance's own prefix spelling (`r0Ok_5t4NDs_…`; the canonical `R00k_…` spelling is rejected with 422).

`solve.py` (in this folder) does the whole chain against a live instance:

```bash
python3 solve.py http://chal.ctfruetcsefest2k27.site:31085
```

```python
#!/usr/bin/env python3
# usage: python3 solve.py http://HOST:PORT   (needs requests, cryptography, steghide)
import sys, struct, hashlib, gzip, zipfile, subprocess, tempfile, os, requests
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

U = sys.argv[1].rstrip('/')
get = lambda p: requests.get(U + p, timeout=20)
def checkpoint(n, v):
    r = requests.post(f"{U}/rook/checkpoint/{n}", json={"value": v}, timeout=20)
    print(f"[cp{n}]", r.text.strip()); assert r.json().get("verified")

# Layer 1: undo columnar transposition, then mod-36 Vigenere
ct = get("/gambit-downloads/episode-i/dispatch.txt").text.strip(); get("/rook")
L = get("/rook/files/lookout.json").json(); cab = L["cabinet"]
def col_order(h): return sorted(range(len(h)), key=lambda i: (not h[i].isdigit(), h[i], i))
def untranspose(c, h):
    w = len(h); full, rem = divmod(len(c), w); lens = [full + (i < rem) for i in range(w)]
    cols, k = {}, 0
    for i in col_order(h): cols[i] = c[k:k + lens[i]]; k += lens[i]
    return ''.join(cols[i][r] for r in range(full + 1) for i in range(w) if r < lens[i])
key = L["dial_phrase"]; s1 = untranspose(ct, L["shelf_header"])
p1 = ''.join(cab[(cab.index(x) - cab.index(key[i % len(key)])) % 36] for i, x in enumerate(s1))
checkpoint(1, p1)

# Layer 2: Bifid 6x6, period 7
S = get("/rook/files/station-index.json").json(); D, g = S["drawers"], S["group_size"]
pos = {ch: (r, c) for r, row in enumerate(D) for c, ch in enumerate(row)}
p2 = ''
for i in range(0, len(p1), g):
    blk = p1[i:i + g]; n = len(blk); seq = [v for x in blk for v in pos[x]]
    p2 += ''.join(D[seq[k]][seq[n + k]] for k in range(n))
checkpoint(2, p2)

# Layer 3: Nihilist
M = get("/rook/files/meter-entries.json").json()
num = {ch: 10 * (r + 1) + c + 1 for r, row in enumerate(M["drawers"]) for c, ch in enumerate(row)}
inv = {v: k for k, v in num.items()}; strip = M["meter_strip"]
nums = [int(p2[i:i + 3]) for i in range(0, len(p2), 3)]
p3 = ''.join(inv[x - num[strip[i % len(strip)]]] for i, x in enumerate(nums))
checkpoint(3, p3)

# Layer 4: HKDF -> AES-GCM(sealed XTEA key+ctr) -> XTEA-CTR
F = get("/rook/files/final-index.json").json(); blob = get("/rook/files/sealed-key.bin").content
fr = lambda b: struct.pack(">I", len(b)) + b; salt = bytes.fromhex(F["salt"])
ctx = b''.join(fr(x) for x in (F["version"].encode(), struct.pack(">Q", F["team"]),
                               bytes.fromhex(F["instance"]), salt))
k = HKDF(hashes.SHA256(), 32, salt, b"ROOK:v1:archive").derive(fr(p3.upper().encode()) + fr(ctx))
opened = AESGCM(k).decrypt(blob[:12], blob[12:], ctx)
xk, ctr = opened[:16], int.from_bytes(opened[16:24], "big")
def xtea(k, b):
    K = struct.unpack(">4I", k); v0, v1 = struct.unpack(">2I", b); s, m = 0, 0xFFFFFFFF
    for _ in range(32):
        v0 = (v0 + ((((v1 << 4) ^ (v1 >> 5)) + v1) ^ (s + K[s & 3]))) & m
        s = (s + 0x9E3779B9) & m
        v1 = (v1 + ((((v0 << 4) ^ (v0 >> 5)) + v0) ^ (s + K[(s >> 11) & 3]))) & m
    return struct.pack(">2I", v0, v1)
assert xtea(bytes(range(16)), bytes.fromhex("4142434445464748")).hex() == "497df3d072612cb5"
p4 = bytes(c ^ xtea(xk, ((ctr + i // 8) % 2**64).to_bytes(8, "big"))[i % 8]
           for i, c in enumerate(bytes.fromhex(p3))).decode()
checkpoint(4, p4)

# Tower image: steghide(rookfall) -> zip(mormoria) -> gzip seal.txt
with tempfile.TemporaryDirectory() as td:
    jpg, out = os.path.join(td, "t.jpg"), os.path.join(td, "x.zip")
    open(jpg, "wb").write(get("/gambit-downloads/episode-i/last_tower.jpg").content)
    subprocess.run(["steghide", "extract", "-sf", jpg, "-p", "rookfall", "-xf", out, "-f"],
                   check=True, capture_output=True)
    congrats = zipfile.ZipFile(out).read("congrats.txt", pwd=b"mormoria")
seal_txt = gzip.decompress(congrats[congrats.index(b"\x1f\x8b"):]).decode()
seal = seal_txt.split("SEAL: ")[1].split()[0]

# Unmask tail after the 27-char prefix
A = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-_"; plen = 27
tail = ''.join(A[(A.index(c) - hashlib.sha256(f"{seal}:{j}".encode()).digest()[0] % 64) % 64]
               for j, c in enumerate(p4[plen:]))
flag = "RUETCTF{" + p4[:plen] + tail + "}"
print(requests.post(U + "/rook/submit", json={"flag": flag}, timeout=20).text.strip())
print(flag)
```

Output:

```
[cp1] {"verified":true}
[cp2] {"verified":true}
[cp3] {"verified":true}
[cp4] {"verified":true}
[submit] 200 {"accepted":true}
RUETCTF{r0Ok_5t4NDs_831OrE_7HE_end_0f_gaMBiT_A7_7a1a1MaR1}
```

## Flag

```
RUETCTF{r0Ok_5t4NDs_831OrE_7HE_end_0f_gaMBiT_A7_7a1a1MaR1}
```

The README says the flag doesn't change when the instance restarts. Each instance re-keys only the intermediate files, so the decrypted values differ, but the final flag is the same.
