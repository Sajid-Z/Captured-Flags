===============================================================================
DUCTF 2026 - No Singara Without Paperwork Writeup
Category: OSINT
Points: 500
Author: ductf
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
The TSC Tea Committee will not release a single taka for tonight's singara until
someone files a dossier on the people behind this CTF. The Committee trusts no
website. It trusts only what our domain tells the whole world.

An informant has already opened the file. It sits in a drawer named for the
dossier itself, a low line before the word, under the name we sign our letters with.

You have had a letter from us already. Read the envelope, not the letter.

The Committee runs on cha and procedure, in that order. Mostly procedure.

FILES PROVIDED:
--------------
- None (Live Web Service & DNS records under ductf.com)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE & CHALLENGE STRUCTURE

   Navigating to the challenge instance at https://dossier-d9eb92fda2ab.inst.mock.ductf.com
   displays the TSC Tea Committee answer desk form requesting four answers:
   - q0: What does the first card say? (its stamp= value)
   - q1: Every letter we send carries a seal, and the seal has a public face. What are the last 8 hex digits of its modulus?
   - q2: What seal did the last card carry?
   - q3: What file number does the Committee give the dossier?

   The challenge statement provides the starting pivot:
   - "It sits in a drawer named for the dossier itself, a low line before the word, under the name we sign our letters with."
   - "You have had a letter from us already. Read the envelope, not the letter."

2. CARD 1: EMAIL ENVELOPE & DKIM SELECTOR

   "Read the envelope, not the letter" refers to the technical email headers (the SMTP envelope and DKIM signature) of the registration/login email sent by `noreply@ductf.com`.

   DKIM signatures in email headers designate a selector (`s=`) used to sign outgoing mail, whose public key is published in DNS at `<selector>._domainkey.<domain>`.
   Enumerating DKIM selectors on `ductf.com` reveals:
   - Selector: `resend`
   - DKIM record: `resend._domainkey.ductf.com`

   The "drawer named for the dossier itself, a low line before the word, under the name we sign our letters with" corresponds to:
   `resend._dossier.ductf.com`

   Querying the TXT record:
   $ dig +short txt resend._dossier.ductf.com
   "ductf26 dossier | card 1 of 3 | stamp=singara-c3ps2 |" "pin=_{ns}.{landing}._dossier.ductf.com |" "ns: of the two voices that answer for this zone, the one that comes first in the alphabet (first label only). landing: the AWS region where letters returned to rsend finally land."

   - Question 1 Answer: stamp= value = "singara-c3ps2"

3. QUESTION 2: THE PUBLIC FACE OF THE EMAIL SEAL

   Question 2 asks for the last 8 hex digits of the modulus of the seal carried by every letter sent.
   Querying the DKIM public key record:
   $ dig +short txt resend._domainkey.ductf.com
   "p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCnpXyx4wiwqPLaeokp923lNG+dm2d+MNgGyfEJsaB0A3l+aer7IE8y2+iuB/X4Xkx/AgGUHdqto/DrS2eXMgdxa4EIlitpk/JLjIKq5KC7XWOtp2jsIZA5MHczNCwDUnifAaxcI47RHGNoW7sDnsimflPdBz6QJbFlgThWvAGLswIDAQAB"

   Decoding the base64-encoded SubjectPublicKeyInfo structure into an RSA public key yields:
   - Modulus: 0xa7a57cb1e308b0a8f2da7a8929f76de5346f9d9b677e30d806c9f109b1a07403797e69eafb204f32dbe8ae07f5f85e4c7f0201941ddaada3f0eb4b67973207716b8108962b6993f24b8c82aae4a0bb5d63ada768ec219039307733342c0352789f01ac5c238ed11c63685bbb039ec8a67e53dd073e9025b165813856bc018bb3
   - Last 8 hex digits: "bc018bb3"

   - Question 2 Answer: "bc018bb3"

4. CARD 2: NAMESERVERS & RESEND BOUNCE REGION

   Card 1 directed us to `pin=_{ns}.{landing}._dossier.ductf.com`:
   - `ns`: "of the two voices that answer for this zone, the one that comes first in the alphabet (first label only)."
     Querying NS records for `ductf.com`:
     - `alaric.ns.cloudflare.com`
     - `liv.ns.cloudflare.com`
     Alphabetically first label: "alaric".
   - `landing`: "the AWS region where letters returned to rsend finally land."
     Resend inbound and bounce processing region: "ap-northeast-1".

   Querying the TXT record for `_alaric.ap-northeast-1._dossier.ductf.com`:
   $ dig +short txt _alaric.ap-northeast-1._dossier.ductf.com
   "ductf26 dossier | card 2 of 3 |" "The registry swears this domain was born this month. The certificate logs remember an older life. |" "pin=_{first:%Y%m%d}.{busiest}._dossier.ductf.com | first: notBefore (UTC) of the oldest certificate ever logged for the zone. busiest: the named host that earlier life certified most often."

5. CARD 3: CERTIFICATE TRANSPARENCY LOGS

   Card 2 specifies:
   - `first`: `notBefore` (UTC) in `%Y%m%d` of the oldest certificate ever logged for `ductf.com`.
   - `busiest`: the named host that earlier life certified most often.

   Querying Certificate Transparency logs (via crt.sh):
   $ curl -s "https://crt.sh/?q=ductf.com&output=json"

   Analysis of historical certificates:
   - The oldest certificate logged has notBefore: `2023-10-21 15:08:27 UTC` -> `20231021`.
   - Host certification frequency across historical records shows `contest` (`contest.ductf.com`) certified most frequently among individual subdomains.

   Target subdomain: `_20231021.contest._dossier.ductf.com`

   Querying the TXT record:
   $ dig +short txt _20231021.contest._dossier.ductf.com
   "ductf26 dossier | card 3 of 3 | seal=kalbaishakhi-qsbwb |" "file no. = the days the domain slept: from that first certificate's notBefore to the day the registry says it was registered again (both UTC)."

   - Question 3 Answer: seal value = "kalbaishakhi-qsbwb"

6. QUESTION 4: SLEEPING DAYS CALCULATION

   Card 3 defines the dossier's file number:
   "the days the domain slept: from that first certificate's notBefore to the day the registry says it was registered again (both UTC)."

   - First certificate `notBefore` date: `2023-10-21`
   - WHOIS creation date for `ductf.com`: `2026-10-15T14:05:49Z` (Date: `2026-10-15`)

   Calculating the date difference:
   2026-10-15 - 2023-10-21 = 1090 days

   - Question 4 Answer: "1090"

7. SUBMISSION & RETRIEVAL OF FLAG

   Submitting the four answers to the instance endpoint:
   $ curl -s -X POST -H "Content-Type: application/json" \
     -d '{"answers": ["singara-c3ps2", "bc018bb3", "kalbaishakhi-qsbwb", "1090"]}' \
     https://dossier-d9eb92fda2ab.inst.mock.ductf.com/submit

   Response:
   {"correct": 4, "total": 4, "flag": "DUCTF{7he_env31oPe_7olD_7He_te4_C0mMi77ee_eV3RY7h1Ng}"}

TOOLS USED:
-----------
- dig (DNS reconnaissance)
- whois (domain registration metadata)
- crt.sh (Certificate Transparency API)
- Python (solver script and cryptographic public key modulus extraction)

FLAG: DUCTF{7he_env31oPe_7olD_7He_te4_C0mMi77ee_eV3RY7h1Ng}

