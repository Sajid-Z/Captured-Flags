# Forensic 10: Another Password — Analysis So Far

## Challenge Information
- **Category:** Forensics
- **Points:** 500
- **Flag Format:** `RUETCTF{password}`
- **Author:** `AVENGERS`
- **Description:** Dr. Doom's Windows login credentials appear to have been compromised, but the password is not stored directly on disk. Suspicious remnants scattered across his directories point to how the password was exposed.

---

## 1. Target Account & SAM Verification Hash
From `C:\Windows\System32\config\SAM` and `SYSTEM` (extracted from `Windows11.vdi` and dumped with `secretsdump.py`):
- **Target User:** `doom` (RID `1007`)
- **NTLM Hash:** `5fc5ab01062811431670592e70271f95`
- Offline dictionary cracking against `rockyou.txt` (`john --format=NT`) did not crack the hash.

---

## 2. Filesystem Forensics (`C:\Users\doom\`)
1. **Recent LNK & Deleted Archive:**
   - `C:\Users\doom\AppData\Roaming\Microsoft\Windows\Recent\Leftovers.lnk` pointed to `C:\Users\doom\.config\Leftovers.zip`.
   - `$UsnJrnl:$J` confirms `Leftovers.zip` was later deleted.
2. **Hidden Non-Breaking Space Directory (`U+00A0`):**
   - `C:\Users\doom\ \` (MFT `146747`, single non-breaking space `U+00A0`) contains `Leftovers\` (MFT `144754`).
   - Inside `Leftovers\` are **51** directories with 2-character Unicode names (e.g., `簹粁...`).
   - Subtracting `0x7c09` from each character's Unicode code point yields `0x<hex_char><8bit_index>`.
   - Sorting all 51 entries by the 8-bit binary index (`0..50`) reconstructs the string:
     ```
     cryptpadZyO8vpZE8tYWruFA1ENXLpM+SijdYGm0YJv27-dRYus
     ```
3. **Other `doom` User Folders:**
   - Checked `Desktop`, `Documents`, `Downloads`, `Pictures`, `Videos`, `OneDrive`, `Music`, and `C:\tmp`; no additional clues for Forensic 10 were found there.

---

## 3. CryptPad & Hidden `.onion` Service
1. **CryptPad:**
   - Opening `https://cryptpad.fr/pad/#/2/pad/view/ZyO8vpZE8tYWruFA1ENXLpM+SijdYGm0YJv27-dRYus/` in Chrome and reading the decrypted Rich Text CKEditor iframe revealed:
     ```
     http://35mq5fzvjxxjheaa6avanazclfqlk3zpt7mcjo4dxetwfcyvbgcjiuyd.onion
     ```
2. **Tor Hidden Service (`ChottoForums`):**
   - Connected via local Tor SOCKS5 proxy (`127.0.0.1:9059`).
   - `/` redirects to `/login?next=/` (`Login — ChottoForums`, Flask / Werkzeug/3.1.9 Python/3.12.3).
   - `/canary.txt` contains a fictional canary (`Signed: chotto`, `PGP: 0xC7A1 9D42 11BE 88F0`, `Date: 2026-12-05`).
   - `/rules` notes it is a fictional CTF board.
   - `/static/css/style.css` and HTML comments on `/login` and `/rules` contain no hidden clues.

---

## 4. Current Blocker (`/login` Secret)
The `/login` form contains hidden `next`, CSRF `gate`, and:
```html
<input id="secret" name="secret" type="password" class="textbox" inputmode="numeric" maxlength="64" ...>
```
With the prompt:
- `"The Passcode of Allsafe Cybersecurity's CEO is the Secret to login."`
- `"Note: BRUTEFORCE IS PROHIBITED AND NOT NECESSARY."`

### What We Know & What Remains
- **Allsafe Cybersecurity's CEO** in *Mr. Robot* is **Gideon Goddard**.
- Tested `123456Seven` (Ollie Parker's password from *Mr. Robot*) -> `"Invalid secret code. Access denied."` (and `inputmode="numeric"` indicates the expected secret is numeric).
- In *Mr. Robot* Season 1, Episode 8 (`eps1.7_wh1ter0se.m4v`), Elliot steals a 2FA/RSA SecurID passcode from Gideon's phone. Web search summaries did not reveal the exact numeric digits shown on screen in that scene (or whether a specific numeric passcode for Gideon appears in a frame/screenshot of the episode or another *Mr. Robot* reference).
- **Next step when resuming:** Obtain the exact numeric passcode associated with Gideon Goddard (e.g., by checking the exact frame/screenshot of Gideon's phone in `eps1.7_wh1ter0se.m4v` or verifying the exact *Mr. Robot* trivia/scene), submit it to `/login`, browse `ChottoForums` for Dr. Doom's exposed password, and verify it against `doom`'s NTLM hash `5fc5ab01062811431670592e70271f95`.

---

## 5. Continuation Update (2026-12-08)

- Read this analysis first, then read `desc.txt`. The description confirms the task is to recover the exposed password (`RUETCTF{password}`).
- OnionClaw preflight (`check_tor.py`) reports Tor unavailable at `127.0.0.1:9050`; a local listener check also found no service on the previously noted `9059` port. Per the OnionClaw skill, do not fetch the `.onion` site until Tor is running.
- Public web searches for the onion hostname, `ChottoForums`, and the clue wording returned no indexed results. Coverage of *Mr. Robot* confirms Gideon's phone supplied a temporary authentication token in S1E8, but did not reveal the numeric value needed by this challenge.
- The site login and password recovery remain unverified. No candidate flag was submitted or recorded as solved.
- **Resume condition:** Start Tor with a SOCKS listener on `127.0.0.1:9050` (or make an active Tor proxy available at the configured port), then re-run OnionClaw's preflight and continue at the `/login` gate.

---

## 6. Continuation Update (2026-12-09, session 2)

- Started a local Tor SOCKS proxy on `127.0.0.1:9050` (torrc in scratchpad, bootstrapped 100%).
- Re-reached the onion site `http://35mq5fzvjxxjheaa6avanazclfqlk3zpt7mcjo4dxetwfcyvbgcjiuyd.onion`.
  - `/` → `/login`. Confirmed gate: POST form with hidden `next`, CSRF `gate=<token>`, and `secret` (numeric). All nav links (Databases/Upgrades/Search/Escrow/Features) redirect to `/login`. `/register` = "Registration Closed". `/robots.txt`,`/sitemap.xml` = 404. `/canary.txt`,`/rules` = flavor only.
  - Hints: "The Passcode of Allsafe Cybersecurity's CEO is the Secret to login." + "BRUTEFORCE IS PROHIBITED AND NOT NECESSARY." + `inputmode="numeric"`.
- Interpretation: Allsafe CEO = **Gideon Goddard** (Mr. Robot). The numeric secret = the **RSA SecurID / 2FA token** Elliot reads off Gideon's phone in **S1E8 (eps1.7_wh1ter0se.m4v)**.
- **Exhaustive OSINT for the exact digits failed:** Wikipedia, fandom (402/paywalled to fetchers), episode transcripts (springfield/subslike), GeekWire "Rewind" (fetched via Wayback, full text read) — NONE transcribe the on-screen number. It only exists in a **frame of the episode video**.
- The episode video / `Windows11.vdi` is **NOT present on this machine** (searched home + scratchpad; `files/` dir is empty). The challenge disk image that originally held the clue+episode is gone.
- **BLOCKER:** need the exact numeric token from the episode frame. Options: (a) user provides the VDI/episode, (b) user provides the passcode directly, (c) locate the frame. No flag submitted.

---

## 7. Continuation Update (2026-12-09, session 2 cont.)

### VDI access established (no root / no nbd needed)
- VDI location: `/run/media/abdullah790/Entertainment Corner/RUET-CTF-Windows/Windows11/Windows11.vdi` (raw .vdi, 24 GB on disk / 80 GB virtual).
- Read it **read-only without mounting** using Dissect: `~/.venv/bin/pip install dissect.target`, then:
  - `~/.venv/bin/target-info "$VDI"` → host `DESKTOP-VC4B33P`, Win10 Pro 19045, TZ Europe/London, IP 192.168.56.101.
  - `~/.venv/bin/target-fs "$VDI" ls|cat|stat|walk|cp <c:/path>` (NOTE: subcommands are only `ls,cat,stat,walk,cp` — there is **no `find`**; use `walk` or `ls --recursive` for searching).
- Users present: `alex blake doom r.hasan svc-backup tommy` (+ default/public).

### Key finding: episode video is NOT on the image
- `doom`'s user folders (`Desktop Documents Downloads Pictures Videos Music`) are essentially **empty** of regular files (only desktop.ini / Edge.lnk). No `.m4v/.mp4/.mkv`, no Mr. Robot / Gideon / Allsafe / fsociety / SecurID named files anywhere under `c:/Users`.
- `c:/Users/doom/.config` **no longer exists** on the live image (the `Leftovers.zip` + non-breaking-space dir clue chain from earlier sessions must have been read from MFT/`$UsnJrnl` or a prior state).
- `Leftovers.lnk` still present at `c:/Users/doom/AppData/Roaming/Microsoft/Windows/Recent/`.

### Where this leaves the passcode
- Gate secret = numeric "Passcode of Allsafe Cybersecurity's CEO" (Gideon Goddard). The RSA/2FA token digits appear **only in a frame of Mr. Robot S1E8**, which is NOT on the VDI and NOT transcribed anywhere online (verified: Wikipedia, fandom, transcripts, GeekWire Rewind full text via Wayback).
- **Open leads to pursue next session (unfinished):**
  1. Search OTHER users' profiles (`alex blake r.hasan svc-backup tommy`) and `Public`/`ProgramData` with `target-fs "$VDI" walk c:/Users/<u>` for a Mr. Robot screenshot, note, or the passcode in a text file.
  2. Carve `$UsnJrnl`/MFT + Recent LNK targets + jumplists to reconstruct the deleted `.config`/`Leftovers` chain and any media the author placed.
  3. Try `target-qfind "$VDI" <needle>` for raw-disk strings: `Gideon`, `Allsafe`, `SecurID`, `fsociety`, `passcode`, `cryptpad`.
  4. If a screenshot/clip is found, OCR the token with `tesseract`, then submit to the onion `/login` gate and read Dr. Doom's exposed password off the forum.
- **Status: NOT solved. No flag submitted.** Blocker remains the exact Gideon passcode digits.

### Environment notes for resume
- Tor SOCKS proxy: start with `tor -f /tmp/.../tor/torrc` (SocksPort 127.0.0.1:9050). Onion: `http://35mq5fzvjxxjheaa6avanazclfqlk3zpt7mcjo4dxetwfcyvbgcjiuyd.onion` → `/login` (fields: `next`, `gate` CSRF, `secret` numeric).

---

## 8. Continuation Update (2026-12-09, session 3)

- Re-read this analysis before continuing. Tor is still reachable on `127.0.0.1:9050`; a read-only GET to the onion `/login` returned HTTP 200. No new login attempts were made.
- Searched again for the exact digits in public transcripts and episode coverage. Transcripts confirm that the token is temporary (the show says it changes in 90 seconds), but none transcribe its value. The official clip is listed at https://www.youtube.com/watch?v=JcyE2dbm1HQ; direct retrieval previously stopped at YouTube's “sign in to confirm you're not a bot” gate, and no cookie or anti-bot workaround was used.
- Examined the Simkl S1E8 screencap gallery through the Allsafe/Gideon sequence; none of the returned stills gave a readable token. The gallery's later stills are from subsequent scenes.
- Found a GeekWire still of Elliot holding Gideon's phone (`https://cdn.geekwire.com/wp-content/uploads/2015/08/robot5.png`) and a second repost/crop at `https://n00bsecurityblog.wordpress.com/wp-content/uploads/2019/12/htc-1.png`. The latter identifies the handset as an HTC One M8. The phone display is only a small, blurred region in both images. Perspective crop, contrast/sharpening, enlargement, and Tesseract OCR produced no reliable digits; I will not guess a passcode from those pixels.
- The challenge directory contains only `desc.txt` and this analysis file; the VDI searches recorded above found no copy of the episode. No flag was submitted or verified.

**Current blocker:** the required numeric token is visible only in the episode footage or a clear frame. A legible source for that frame (or the exact digits) is needed to finish the authorized login and recover/verify Doom's password. Do not brute-force the login.

---

## 9. Candidate Rejected (2026-12-09)

- User watched the clip, submitted `2494371`, and the onion login rejected it. Treat this as a tested, invalid candidate; do not retry it or brute-force nearby values.
- Exact-string web searches for `2494371` with Mr. Robot, Gideon, and Allsafe produced no relevant match.
- Rechecked the terminology: RSA describes a token-generated tokencode (commonly 6 or 8 digits) and, when a personal PIN is required, the PIN combined with the tokencode is the passcode. The show's phone display and whether this CTF wants a tokencode or a complete passcode remain unverified. See RSA's [SecurID Tokens](https://community.rsa.com/s/article/SecurID-Tokens-e9b663a7).
- Next useful evidence is a screenshot of the exact clip frame the user read, so the displayed value can be separated from adjacent timer/UI text and the required passcode form can be determined. No other numeric candidates have been submitted.

---

## 10. User-Provided Clip Frame (2026-12-09)

- Reviewed `/home/abdullah790/Pictures/Screenshot_2026-12-09_01_02_56.png`, showing the official “Elliot Hacks Gideons Phone” clip at `1:52 / 4:16`.
- The phone screen reads **“Passcode”** and shows an entry keypad with one masked character. The frame does not display the complete value `2494371` or a visible RSA tokencode.
- This appears to be the phone-unlock step before the separate changing RSA token is accessed. Since `2494371` was rejected by ChottoForums, the next useful frame is the later phone display with the RSA token, or the exact later frame Elliot copies into the computer.
