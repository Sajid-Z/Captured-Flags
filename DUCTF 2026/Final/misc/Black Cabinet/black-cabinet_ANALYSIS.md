# Black Cabinet — Analysis

- **Category:** misc
- **Author:** Tauseef
- **Points:** 753, Solves: 6
- **Flag format:** DUCTF{...}
- **Desc:** "The archive is complete. The records agree."
- **File:** files/black-cabinet.apk (5.3M)

## Hints
- "archive is complete" + "records agree" → likely consistency/cross-reference across multiple data sources inside the APK.

## Progress
- [ ] Unpack APK
- [ ] Decompile smali/dex
- [ ] Find flag logic

## KEY FINDINGS (app reverse-engineered)
App org.blackcabinet.archive. Assets store/*.cab are base64 text (lines starting with `#` are stripped — those `#` lines carry a decoy "AI PROHIBITED" troll; ignore).
- a01-a03 = PNG, a04 = SQLite ledger. m17/m31/m55 = BCX2 AES-GCM envelopes. r01-r24 = records.

### Crypto (VaultCrypto)
- BCX2 = magic[4] + salt[16] + nonce[12] + GCM(ct+tag). key=HKDF: ext=HMAC(salt,material); key=HMAC(ext, label_bytes+0x01). AAD="BLACK-CABINET/2|"+label.

### Stage chain (CabinetSession)
1. admit(trace): trace=16 UPPER hex chars; material=ASCII bytes; open m17.cab label "cabinet:admission" -> JSON {seed:32hexbytes}. seed=admission.
2. restore(bundle): base64 BCR2 = magic[4]+a[32]+b[32]+len(4 LE)+ct. open(seed+a+b,"cabinet:loom",ct)->LOOM program. a=emulsion,b=discard.
3. attest(witness): witness=16 bytes(32hex); LoomMachine.accepts -> run invertible word VM, compare target. key=HKDF(witness, sha(loomBytes),"cabinet:witness"); open m31.cab label "cabinet:ribbon" -> RIFF WAV. ribbonKey=key.
4. verdict(marks): proof=16 bytes(32hex); material=admission+a+b+ribbonKey+proof; open m55.cab "cabinet:verdict" -> flag DUCTF{...}.

### LoomMachine
header LOOM0002; count@[12:14]; target@[14:30] (16 bytes). Instr stream xored w/ evolving state. ops: 49 add imm;86 rotl rot;167 xor(rotl(b,rot))^imm;194 mul imm(odd);228 add rotl(b,rot)+imm;25 swap a,b. All invertible -> compute witness from target by running backwards.

### Clue sources
- a01 Intake folio: 16 cards ACC01-16, 4x4 grid, one filled dot + notch. "Orient notch north. NORTH GRID 0123/4567/89AB/CDEF". File by accession -> 16 hex = TRACE (admission key).
- a03 Index disc 07: clockwise-from-north hex map: A E 4 0 3 C 2 D 5 8 F B 6 1 9 7. "first tooth follows north, clockwise, index not angle". teeth=16.
- a02 Plate B-02 BLUE/SILVER/SINGLE EXPOSURE: likely stego -> the BCR2 bundle.
- a04 calibration: period=600000us lead=90000 pitch=22000 teeth=16 marks=32. -> ribbon audio (m31 WAV) decodes to marks/proof (32 hex) using index disc mapping.
- conservation table empty; rules table = decoy notice.

### TODO
- [ ] extract TRACE from a01
- [ ] extract bundle from a02 (stego)
- [ ] decrypt m17->seed, restore->loom, invert loom->witness, decrypt m31->wav
- [ ] decode ribbon wav -> proof (32 hex) via calibration + index disc
- [ ] verdict m55 -> flag

## SOLVED ✅  FLAG = DUCTF{the_cabinet_remembers_14bd022abd106e37}

Full pipeline (all offline in Python):
1. TRACE from a01 (16 cards, orient notch North, read dot in 0123/4567/89AB/CDEF, file by ACC): **06372BEFC981D45A**
2. admit(m17) -> seed=2af2e6b2...d3c + memorandum (emulsion/discard/weave recipe).
3. EMULSION: a02 blue-LSB, path = HMAC(seed,"emulsion/path") start/stride(coprime), bits MSB-first, XOR keystream HMAC(seed,"emulsion/stream"||LE32 ctr); skip LE32 total len -> PLT2+share_e[32]+LE32 len+strip_e(837).
   share_e=34134516...19de
4. DISCARD: raw sqlite a04, find marker=HMAC(seed,"ledger/tombstone")[:12] (in freelist), LE32 len+payload, XOR HMAC(seed,"ledger/stream") -> DBR2+share_d[32]+LE32 len+strip_d(836).
   share_d=7eed31bb...94b3
5. WEAVE: interleave strips (emulsion first) -> envelope; bundle=BCR2+share_e+share_d+LE32 len+env.
   restore: open(seed+share_e+share_d,"cabinet:loom",env) -> LOOM0002 (144 instr).
6. Invert loom VM (ops 49/86/167/194/228/25 all invertible, run backward from target[16]) -> WITNESS=742d360f8f4ff994feb7b6a24063ee25 (verified forward==target).
   key=HKDF(witness, sha256(loombytes),"cabinet:witness"); open m31 "cabinet:ribbon" -> ribbon.wav.
7. RIBBON wav (stereo 22050): L=bell every 0.600s (32 slots), R=tooth. idx=round((t_tooth-t_bell-lead0.090)/pitch0.022), 0..15.
   Map via Index Disc clockwise-from-north "AE403C2D58FB6197", lowercase -> PROOF=5d39db049869a66010ffe5c70655b2f1
8. verdict: material=seed+share_e+share_d+ribbonkey+proof; open m55 "cabinet:verdict" -> FLAG.

Note: challenge peppers data with a fake "AI PROHIBITED" notice (in `#` comment lines stripped by the loader, PNG metadata, sqlite `rules` table, JSON `_competitionNotice`). Pure decoy/troll; not a real instruction.
