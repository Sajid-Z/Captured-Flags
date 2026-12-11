===============================================================================
DUCTF 2026 Mock - Bambolian Writeup
Category: OSINT
Points: 415
Author: k4w53r
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
Some kind of bambolian language, eh?
BéÄæ)GRåØä:ìGÆW£æ1L;6.Ωe*'!ΛΘ_JPnOÜF+Oñ/@YÅ¡båΠj&Δùm-.O#ΞdÆxo6ΔzQWIkQ>OTöoØIΛ4=L+!2£f?ΔÇoé¿LDΘ<¤1>ΔÆΞkY:sΓ%n4@e=U;ÆP2;uùY£6O£f'oR=y*TU:ÅxOEh&¡#p'kå;uΣΔÑAÖYQN3Ψ¤chY*¤2

FILES PROVIDED:
--------------
- halelalelolela.png

SOLUTION:
---------

1. INITIAL RECONNAISSANCE & IMAGE REPAIR

   The challenge provided an apparently corrupted file named `halelalelolela.png`.
   Inspecting the binary revealed several issues preventing it from opening:
   - Corrupted PNG magic signature (`PAG/` instead of `\x89PNG\r\n\x1a\n`)
   - Scrambled chunk identifiers (`sBIX` -> `sBIT`, `tEXX`/`tESt` -> `tEXt`, `JDAT` -> `IDAT`, `JEND` -> `IEND`)
   - Swapped dimensions in the `IHDR` chunk (width 184 and height 975; correct aspect was 975x184)
   - Transposed length field headers for `IDAT` chunks

   Writing a quick Python repair script reconstructed the valid PNG image. The recovered
   image displayed a screenshot of the leaderboard for the Crisis Tech track of the
   "July Hackathon 2026":
   - 1st: Nongor (Logarithm · Khulna)
   - 2nd: Jagoo Bahee (প্রতিধ্বনি · Khulna)
   - 3rd: Acoustic Voice-Call Data Relay (Lone Warriors · Dhaka)

2. OSINT ON AUTHOR AND COMPETITION

   The challenge author is listed as `k4w53r` (Md. Abu Kawser, DU CSE student, GitHub handle: `Mayamoho`).
   Reconnaissance on the July Hackathon 2026 platform (https://hackathon2026.jrabd.org/) located the full
   rankings and showcase submissions:
   - Kawser participated in the Crisis Tech track with the project "Bornomala" (Showcase ID `JH26-ZC9R`).
   - The registered team name on the official showcase and results leaderboard was `DU_RJOY`.
   - The project repository is hosted at https://github.com/Mayamoho/bornomala.

3. REVERSING THE "BAMBOLIAN" CIPHERTEXT

   Inspecting `Mayamoho/bornomala` revealed that the project is an offline Bangla SMS compression
   codec designed for disaster communications during internet blackouts.
   - It compresses text using a static Prediction by Partial Matching (PPM) model coupled with an
     integer arithmetic coder.
   - The compressed bitstream is packed into the 7-bit GSM 03.38 alphabet.
   - Messages encoded with the full GSM-7 profile begin with the prefix character `'B'`.

   The challenge string starts with `'B'`, indicating that it is ciphertext compressed using Bornomala.

4. PLATFORM CIPHERTEXT UPDATE & DECODING

   Cross-referencing the challenge text on the live platform (`https://mock.ductf.com/api/v1/challs`)
   showed that the author updated the description ciphertext mid-contest.
   Decoding the updated string with Bornomala's model (`model.bin`) and codec produced the plaintext:

   "The author of this challenge participated in a competition this year which was quite different
   from typical competitions. Can you find out his team name and project name of the project he built
   in that competition?Demo Flag - DUCTF{Purnota_Warfaze}"

5. FLAG CONSTRUCTION

   From the decoded instructions and demo format `DUCTF{Purnota_Warfaze}`:
   - Team Name: `DU_RJOY`
   - Project Name: `Bornomala`
   - Format: `DUCTF{<TeamName>_<ProjectName>}`

   Combining the components yields the flag:
   `DUCTF{DU_RJOY_Bornomala}`

TOOLS USED:
-----------
- Python (PNG binary repair & structure parser)
- Node.js (Bornomala model decoding harness)
- cURL / Web Browser (July Hackathon OSINT & rCTF API reconnaissance)

FLAG: DUCTF{DU_RJOY_Bornomala}
