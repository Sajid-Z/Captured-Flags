# Analysis: No Singara Without Paperwork

- **Category:** OSINT
- **Target Instance:** `https://dossier-d9eb92fda2ab.inst.mock.ductf.com`
- **Flag:** `DUCTF{7he_env31oPe_7olD_7He_te4_C0mMi77ee_eV3RY7h1Ng}`

---

## 1. Challenge Overview & Briefing
The challenge briefing states:
> *The TSC Tea Committee will not release a single taka for tonight's singara until someone files a dossier on the people behind this CTF. The Committee trusts no website. It trusts only what our domain tells the whole world.*
>
> *An informant has already opened the file. It sits in a drawer named for the dossier itself, a low line before the word, under the name we sign our letters with.*
>
> *You have had a letter from us already. Read the envelope, not the letter.*
>
> *The Committee runs on cha and procedure, in that order. Mostly procedure.*

The Answer Desk at `https://dossier-d9eb92fda2ab.inst.mock.ductf.com` asks 4 questions:
1. What does the first card say? (its `stamp=` value)
2. Every letter we send carries a seal, and the seal has a public face. What are the last 8 hex digits of its modulus?
3. What seal did the last card carry?
4. What file number does the Committee give the dossier?

---

## 2. Step-by-Step Investigation & Key Findings

### Step 1: DKIM Enumeration & Card 1
- **Clue:** *"under the name we sign our letters with"* and *"a drawer named for the dossier itself, a low line before the word"* (`_dossier`).
- The automated letter/email sent to participants for registration came from `ductf.com`.
- Inspecting DKIM records under `ductf.com` revealed the active selector: `resend._domainkey.ductf.com`.
- The drawer is located at `resend._dossier.ductf.com`.
- **DNS Query:**
  ```bash
  dig +short txt resend._dossier.ductf.com
  ```
- **TXT Record Output:**
  ```text
  "ductf26 dossier | card 1 of 3 | stamp=singara-c3ps2 |"
  "pin=_{ns}.{landing}._dossier.ductf.com |"
  "ns: of the two voices that answer for this zone, the one that comes first in the alphabet (first label only). landing: the AWS region where letters returned to rsend finally land."
  ```
- **Finding for Question 1:**
  - `stamp=singara-c3ps2`
  - Answer 1 = `singara-c3ps2`

---

### Step 2: Extracting the Seal Public Modulus (Question 2)
- **Clue:** *"Every letter we send carries a seal, and the seal has a public face. What are the last 8 hex digits of its modulus?"*
- The DKIM public key for the email signer is hosted at `resend._domainkey.ductf.com`:
  ```text
  p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCnpXyx4wiwqPLaeokp923lNG+dm2d+MNgGyfEJsaB0A3l+aer7IE8y2+iuB/X4Xkx/AgGUHdqto/DrS2eXMgdxa4EIlitpk/JLjIKq5KC7XWOtp2jsIZA5MHczNCwDUnifAaxcI47RHGNoW7sDnsimflPdBz6QJbFlgThWvAGLswIDAQAB
  ```
- Decoding this 1024-bit RSA public key:
  - Modulus (hex): `0xa7a57cb1e308b0a8f2da7a8929f76de5346f9d9b677e30d806c9f109b1a07403797e69eafb204f32dbe8ae07f5f85e4c7f0201941ddaada3f0eb4b67973207716b8108962b6993f24b8c82aae4a0bb5d63ada768ec219039307733342c0352789f01ac5c238ed11c63685bbb039ec8a67e53dd073e9025b165813856bc018bb3`
  - Last 8 hex digits: `bc018bb3`
- **Finding for Question 2:**
  - Answer 2 = `bc018bb3`

---

### Step 3: Card 2 & Certificate Transparency Trail
- Card 1 gave the pin formula: `pin=_{ns}.{landing}._dossier.ductf.com`
  - `ns`: Nameservers for `ductf.com` are `alaric.ns.cloudflare.com` and `liv.ns.cloudflare.com`. The one first in alphabetical order (first label only) is `alaric`.
  - `landing`: AWS region for Resend bounces / return-path = `ap-northeast-1`.
- **DNS Query:**
  ```bash
  dig +short txt _alaric.ap-northeast-1._dossier.ductf.com
  ```
- **TXT Record Output:**
  ```text
  "ductf26 dossier | card 2 of 3 |"
  "The registry swears this domain was born this month. The certificate logs remember an older life. |"
  "pin=_{first:%Y%m%d}.{busiest}._dossier.ductf.com | first: notBefore (UTC) of the oldest certificate ever logged for the zone. busiest: the named host that earlier life certified most often."
  ```

---

### Step 4: Certificate Transparency Analysis & Card 3 (Question 3)
- Querying crt.sh for `ductf.com`:
  - Oldest certificate `notBefore` (UTC): `2023-10-21 15:08:27 UTC` -> `%Y%m%d` = `20231021`.
  - Named host certified most often across the earlier lifecycle (2023–2024): `contest` (`contest.ductf.com`).
- Target subdomain: `_20231021.contest._dossier.ductf.com`
- **DNS Query:**
  ```bash
  dig +short txt _20231021.contest._dossier.ductf.com
  ```
- **TXT Record Output:**
  ```text
  "ductf26 dossier | card 3 of 3 | seal=kalbaishakhi-qsbwb |"
  "file no. = the days the domain slept: from that first certificate's notBefore to the day the registry says it was registered again (both UTC)."
  ```
- **Finding for Question 3:**
  - `seal=kalbaishakhi-qsbwb`
  - Answer 3 = `kalbaishakhi-qsbwb`

---

### Step 5: WHOIS & Sleeping Days Calculation (Question 4)
- **WHOIS Query for `ductf.com`:**
  - Creation Date: `2026-10-15T14:05:49Z` (UTC Date: `2026-10-15`)
- First certificate date (UTC): `2023-10-21`
- Difference in calendar days between `2023-10-21` and `2026-10-15`:
  $$2026\text{-}10\text{-}15 - 2023\text{-}10\text{-}21 = 1090\text{ days}$$
- **Finding for Question 4:**
  - Answer 4 = `1090`

---

### Step 6: Submission & Flag Retrieval
Submitting all 4 answers via `POST /submit`:
```json
{
  "answers": [
    "singara-c3ps2",
    "bc018bb3",
    "kalbaishakhi-qsbwb",
    "1090"
  ]
}
```
**Response:**
```json
{
  "correct": 4,
  "total": 4,
  "flag": "DUCTF{7he_env31oPe_7olD_7He_te4_C0mMi77ee_eV3RY7h1Ng}"
}
```
