---
title: "Postmark: San Rafael"
ctf: "RUET CTF (CSE Fest 2k27)"
date: 2026-12-08
category: crypto
difficulty: medium
points: 500
flag_format: "RUETCTF{...}"
author: "sajid"
---

# Postmark: San Rafael

## Summary

The challenge is a puzzle modelled on the Zodiac killer's 1969 "Z340" cipher. The card is a 20×17 grid of hand-drawn symbols that uses a homophonic substitution (one letter can be written with several different symbols). The positions are also scrambled using the Z340 split into blocks of 9, 9 and 2 lines, read diagonally. Block 2 is read in the mirrored direction, starting from the circled mark. Decoding block 2 gives the flag.

## Solution

### Step 1: Read the exhibits

`handout.zip` contains `case_70-3401-H_exhibits.pdf`. It has 5 pages, all scanned images:

| Page | Content | What it gives |
|---|---|---|
| 1 | Memo + "Weiss 11-18" sketch | Card is **20 lines × 17**. Block layout **9 / 9 / 2 (2 OK = read straight)**. Read pattern: **1 down, 2 right**, wrapping (`cf. '69 card`, the Z340). **"blk 2 mirrors from mark"**. **"copy 9-2 figures as written – do not respell"** |
| 2 | Exhibit 7, the 340-symbol card | Ciphertext. One **M** in line 10 is circled (the "mark") |
| 3 | Sheet 9-1 | Homophones for the uppercase letters A–Z (the scribbled symbols are crossed-out revisions and never appear on the card) |
| 4 | Sheet 9-2 | Symbols for lowercase letters, digits and `{ } _`. **Crossed arrows swap the pair**: flag→y, ●→d, wine glass→`{`, eye→i, ⊠→j, #→v, ★→x, spiral→l, ♀→1, ≈→b, Ψ→a, (→m, arch→z, φ→5, bowtie→t, hourglass→g, ⊕-diamond→7, umbrella→`_` |
| 5 | Chain of custody | Context only |

I transcribed the card by hand from a 300-dpi render (`pdftoppm -r 300`) and substituted each symbol using 9-1 (uppercase) and 9-2 (lowercase, digits, marks). Similar-looking symbols needed care:
- `ʍ` (X) and `M` (K): the middle point of `ʍ` reaches the baseline.
- `⟐` (R), `⟠` (O) and the eye (i).
- bell (0) and umbrella (`_`).
- φ (5, vertical bar) and ⊖ (6, horizontal bar).

### Step 2: Undo the transposition

- **Block 1 (lines 1–9):** start at (0,0) and step +1 row, +2 columns, wrapping on a 9×17 torus. The result is readable English ending in "…IF YOU CAN WAL".
- **Block 2 (lines 10–18):** mirrored. Start at the circled M (row 0, col 5, which is K) and step +1 row, −2 columns. It continues "…K IT RUETCTF{…}".
- **Block 3 (lines 19–20):** read straight: "BY THE TIME YOU READ THIS I AM GONE" plus filler "EBEORIE", a nod to the real Z340 ending.

```python
# Symbols transcribed and substituted with keys 9-1 (UPPER) and 9-2 (lower/digits/marks)
B1 = """IRLTETSANTITNIOUY ROHEORAHANTTTLOWH REPUOHTYDEYKSHTOT
OTORRCPASIMPITPEH YEKHTEIAEVONYAAHE ALRWSEEIZNYEFGCPM
EATLEAAWISEWOIFTA ORRCCBAYNATYIAUNU GNRDSRAUDIDYSOFLA""".split()
B2 = """X45cFKIWRHNELNNVE _4{INHIEFELDDEPK7 fTSETMRWCTMMOC_Pr
TNEIOHAHYYLF14D0R AWNANEBCIP45_1UOT TTNYOACX875dEPHGI
OSORE}__13TSEALOI KDHTJ51DCERILFSTT AHR7P_TBANWTISIAA""".split()
B3 = ["BYTHETIMEYOUREADT", "HISIAMGONEEBEORIE"]

def diag(block, r0, c0, dc):
    return "".join(block[(r0 + i) % 9][(c0 + dc * i) % 17] for i in range(153))

pt = diag(B1, 0, 0, +2) + diag(B2, 0, 5, -2) + "".join(B3)  # block 2 mirrored, from the circled mark
print(pt)
import re; print(re.search(r"RUETCTF\{[^}]*\}", pt).group())
```

Output:

```
IHOPEYOUAREHAVEINGLOTSOFFUNTRYINGTOREADMYCARDTHEPAPERSSAYIAMACRANKTHATCANTSPELLBUTTHEYREADITTHEWAYITLOOKSANDNOTTHEWAYIWROTEITSOHEREISYOURPRIZEIFYOUCANWALKITRUETCTF{f01d3D_c4rD_511P5_P457_5747_148_JRXKCFPX}THEPOLICEHAVEMYCARDANDMYBOOKANDTHEYSTILLCANNOTSEEWHATISINFRONTOFTHEMIWILLWRITEAGAINWHENTHERAINSTOPSEBBYTHETIMEYOUREADTHISIAMGONEEBEORIE
RUETCTF{f01d3D_c4rD_511P5_P457_5747_148_JRXKCFPX}
```

The flag keeps the letter case exactly as decoded: symbols from sheet 9-1 give capitals and symbols from 9-2 give lowercase. The digits stay as written, per the memo's "do not respell". It reads as "folded card slips past stat lab". The memo's note that the card "gives nothing we can read, except at the bottom" fits: only block 3 is readable without undoing the transposition.

## Flag

```
RUETCTF{f01d3D_c4rD_511P5_P457_5747_148_JRXKCFPX}
```
