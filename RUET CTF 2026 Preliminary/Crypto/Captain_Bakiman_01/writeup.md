---
title: "Captain Bakiman"
ctf: "RUET CTF (CSE Fest 2k27)"
date: 2026-12-08
category: crypto
difficulty: medium
points: 500
flag_format: "RUETCTF{...}"
author: "ctfkorbo2"
---

# Captain Bakiman

## Summary

The attachment is a self-contained `turf.html` game that gates three "locks," each accepting a lowercase password whose MD5 / SHA-1 / SHA-256 must match a published hash. Opening all three XOR-decodes a hidden "hishab no." that completes the flag. Lock 1 is brute-forceable; locks 2 and 3 are recovered from the story clues embedded in the game's chat log.

## Solution

### Step 1: Understand the gate

`Turf_war.zip` contains `turf.html` (with inline MD5/SHA-1/SHA-256 implementations) and `hashes.txt`:

```
Lock 1: 6b9a24beef838d9382c750a6b44ccdb4            (32 hex -> MD5,    5 letters)
Lock 2: bcf0a9f94a75a26e024cc402a855c1b7721148a7    (40 hex -> SHA-1,  13 letters)
Lock 3: c2002e5d567bdada33afbb7acda83f4fd42a880bb9715c56c720137ad2e7e059  (64 hex -> SHA-256, 16 letters)
```

The JS checks `byLength[hash.length](input.toLowerCase()) === hash`, and once all three open, derives a receipt code:

```js
ks   = sha256("bakiman-receipt|" + RECEIPT.slice(0,16) + "|" + ANSWERS.join("|"));
code = RECEIPT.slice(16) bytes  XOR  ks bytes          // RECEIPT = "9a4123a11b35b8ce5a4dbf82388f62ad"
```

### Step 2: Recover the three passwords

- **Lock 1** (5 letters, MD5): pure brute force over `a–z` → `meyra`.
- **Lock 2** (13 letters, SHA-1): the in-game ticket is the *2019 UEFA Champions League final, Madrid, 1 June 2019*, played at the **Wanda Metropolitano**. *"Sponsors come and go"* = Wanda (the naming sponsor); *"Tea can only hide me"* = the word under the cha/tea stain → `metropolitano`.
- **Lock 3** (16 letters, SHA-256): the "ball" is simultaneously a pomelo (big citrus, pink inside — **jambura** at a Bangladeshi bazaar) and a C₆₀ molecule (*"60 carbons arranged like a football"* = buckminster**fullerene**; its *family* name is `fullerene`). *"Leave no room for the cat"* = no separator → `jamburafullerene`.

### Step 3: Assemble (one complete script)

The in-page instructions: three locks → four words (lock 3 splits into its two component words), joined by `_`, then `_` + the 8-char hishab no.

```python
import hashlib, itertools, string

# --- hashes from hashes.txt ---
H1 = "6b9a24beef838d9382c750a6b44ccdb4"                                     # MD5, 5
H2 = "bcf0a9f94a75a26e024cc402a855c1b7721148a7"                             # SHA1, 13
H3 = "c2002e5d567bdada33afbb7acda83f4fd42a880bb9715c56c720137ad2e7e059"     # SHA256, 16

# Lock 1: brute force 5 lowercase letters
lock1 = next("".join(t) for t in itertools.product(string.ascii_lowercase, repeat=5)
             if hashlib.md5("".join(t).encode()).hexdigest() == H1)

# Locks 2 & 3: clue-derived, verified against the hashes
lock2 = "metropolitano"
lock3 = "jamburafullerene"              # jambura + fullerene
assert hashlib.sha1(lock2.encode()).hexdigest()   == H2
assert hashlib.sha256(lock3.encode()).hexdigest() == H3

# Receipt: XOR second half of RECEIPT with a SHA-256 keystream over the answers
answers = [lock1, lock2, lock3]
RECEIPT = "9a4123a11b35b8ce5a4dbf82388f62ad"
ks = hashlib.sha256(("bakiman-receipt|" + RECEIPT[:16] + "|" + "|".join(answers)).encode()).hexdigest()
tail = RECEIPT[16:]
hishab = "".join(chr(int(tail[i:i+2], 16) ^ int(ks[i:i+2], 16)) for i in range(0, len(tail), 2))

# Flag: 4 words (lock3 split by _) + _ + hishab no.
word3a, word3b = "jambura", "fullerene"
print(f"RUETCTF{{{lock1}_{lock2}_{word3a}_{word3b}_{hishab}}}")
```

Output:

```
RUETCTF{meyra_metropolitano_jambura_fullerene_UUKN6FHW}
```

## Flag

```
RUETCTF{meyra_metropolitano_jambura_fullerene_UUKN6FHW}
```
