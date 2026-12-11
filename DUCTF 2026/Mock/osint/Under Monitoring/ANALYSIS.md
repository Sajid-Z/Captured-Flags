# Challenge Analysis: Under Monitoring

## Problem Overview
- **Category:** OSINT
- **Author:** ductf
- **URL:** `https://arts-aa16e6856e4b.inst.mock.ductf.com`
- **Description:**
  > The last monsoon rain of the year found the notice board outside the Arts faculty before the volunteer did. Tonight's exhibition card was never printed. The dispatch was filed under monitoring, and the volunteer left for Madhur Canteen.
  > 
  > We keep no website. Our watchers keep a name of their own, and every certificate ever issued for them still remembers it. Ask that name for its dispatch, filed the way machines file their notes: a low line before the word.
  > 
  > Three figures stand where the faculty meets the road. The slips will ask you about them, and about the hands that cast them.
  > 
  > The card still isn't printed. The volunteer is, as ever, at Madhur over cha.

## Step-by-Step Investigation & Key Findings

### 1. Certificate Transparency Recon
- The clue mentions:
  > *"Our watchers keep a name of their own, and every certificate ever issued for them still remembers it."*
  > *"The dispatch was filed under monitoring..."*
- Watchers / monitoring refers to a monitoring tool such as Grafana.
- Querying Certificate Transparency logs via Certspotter API for `ductf.com`:
  ```bash
  curl -s "https://api.certspotter.com/v1/issuances?domain=ductf.com&include_subdomains=true&expand=dns_names"
  ```
  Revealed certificates issued for:
  - `grafana.mock.ductf.com`
  - `mock.ductf.com`
  - `*.inst.mock.ductf.com`

### 2. DNS Investigation - Slip 1
- Clue: *"Ask that name for its dispatch, filed the way machines file their notes: a low line before the word."*
  - "low line" = underscore (`_`).
  - Target subdomain: `_dispatch.grafana.mock.ductf.com`.
- Querying TXT records:
  ```bash
  dig -t txt _dispatch.grafana.mock.ductf.com +short
  ```
- Output:
  ```text
  "ductf26 arts-dispatch | slip 1 of 3 | stamp=jamdani-yj9y7 |"
  "Three stand where the Arts building meets the road: a farmer with a rifle and a grenade, a nurse with a first-aid box, a student who traded his books for a rifle. |"
  "pin=_{unveiled:%Y%m%d}.arts.ductf.com"
  ```
- **Key Finding for Q0:**
  - Stamp value = `jamdani-yj9y7`

### 3. Historical OSINT & DNS - Slip 2
- The sculpture described:
  - Located at the Arts faculty (Kala Bhaban), University of Dhaka where it meets the road.
  - Three figures: a farmer with rifle/grenade, a nurse with first-aid box, a student with rifle.
  - Identification: **Aparajeyo Bangla** ("Undefeated Bengal").
  - Sculptor: **Syed Abdullah Khalid**.
  - Unveiling / Inauguration date: **December 16, 1979** (Victory Day).
- Pin format: `_{unveiled:%Y%m%d}.arts.ductf.com` -> `_19791216.arts.ductf.com`.
- Querying TXT records:
  ```bash
  dig -t txt _19791216.arts.ductf.com +short
  ```
- Output:
  ```text
  "ductf26 arts-dispatch | slip 2 of 3 | the card is issued |"
  "The hands that cast the three were honoured for the language martyrs' day in their last spring, and were stilled before that year's monsoon came. |"
  "pin=_{the night they were stilled:%Y%m%d}.sculptor.arts.ductf.com"
  ```

### 4. Sculptor OSINT & DNS - Slip 3
- Syed Abdullah Khalid was awarded the Ekushey Padak (Language Martyrs' Day honour) in spring 2017.
- Date of death ("the night they were stilled"): **May 20, 2017** at BIRDEM Hospital, Dhaka.
- Pin format: `_{the night they were stilled:%Y%m%d}.sculptor.arts.ductf.com` -> `_20170520.sculptor.arts.ductf.com`.
- Querying TXT records:
  ```bash
  dig -t txt _20170520.sculptor.arts.ductf.com +short
  ```
- Output:
  ```text
  "ductf26 arts-dispatch | slip 3 of 3 | dispatch=krishnachura-4wdsx |"
  "card no. = the days the three had stood guard while their maker lived: from the morning of the unveiling to the night he died."
  ```
- **Key Finding for Q2:**
  - Dispatch code = `krishnachura-4wdsx`

### 5. Mural Name (Q1)
- "The hands behind the figures also made a large mural for the national broadcaster's Rampura building. What is the mural called?"
- National broadcaster's Rampura building: Bangladesh Television (BTV) Center in Rampura, Dhaka.
- 447 sq ft relief mural created by Syed Abdullah Khalid: **Abahaman Bangla**.
- **Key Finding for Q1:**
  - Mural name = `Abahaman Bangla`

### 6. Card Number Calculation (Q3)
- Clue: *"the days the three had stood guard while their maker lived: from the morning of the unveiling to the night he died."*
- Unveiling: December 16, 1979
- Death: May 20, 2017
- Python calculation:
  ```python
  from datetime import date
  (date(2017, 5, 20) - date(1979, 12, 16)).days # 13670
  ```
- **Key Finding for Q3:**
  - Card number = `13670`

## Final Answer Verification & Flag
Submitting all 4 answers via `POST /submit`:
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
Response:
```json
{
  "correct": 4,
  "total": 4,
  "flag": "DUCTF{7hre3_uNVanqui5Hed_FigUR3s_keP7_7he_d1sp4tCH}"
}
```

Flag recovered: `DUCTF{7hre3_uNVanqui5Hed_FigUR3s_keP7_7he_d1sp4tCH}`
*(Flag will not be submitted to the scoreboard per rule 3 of solve.md)*

