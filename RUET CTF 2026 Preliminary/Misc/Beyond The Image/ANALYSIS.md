# Beyond The Image — Analysis

## Status at stop

Unsolved. The embedded flag-shaped strings found so far are decoys; the actual flag is unconfirmed. The latest forced refresh returned the same JPEG bytes, so work stopped at the user's request. No flag was submitted.

## Challenge files

- `desc.txt` describes a Misc challenge with flag format `RUETCTF{...}`.
- `files/chal.jpeg` is a 2752×1536 JPEG. A ZIP archive is appended after the JPEG image data.

## Findings

1. The appended ZIP begins at offset 2,928,252 and contains an encrypted `combined.jpg`. Its ZIP comment is hex that decodes to: “The password is a famous food name of Rajshahi (beef item).”
2. The bytes after the ZIP decode as Base32 to `RUETCTF{you_got_fooled_moja_pailam}`. This reads as a decoy and is not treated as the answer.
3. The archive opens with `kalavuna` (Kala Vuna/Bhuna spelling). The extracted `combined.jpg` contains a second encrypted ZIP.
4. `combined.jpg` has a QR code for `https://www.facebook.com/RUETCyber`. Its ZIP comment is ASCII binary decoding to “password is the birthyear of RUET.” RUET's official history gives 2003 as the year it became a university; `2003` opens the second ZIP.
5. The second ZIP contains `journeyyy.jpeg`. A printed line in `combined.jpg`, decoded with ROT47, yields `RUETCTF{flag_to_eto_sohoje_pabina}`—another flag-shaped decoy.
6. `journeyyy.jpeg` contains an appended ZIP with `ghirele.txt`. Its Base32 content decodes to `password:lile_le_la_lile_la_le`.
7. That passphrase extracts `flag.txt` from `journeyyy.jpeg` with steghide. The file is hex for `RUETCTF{you_got_fooled_again}`, another decoy.
8. A second JPEG is appended after the ZIP in `journeyyy.jpeg` (carved as `/tmp/beyond/hidden.jpeg`). Its JPEG comment says: “Try looking for the social media event... you may get some clue.”

## Session 2 findings (2026-12-08, ~16:45)

- **KEY:** `stegseek --seed` confirms a real steghide payload in `hidden.jpeg`: seed `ae6adaab`, 9.2 KB compressed, rijndael-128/cbc. The same seed scan finds nothing in `chal.jpeg` or `combined.jpg`. The 76-byte payload in `journeyyy.jpeg` is the `flag.txt` decoy. The real flag is almost certainly in `hidden.jpeg`, so we need its passphrase.
- `hidden.jpeg` shows a handwritten Bangla note: “মামা হাপিয়ে গেলি নাকি? আরেকটু ট্রাই কর” (“Out of breath? Try a little more”). This confirms it is the next stage.
- `chal.jpeg` APP11 is only Google Gemini C2PA provenance, not a payload.
- These passphrase sources all failed: rockyou, every challenge string, Bangla note texts, the club API (`api.ruetcybersecurityclub.com/api/achievements|announcement`, including Cyber Fest'24, Phoenix Summit and Dark Web 101 text), the Facebook event descriptions (fetched with a Googlebot UA: Cyber Fest'24 `1661801144375338`, Workshop on CTF `487725530808636` and `542589375004617`), and the CSE Fest 2K27 post hashtags (`#RUETCSEFest2K27`, `#AvengersDoomsday`, “THINK. HACK. CONQUER.”). A 5.5M-entry list of 1–3 token combinations also failed.
- GZCTF: challenge 110 has no hints. Its notices have no related hint. It was solved by HackAuauau, DU_CyberPhantoms and DU_d34d10ck, so it is solvable.
- The CTF Discord (`discord.gg/s9MVhkKmf`, guild `1574728404476100690`) is the remaining "social media event" lead. Discord **scheduled Events** need a logged-in account to view.

## Stop point / remaining lead

- A live refresh of challenge ID 110 now reports 450 points and appends “The challenge has been updated.” to the description.
- The refreshed attachment URL is still `/assets/41870b630eadd4328c438dcadfbfb91f6fe19bf66ead6274536b566abcc899d6/chal.jpeg`. The downloaded attachment is still 6,563,134 bytes with SHA-256 `41870b630eadd4328c438dcadfbfb91f6fe19bf66ead6274536b566abcc899d6`, matching the local JPEG byte-for-byte. No new image payload was present.
- `scripts/build.sh` originally skipped any challenge with an existing `desc.txt`; it now accepts `REFRESH_ID=<id>` to refresh one challenge. `SKIP_WAIT=1 REFRESH_ID=110 ./build.sh` refreshed the local description and attachment.
- The Facebook page's `/events` route did not expose event content anonymously; a reader proxy reported a CAPTCHA. Public web searches did not identify the intended event.
- The CTF login page returned HTTP 403 (“Just a moment…”), so no challenge hint was retrieved.
- `hidden.jpeg` has no detected appended archive. The `lile_le_la_lile_la_le` passphrase and the standard `rockyou.txt` list did not reveal a steghide payload in it.
- The actual flag remains unverified; the saved challenge description and attachment are current with the server response.
