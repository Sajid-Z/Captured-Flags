# Challenge Analysis: Bambolian

## 1. Challenge Overview
- **Name:** Bambolian
- **Category:** OSINT
- **Points:** 415 (Dynamic)
- **Author:** k4w53r (Md. Abu Kawser / DU CSE)
- **Initial Description:**
  > Some kind of bambolian language, eh?
  > B£8gK3tE%§nCqg7a)M5åmLFy,Jh'GdrUæTwRKsà-aΨ&_ΘE(ÆJECÖ--ThgΞù¡æmE§U7r<t1Tu"æcS'NÅw)Σ£twxÆöqUpqkn)WVo%FX%DmTΔkÑ'0;ñΦVÆbøöΣ6/ÄÉB$ñHòr!ö¥§ÇdßåΦS@üGEò;zz7_Üoj68n5Cnfò:lÉ¡>a
- **Updated Platform Description:**
  > Some kind of bambolian language, eh?
  > BéÄæ)GRåØä:ìGÆW£æ1L;6.Ωe*'!ΛΘ_JPnOÜF+Oñ/@YÅ¡båΠj&Δùm-.O#ΞdÆxo6ΔzQWIkQ>OTöoØIΛ4=L+!2£f?ΔÇoé¿LDΘ<¤1>ΔÆΞkY:sΓ%n4@e=U;ÆP2;uùY£6O£f'oR=y*TU:ÅxOEh&¡#p'kå;uΣΔÑAÖYQN3Ψ¤chY*¤2
- **Attached Files:**
  - `files/halelalelolela.png`

---

## 2. Full Investigation & Key Progression

### Step 1: Corrupted Image Repair (`files/halelalelolela.png`)
- Investigated the corrupted file `files/halelalelolela.png`:
  - Magic bytes corrupted to `PAG/` instead of PNG signature `\x89PNG\r\n\x1a\n`.
  - Chunk names were altered: `sBIX` $\rightarrow$ `sBIT`, `tEXX`/`tESt` $\rightarrow$ `tEXt`, `JDAT` $\rightarrow$ `IDAT`, `JEND` $\rightarrow$ `IEND`.
  - Dimensions in `IHDR` were swapped ($184 \times 975$ instead of $975 \times 184$).
- Rebuilt image (`recovered.png`), revealing the official leaderboard of:
  **Crisis Tech · July Hackathon 2026 Leaderboard**
  - 1st: `Nongor` (Logarithm · Khulna)
  - 2nd: `Jagoo Bahee` (প্রতিধ্বনি · Khulna)
  - 3rd: `Acoustic Voice-Call Data Relay` (Lone Warriors · Dhaka)

### Step 2: Author Identification & Project OSINT
- Challenge author `k4w53r` on the platform is Md. Abu Kawser (Discord: `kawser_48449`, GitHub: `Mayamoho`, DU CSE).
- Researched July Hackathon 2026 website (`https://hackathon2026.jrabd.org/`):
  - In Crisis Tech track, Kawser participated with project **Bornomala** (`https://hackathon2026.jrabd.org/showcase/JH26-ZC9R`).
  - Repository: `https://github.com/Mayamoho/bornomala`.
  - Registered Team Name: **`DU_RJOY`** (Dhaka).
  - Bornomala is an offline Bangla SMS compression tool using PPM context models, integer arithmetic coding, and packing into GSM 03.38 7-bit characters (prefixed with `'B'`).

### Step 3: Platform Ciphertext Update & Decoding
- The initial challenge description in `desc.txt` was encoded asking for GitHub stars (`Demo Flag - DUCTF{Purnota_10}`).
- Cross-checking the live contest API (`mock.ductf.com`) revealed the challenge author updated the ciphertext on the platform mid-contest.
- Decoding the updated platform ciphertext using Bornomala's model and arithmetic codec (`solve.js`):
  > **"The author of this challenge participated in a competition this year which was quite different from typical competitions. Can you find out his team name and project name of the project he built in that competition?Demo Flag - DUCTF{Purnota_10}"** $\rightarrow$ updated to:
  > **"The author of this challenge participated in a competition this year which was quite different from typical competitions. Can you find out his team name and project name of the project he built in that competition?Demo Flag - DUCTF{Purnota_Warfaze}"**

### Step 4: Flag Construction & Verification
- Team Name: `DU_RJOY`
- Project Name: `Bornomala`
- Format: `DUCTF{<TeamName>_<ProjectName>}`
- Final Flag: `DUCTF{DU_RJOY_Bornomala}` (Confirmed Accepted)

---

## 3. Confirmed Flag
```
DUCTF{DU_RJOY_Bornomala}
```
