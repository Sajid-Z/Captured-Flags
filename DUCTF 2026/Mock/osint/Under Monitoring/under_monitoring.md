===============================================================================
DUCTF 2026 - Under Monitoring Writeup
Category: OSINT
Points: 436
Author: ductf
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
The last monsoon rain of the year found the notice board outside the Arts faculty
before the volunteer did. Tonight's exhibition card was never printed. The dispatch
was filed under monitoring, and the volunteer left for Madhur Canteen.

We keep no website. Our watchers keep a name of their own, and every certificate
ever issued for them still remembers it. Ask that name for its dispatch, filed the
way machines file their notes: a low line before the word.

Three figures stand where the faculty meets the road. The slips will ask you
about them, and about the hands that cast them.

The card still isn't printed. The volunteer is, as ever, at Madhur over cha.

FILES PROVIDED:
--------------
- None (Live Web Service & DNS records under ductf.com)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE & CHALLENGE STRUCTURE

   Visiting the challenge instance at https://arts-aa16e6856e4b.inst.mock.ductf.com
   presents an answer desk with four questions:
   - q0: What does the first slip say? (its stamp= value)
   - q1: The hands behind the figures also made a large mural for the national broadcaster's Rampura building. What is the mural called?
   - q2: What dispatch code did the last slip hand you?
   - q3: What number does the printer put on the card?

   The description gives several key hints:
   - "Our watchers keep a name of their own, and every certificate ever issued for them still remembers it."
   - "The dispatch was filed under monitoring..."
   - "Ask that name for its dispatch, filed the way machines file their notes: a low line before the word."
   - "Three figures stand where the faculty meets the road."

2. CERTIFICATE TRANSPARENCY LOOKUP (LOCATING THE WATCHER)

   The hint "Our watchers keep a name of their own, and every certificate ever issued for them still remembers it" points to Certificate Transparency (CT) logs and monitoring services.
   
   Querying the Certspotter API for issued certificates under `ductf.com`:
   $ curl -s "https://api.certspotter.com/v1/issuances?domain=ductf.com&include_subdomains=true&expand=dns_names"

   Among the results:
   - `grafana.mock.ductf.com`
   - `mock.ductf.com`
   - `*.inst.mock.ductf.com`

   Grafana is the classic open-source monitoring / observability ("watcher") tool.

3. SLIP 1: DNS TXT ON THE WATCHER'S DISPATCH (Q0)

   The challenge instructs: "Ask that name for its dispatch, filed the way machines file their notes: a low line before the word."
   A "low line" represents an underscore (`_`), indicating a DNS TXT record at `_dispatch.grafana.mock.ductf.com`.

   Querying the TXT record:
   $ dig -t txt _dispatch.grafana.mock.ductf.com +short

   Output:
   "ductf26 arts-dispatch | slip 1 of 3 | stamp=jamdani-yj9y7 |"
   "Three stand where the Arts building meets the road: a farmer with a rifle and a grenade, a nurse with a first-aid box, a student who traded his books for a rifle. |"
   "pin=_{unveiled:%Y%m%d}.arts.ductf.com"

   - Slip 1 stamp value: `jamdani-yj9y7` (Answer to Question 1 / q0)

4. SLIP 2: THE THREE FIGURES & UNVEILING DATE

   The clue describes the iconic sculpture standing outside the Arts Faculty (Kala Bhaban) at Dhaka University:
   - Three figures: a farmer with rifle and grenade, a nurse with first-aid box, and a student with a rifle.
   - This identifies the famous Liberation War monument **Aparajeyo Bangla** ("Undefeated Bengal"), sculpted by **Syed Abdullah Khalid**.
   - Aparajeyo Bangla was unveiled on **December 16, 1979** (Victory Day of Bangladesh).

   Following the pin format `_{unveiled:%Y%m%d}.arts.ductf.com`:
   - Pin: `_19791216.arts.ductf.com`

   Querying the TXT record:
   $ dig -t txt _19791216.arts.ductf.com +short

   Output:
   "ductf26 arts-dispatch | slip 2 of 3 | the card is issued |"
   "The hands that cast the three were honoured for the language martyrs' day in their last spring, and were stilled before that year's monsoon came. |"
   "pin=_{the night they were stilled:%Y%m%d}.sculptor.arts.ductf.com"

5. SLIP 3: THE SCULPTOR'S LIFE & THE LAST DISPATCH (Q2 & Q3)

   The clue in Slip 2 references the sculptor Syed Abdullah Khalid:
   - "honoured for the language martyrs' day in their last spring": Awarded the Ekushey Padak in 2017.
   - "stilled before that year's monsoon came": Syed Abdullah Khalid passed away on the night of **May 20, 2017** at BIRDEM Hospital in Dhaka.

   Following the pin format `_{the night they were stilled:%Y%m%d}.sculptor.arts.ductf.com`:
   - Pin: `_20170520.sculptor.arts.ductf.com`

   Querying the TXT record:
   $ dig -t txt _20170520.sculptor.arts.ductf.com +short

   Output:
   "ductf26 arts-dispatch | slip 3 of 3 | dispatch=krishnachura-4wdsx |"
   "card no. = the days the three had stood guard while their maker lived: from the morning of the unveiling to the night he died."

   - Last dispatch code: `krishnachura-4wdsx` (Answer to Question 3 / q2)
   - Card number calculation: Number of days between December 16, 1979 and May 20, 2017:
     (2017-05-20) - (1979-12-16) = 13670 days.
   - Card number: `13670` (Answer to Question 4 / q3)

6. MURAL IDENTIFICATION (Q1)

   Question 2 asks: "The hands behind the figures also made a large mural for the national broadcaster's Rampura building. What is the mural called?"
   - The national broadcaster's Rampura building is the Bangladesh Television (BTV) headquarters in Rampura, Dhaka.
   - Syed Abdullah Khalid created a celebrated 447 sq ft relief mural inside the BTV Rampura Center titled **Abahaman Bangla** (1974).
   - Mural name: `Abahaman Bangla` (Answer to Question 2 / q1)

7. SUBMISSION & FLAG RECOVERY

   Submitting all four answers to `POST /submit`:
   ```json
   {
     "answers": [
       "jamdani-yj9y7",
       "Abahaman Bangla",
       "krishnachura-4wdsx",
       "13670"
     ]
   }
   ```

   The service responds with:
   ```json
   {
     "correct": 4,
     "total": 4,
     "flag": "DUCTF{7hre3_uNVanqui5Hed_FigUR3s_keP7_7he_d1sp4tCH}"
   }
   ```

TOOLS USED:
-----------
- Certspotter API (Certificate Transparency log enumeration)
- dig (bind9-dnsutils)
- Python 3 / Requests / datetime
- Web search / Banglapedia / Wikipedia

FLAG: DUCTF{7hre3_uNVanqui5Hed_FigUR3s_keP7_7he_d1sp4tCH}
