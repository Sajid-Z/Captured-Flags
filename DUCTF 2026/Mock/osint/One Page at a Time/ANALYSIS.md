# Challenge Analysis: One Page at a Time

## 1. Challenge Overview
- **Category:** OSINT
- **Target URL:** `https://padma-43cabc3e82c2.inst.mock.ductf.com`
- **Description:**
  > The Padma Ledger Office audits the nation's great works one page at a time. Every
  > page is filed beneath the river's name in our zone, each led by a low line, and
  > always under whatever the last page made you find.
  >
  > Page one waits under the number the free map gives the fourteenth stop of the
  > city's first elevated line, counted south from its northern end. The stop itself,
  > not the building drawn around it.
  >
  > The ledger runs from the campus to the river and back through the papers. Some
  > pages are wrong turns, filed on purpose.
  >
  > The office is slow the way the shuttle is slow: eventually, and with complaint.

## 2. Web Form Questions
1. `q1`: The number page one is filed under.
2. `q2`: The day that page one sends you to (any unambiguous format).
3. `q3`: The two numbers that page two sends you to.
4. `q4`: The ledger's seal.
5. `q5`: The ledger's countersign.

## 3. Findings & Trail of Pages

### Page 1 (q1)
- Clue: "fourteenth stop of the city's first elevated line, counted south from its northern end. The stop itself, not the building drawn around it."
  - City's first elevated line: Dhaka Metro Rail (MRT Line 6).
  - 14th stop: Dhaka University Metro Station.
  - OpenStreetMap node ID for stop: `10294553569` (the building is way `1125773732`).
- Query: `dig +short txt _10294553569.padma.ductf.com`
- Content:
  `"padma/1. My point keeps a twin in the library of facts, and the twin remembers the day my doors first opened to riders. [file: yyyymmdd]"`
- **Result for q1:** `10294553569`

### Page 2 (q2)
- Clue: "My point keeps a twin in the library of facts, and the twin remembers the day my doors first opened to riders. [file: yyyymmdd]"
  - Library of facts: Wikidata (`Q118235254`).
  - Date doors first opened to riders (`P1619`): `2023-12-13`.
  - Format: `20231213`.
- Query: `dig +short txt _20231213.padma.ductf.com`
- Content:
  `"padma/2. Three years and three days before those doors opened, the river crossing became whole as its last steel span settled. Which two piers took it? [file: low-high, under this page]"`
- **Result for q2:** `2023-12-13` (or `20231213` / `December 13, 2023`).

### Page 3 Investigation (q3 & q4)
- Clue: "Three years and three days before those doors opened, the river crossing became whole as its last steel span settled. Which two piers took it? [file: low-high, under this page]"
  - 3 years and 3 days before 2023-12-13: `2020-12-10`!
  - Event: On December 10, 2020, the 41st (final) span of the Padma Bridge was installed between piers 12 and 13.
  - Low-high: `12-13`.
- Query: `dig +short txt _12-13._20231213.padma.ductf.com`
- Content:
  `"padma/3. seal=krishnachura-210bc70d3b81. What seals this page also opens the last one."`
- **Result for q3:** `12-13` (or `12, 13`)
- **Result for q4:** `krishnachura-210bc70d3b81`

### Page 4 Investigation (q5)
- Clue: "What seals this page also opens the last one."
- Query: `dig +short txt _krishnachura-210bc70d3b81.padma.ductf.com`
- Content:
  `"padma/4. countersign=ilish-e072c4bb4cd2. The ledger closes. Bring the clerk everything you found."`
- **Result for q5:** `ilish-e072c4bb4cd2`

## 4. Candidate Answers Summary
- `q1`: `10294553569`
- `q2`: `2023-12-13`
- `q3`: `12-13`
- `q4`: `krishnachura-210bc70d3b81`
- `q5`: `ilish-e072c4bb4cd2`

## 5. Verification & Flag Recovery
Submitted POST request to `https://padma-43cabc3e82c2.inst.mock.ductf.com/`:
```bash
curl -s -X POST "https://padma-43cabc3e82c2.inst.mock.ductf.com/" \
  -d "q1=10294553569&q2=2023-12-13&q3=12-13&q4=krishnachura-210bc70d3b81&q5=ilish-e072c4bb4cd2"
```

Response:
```html
<div class="verdict">The ledger balances. Your receipt:<pre id="flag">DUCTF{the_1eDg3R_Ba1aNC3s_FRoM_tH3_r1veR_to_7h3_caMPus}</pre></div>
```

**Recovered Flag:**
`DUCTF{the_1eDg3R_Ba1aNC3s_FRoM_tH3_r1veR_to_7h3_caMPus}`



