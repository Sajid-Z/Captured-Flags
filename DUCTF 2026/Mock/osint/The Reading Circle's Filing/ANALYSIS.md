# Challenge Analysis: The Reading Circle's Filing

## 1. Challenge Overview
- **Category:** OSINT
- **Target URL:** `https://ekushey-874f5648d20c.inst.mock.ductf.com`
- **DNS Zone:** `ekushey.ductf.com`
- **Description:**
  > Between two second-hand chemistry books at a Nilkhet stall: a string-tied bundle
  > of cyclostyled notes, signed only "the Amtala Reading Circle".
  >
  > The circle never printed its trail. It filed every page in a ledger anyone can
  > query and nobody can browse, beneath the day's own name in our zone, each page led
  > by a low line, and always under whatever the last page made you find.
  >
  > Page one waits under the number the free map gives the monument that rose where
  > the bullets of 8 Falgun 1358 fell. Raised, broken, raised again. The one, not any
  > of the thousand that copied it.
  >
  > Some pages are wrong turns. The circle meant them to be.
  >
  > They filed everything and told no one, like a senior bhai who finished honours in year seven.

## 2. Web Form Questions
1. `q1`: The number of the box that page one sends you to.
2. `q2`: The card code that page two sends you to.
3. `q3`: The spelling that page three sends you to.
4. `q4`: The circle's seal.
5. `q5`: The circle's countersign.

## 3. Investigation & Step-by-Step Findings

### Step 1: Identifying Page One (The Free Map Monument)
- Clue: "the monument that rose where the bullets of 8 Falgun 1358 fell. Raised, broken, raised again. The one, not any of the thousand that copied it."
- Background:
  - 8 Falgun 1358 (BS) corresponds to 21 February 1952 (Language Movement killings in Dhaka).
  - The monument is the **Central Shaheed Minar** in Dhaka.
  - "the free map": OpenStreetMap (OSM).
- OSM Lookup:
  - Query Nominatim for Central Shaheed Minar.
  - Found Node ID: `401826555`.
- DNS Query:
  ```bash
  dig +short txt _401826555.ekushey.ductf.com
  ```
- Result:
  `"ekushey/1. Before anyone wrote my name in Bangla, a stranger set me down on the free map. That first touch arrived in a numbered box. [file: the box number]"`

### Step 2: Page 2 Discovery (The Numbered Box)
- Clue: "Before anyone wrote my name in Bangla, a stranger set me down on the free map. That first touch arrived in a numbered box. [file: the box number]"
- In OpenStreetMap, edits/additions are grouped into numbered changesets ("boxes").
- Looking at the history of Node 401826555 via OSM API (`https://www.openstreetmap.org/api/0.6/node/401826555/history`):
  - Version 1 was created by user `syedmahm` in changeset `1211154` on 2009-05-16.
  - Changeset ID: `1211154`.
- **Answer for q1:** `1211154`.
- DNS Query:
  ```bash
  dig +short txt _1211154.ekushey.ductf.com
  ```
- Result:
  `"ekushey/2. My point keeps a twin in the library of facts, and the twin names the hand that drew me. Across the ocean a great library keeps a card for that hand. [file: the card code]"`

### Step 3: Page 3 Discovery (The Card Code)
- Clue: "My point keeps a twin in the library of facts, and the twin names the hand that drew me. Across the ocean a great library keeps a card for that hand. [file: the card code]"
- "library of facts": Wikidata.
- Shaheed Minar Wikidata entity: `Q2425991`.
- Architect / Designer (`P84`): `Q3348096` (**Hamidur Rahman**).
- "Across the ocean a great library keeps a card for that hand":
  - Library of Congress (LOC).
  - Wikidata property `P244` (Library of Congress authority ID): `n84103518`.
- **Answer for q2:** `n84103518`.
- DNS Query:
  ```bash
  dig +short txt _n84103518.ekushey.ductf.com
  ```
- Result:
  `"ekushey/3. Read the heading on the card the way the drawer spells him, not the way the papers do. Drop the marks. [file: surname-givenname, under this page]"`

### Step 4: Page 4 Discovery (Heading Spelling & The Seal)
- Clue: "Read the heading on the card the way the drawer spells him, not the way the papers do. Drop the marks. [file: surname-givenname, under this page]"
- Examining the Library of Congress authority record for `n84103518`:
  - `prefLabel`: `"Rahamāna, Hāmidura, 1928-1988"`
  - Dropping diacritics / marks: `Rahamana, Hamidura`.
  - Format `surname-givenname`: `rahamana-hamidura`.
- **Answer for q3:** `rahamana-hamidura`.
- DNS Query under `_n84103518.ekushey.ductf.com`:
  ```bash
  dig +short txt _rahamana-hamidura._n84103518.ekushey.ductf.com
  ```
- Result:
  `"ekushey/4. seal=amtala-ec36c8044dbb. What seals this page also opens the last one."`
- **Answer for q4:** `amtala-ec36c8044dbb`.

### Step 5: Page 5 Discovery (The Countersign)
- Clue: "What seals this page also opens the last one."
- DNS Query:
  ```bash
  dig +short txt _amtala-ec36c8044dbb.ekushey.ductf.com
  ```
- Result:
  `"ekushey/5. countersign=barefoot-c4a52ea3ac03. The circle disbands. Bring the clerk everything you found."`
- **Answer for q5:** `barefoot-c4a52ea3ac03`.

## 4. Final Submission & Flag Recovery
- Form Answers:
  - `q1`: `1211154`
  - `q2`: `n84103518`
  - `q3`: `rahamana-hamidura`
  - `q4`: `amtala-ec36c8044dbb`
  - `q5`: `barefoot-c4a52ea3ac03`

- Web Verification:
  ```bash
  curl -s -X POST "https://ekushey-874f5648d20c.inst.mock.ductf.com/" \
    -d "q1=1211154&q2=n84103518&q3=rahamana-hamidura&q4=amtala-ec36c8044dbb&q5=barefoot-c4a52ea3ac03"
  ```
- Server Verdict:
  ```html
  <div class="verdict">Every page checks out. The circle's last word:<pre id="flag">DUCTF{eV3rY_P4g3_Wa5_fileD_unD3R_7he_1ast_aNsw3R}</pre></div>
  ```

**Recovered Flag:**
`DUCTF{eV3rY_P4g3_Wa5_fileD_unD3R_7he_1ast_aNsw3R}`

