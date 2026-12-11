===============================================================================
DownUnderCTF 2026 - Black Cabinet Writeup
Category: Misc
Points: 753  (Solves: 6)
Author: Tauseef
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
The archive is complete. The records agree.
Flag Format : DUCTF{...}

FILES PROVIDED:
--------------
- black-cabinet.apk

SOLUTION:
---------

The APK (org.blackcabinet.archive) is a fake "archive registry" app. Every
clerical action in the UI is actually a crypto stage. Decompiling with jadx
reveals 4 stages (CabinetSession) chained by AES-GCM envelopes, where each
stage's key is hidden in a different asset. The whole thing is solvable
offline — the app never needs to run.

NOTE: the challenge is spammed with a fake "AI PROHIBITED / human-only" notice
(inside stripped `#` comment lines, PNG metadata, the sqlite `rules` table and
a JSON `_competitionNotice`). It is pure decoy/troll content embedded in the
files, not a real rule. Ignored.

1. INITIAL RECONNAISSANCE

   assets/store/*.cab are NOT cab files — they are base64 text. AssetStore
   strips lines beginning with `#` then base64-decodes:
   - a01-a03 = PNG, a04 = SQLite ledger
   - m17 / m31 / m55 = "BCX2" AES-GCM envelopes
   - r01-r24 = records (red herrings for reassembly)

   Crypto (VaultCrypto):
     BCX2 = "BCX2" | salt[16] | nonce[12] | GCM(ct+tag)
     key  = HKDF:  ext = HMAC-SHA256(salt, material)
                   key = HMAC-SHA256(ext, label_bytes || 0x01)
     AAD  = "BLACK-CABINET/2|" + label

2. STAGE 1 — ADMISSION KEY FROM a01 (Intake folio)

   a01.png = 16 punch-cards (ACC 01-16), each a 4x4 dot grid with one filled
   dot plus a notch (orientation marker).
   Rule: "Orient the notch North", read dot against grid 0123/4567/89AB/CDEF,
   file by accession -> 16 hex digits.
   Detected dot + notch per card programmatically, rotated so notch=North:

     TRACE = 06372BEFC981D45A

   admit(): open(m17, label "cabinet:admission", material=ASCII(trace))
   -> JSON { seed = 2af2e6b2...bddf61d3c, memorandum = full stego recipe }.

3. STAGE 2 — TWO 32-BYTE SHARES (emulsion + discard)

   EMULSION (blue-LSB stego in a02 "Plate B-02 / BLUE / SILVER"):
     - order pixels by a seeded path:
         H = HMAC(seed, "emulsion/path")
         start = LE32(H[0:4]) % N ; stride = (LE32(H[4:8]) | 1), bumped by 2
         until coprime with pixel count N
     - read blue LSB in that order, pack MSB-first
     - XOR with keystream HMAC(seed, "emulsion/stream" || LE32(ctr))
     - parse: LE32 total | "PLT2" | share_e[32] | LE32 len | strip_e
       share_e = 34134516...b87d19de

   DISCARD (deleted SQLite record / tombstone in raw a04 freelist):
     - marker = HMAC(seed, "ledger/tombstone")[:12]  -> locate in db bytes
     - LE32 len | payload ; XOR HMAC(seed, "ledger/stream" || LE32(ctr))
     - parse: "DBR2" | share_d[32] | LE32 len | strip_d
       share_d = 7eed31bb...58a394b3

4. STAGE 2b — WEAVE + LOOM

   Interleave the two strips (emulsion owns byte 0) -> envelope.
   bundle = "BCR2" | share_e | share_d | LE32(len) | envelope
   restore(): open(envelope, "cabinet:loom", material = seed|share_e|share_d)
   -> "LOOM0002" program (144 instructions).

5. STAGE 3 — INVERT THE LOOM VM -> WITNESS

   LoomMachine runs a 4-word (16-byte) register VM, all ops invertible:
     49 add imm | 86 rotl | 167 xor(rotl(b)) ^ imm | 194 mul(odd)
     228 add rotl(b)+imm | 25 swap
   The instruction stream is XOR-masked by an evolving state; after decode,
   run the program BACKWARDS from the embedded 16-byte target:

     WITNESS = 742d360f8f4ff994feb7b6a24063ee25   (verified forward == target)

   attest(): key = HKDF(witness, sha256(loomBytes), "cabinet:witness")
             open(m31, "cabinet:ribbon") -> ribbon-07.wav (RIFF)

6. STAGE 4 — DECODE THE RIBBON AUDIO -> 32 MARKS

   ribbon.wav is stereo @ 22050 Hz. Calibration (from the public ledger):
     period=600000us lead=90000us pitch=22000us teeth=16 marks=32
   - LEFT  = "bell" onset every 0.600 s -> 32 slot references
   - RIGHT = "tooth" onset; index = round((t_tooth - t_bell - lead)/pitch), 0..15
   - map each index through Index Disc 07 (a03), clockwise-from-north
     "AE403C2D58FB6197", lowercase:

     PROOF = 5d39db049869a66010ffe5c70655b2f1

7. STAGE 5 — VERDICT

   verdict(): material = seed | share_e | share_d | ribbonKey | proof
              open(m55, "cabinet:verdict") -> flag.

TOOLS USED:
-----------
- jadx (APK decompilation)
- Python: PIL/numpy/scipy (image + audio analysis), cryptography (AES-GCM)
- sqlite3 (ledger + freelist tombstone)

FLAG: DUCTF{the_cabinet_remembers_14bd022abd106e37}
