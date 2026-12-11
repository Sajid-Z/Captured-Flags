===============================================================================
DUCTF 2026 - The Reading Circle's Filing Writeup
Category: OSINT
Points: 500
Author: ductf
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
Between two second-hand chemistry books at a Nilkhet stall: a string-tied bundle
of cyclostyled notes, signed only "the Amtala Reading Circle".

The circle never printed its trail. It filed every page in a ledger anyone can
query and nobody can browse, beneath the day's own name in our zone, each page led
by a low line, and always under whatever the last page made you find.

Page one waits under the number the free map gives the monument that rose where
the bullets of 8 Falgun 1358 fell. Raised, broken, raised again. The one, not any
of the thousand that copied it.

Some pages are wrong turns. The circle meant them to be.

They filed everything and told no one, like a senior bhai who finished honours in year seven.

FILES PROVIDED:
--------------
- None (Live Web Service & DNS records under ekushey.ductf.com)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE & CHALLENGE STRUCTURE

   Navigating to the challenge instance at https://ekushey-874f5648d20c.inst.mock.ductf.com
   displays an answer desk form titled "The Ekushey Trail desk" with five input fields:
   - q1: The number of the box that page one sends you to.
   - q2: The card code that page two sends you to.
   - q3: The spelling that page three sends you to.
   - q4: The circle's seal.
   - q5: The circle's countersign.

   The briefing explains that the trail is filed in public DNS TXT records under
   `ekushey.ductf.com`, where every name begins with an underscore (`_`). Each page
   provides a riddle leading to what needs to be discovered next, and subsequent pages
   are filed under the discovered values or subdomains.

2. PAGE 1: THE MONUMENT OF 8 FALGUN 1358

   The clue specifies:
   "Page one waits under the number the free map gives the monument that rose where
   the bullets of 8 Falgun 1358 fell. Raised, broken, raised again. The one, not any
   of the thousand that copied it."

   - 8 Falgun 1358 in the Bengali calendar corresponds to 21 February 1952, the day
     police opened fire on Language Movement demonstrators near Dhaka Medical College.
   - The monument erected where the bullets fell is the Central Shaheed Minar (Dhaka).
   - "The free map" refers to OpenStreetMap (OSM).
   - Looking up Central Shaheed Minar on OpenStreetMap yields node ID 401826555.

   Querying the TXT record for `_401826555.ekushey.ductf.com`:
   $ dig +short txt _401826555.ekushey.ductf.com
   Output:
   "ekushey/1. Before anyone wrote my name in Bangla, a stranger set me down on the free map. That first touch arrived in a numbered box. [file: the box number]"

3. PAGE 2: THE NUMBERED BOX / OSM CHANGESET (Q1)

   Page one states:
   "Before anyone wrote my name in Bangla, a stranger set me down on the free map. That first touch arrived in a numbered box. [file: the box number]"

   - In OpenStreetMap, contributions and edits are grouped into numbered changesets ("boxes").
   - Inspecting the revision history of node 401826555 via the OSM API:
     https://www.openstreetmap.org/api/0.6/node/401826555/history
   - Version 1 was committed on 2009-05-16 by user `syedmahm` in changeset `1211154`.
   - The changeset ID is 1211154.

   Querying the TXT record for `_1211154.ekushey.ductf.com`:
   $ dig +short txt _1211154.ekushey.ductf.com
   Output:
   "ekushey/2. My point keeps a twin in the library of facts, and the twin names the hand that drew me. Across the ocean a great library keeps a card for that hand. [file: the card code]"

   Answer for q1: 1211154

4. PAGE 3: THE LIBRARY CARD CODE (Q2)

   Page two states:
   "My point keeps a twin in the library of facts, and the twin names the hand that drew me. Across the ocean a great library keeps a card for that hand. [file: the card code]"

   - "Twin in the library of facts" refers to the Wikidata item for Shaheed Minar (`Q2425991`).
   - Wikidata item `Q2425991` lists the architect / designer (P84) as Hamidur Rahman (`Q3348096`).
   - "Across the ocean a great library" refers to the Library of Congress (LOC).
   - In Wikidata entity `Q3348096`, the Library of Congress authority ID (P244) is `n84103518`.

   Querying the TXT record for `_n84103518.ekushey.ductf.com`:
   $ dig +short txt _n84103518.ekushey.ductf.com
   Output:
   "ekushey/3. Read the heading on the card the way the drawer spells him, not the way the papers do. Drop the marks. [file: surname-givenname, under this page]"

   Answer for q2: n84103518

5. PAGE 4: THE CARD HEADING & CIRCLE'S SEAL (Q3 & Q4)

   Page three states:
   "Read the heading on the card the way the drawer spells him, not the way the papers do. Drop the marks. [file: surname-givenname, under this page]"

   - Retrieving the Library of Congress authority record for `n84103518` at
     https://id.loc.gov/authorities/names/n84103518.json shows the authoritative label:
     "Rahamāna, Hāmidura, 1928-1988".
   - Dropping diacritics and marks gives: Rahamana, Hamidura.
   - Following the format specification `[file: surname-givenname, under this page]`,
     the subdomain string is `rahamana-hamidura`.

   Querying the TXT record for `_rahamana-hamidura._n84103518.ekushey.ductf.com`:
   $ dig +short txt _rahamana-hamidura._n84103518.ekushey.ductf.com
   Output:
   "ekushey/4. seal=amtala-ec36c8044dbb. What seals this page also opens the last one."

   Answer for q3: rahamana-hamidura
   Answer for q4: amtala-ec36c8044dbb

6. PAGE 5: THE CIRCLE'S COUNTERSIGN (Q5)

   Page four states:
   "What seals this page also opens the last one."

   - The seal `amtala-ec36c8044dbb` is used directly as the domain prefix.

   Querying the TXT record for `_amtala-ec36c8044dbb.ekushey.ductf.com`:
   $ dig +short txt _amtala-ec36c8044dbb.ekushey.ductf.com
   Output:
   "ekushey/5. countersign=barefoot-c4a52ea3ac03. The circle disbands. Bring the clerk everything you found."

   Answer for q5: barefoot-c4a52ea3ac03

7. FORM SUBMISSION & FLAG EXTRACTION

   Submitting all five recovered fields via HTTP POST to the desk endpoint:
   - q1: 1211154
   - q2: n84103518
   - q3: rahamana-hamidura
   - q4: amtala-ec36c8044dbb
   - q5: barefoot-c4a52ea3ac03

   $ curl -s -X POST "https://ekushey-874f5648d20c.inst.mock.ductf.com/" \
       -d "q1=1211154&q2=n84103518&q3=rahamana-hamidura&q4=amtala-ec36c8044dbb&q5=barefoot-c4a52ea3ac03"

   The server returns:
   <div class="verdict">Every page checks out. The circle's last word:<pre id="flag">DUCTF{eV3rY_P4g3_Wa5_fileD_unD3R_7he_1ast_aNsw3R}</pre></div>

TOOLS USED:
-----------
- dig (DNS TXT record reconnaissance)
- OpenStreetMap Overpass & REST API (node & changeset history retrieval)
- Wikidata REST API
- Library of Congress Linked Data Service (id.loc.gov)
- Python 3 (urllib & subprocess solver)

FLAG: DUCTF{eV3rY_P4g3_Wa5_fileD_unD3R_7he_1ast_aNsw3R}
