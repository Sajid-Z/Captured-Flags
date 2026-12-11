===============================================================================
DUCTF 2026 - One Page at a Time Writeup
Category: OSINT
Points: 500
Author: ductf
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
The Padma Ledger Office audits the nation's great works one page at a time. Every
page is filed beneath the river's name in our zone, each led by a low line, and
always under whatever the last page made you find.

Page one waits under the number the free map gives the fourteenth stop of the
city's first elevated line, counted south from its northern end. The stop itself,
not the building drawn around it.

The ledger runs from the campus to the river and back through the papers. Some
pages are wrong turns, filed on purpose.

The office is slow the way the shuttle is slow: eventually, and with complaint.

FILES PROVIDED:
--------------
- None (Live Web Service & DNS records under padma.ductf.com)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE & CHALLENGE STRUCTURE

   Visiting the challenge instance at https://padma-43cabc3e82c2.inst.mock.ductf.com
   presents an audit desk form titled "The Padma Ledger desk" with five input fields:
   - q1: The number page one is filed under.
   - q2: The day that page one sends you to (any unambiguous format).
   - q3: The two numbers that page two sends you to.
   - q4: The ledger's seal.
   - q5: The ledger's countersign.

   The briefing explains that pages are stored as DNS TXT records under
   padma.ductf.com, with every name prepended with an underscore (`_`). Each page
   contains a riddle indicating what to locate next, and subsequent pages are filed
   under the discovered values.

2. PAGE 1: THE FOURTEENTH METRO STOP (Q1)

   The clue specifies:
   "the number the free map gives the fourteenth stop of the city's first elevated line,
   counted south from its northern end. The stop itself, not the building drawn around it."

   - The city is Dhaka, and its first elevated railway line is Dhaka Metro Rail (MRT Line 6).
   - Counting south from its northern terminus (Uttara North):
     1. Uttara North, 2. Uttara Center, 3. Uttara South, 4. Pallabi, 5. Mirpur 11,
     6. Mirpur 10, 7. Kazipara, 8. Shewrapara, 9. Agargaon, 10. Bijoy Sarani,
     11. Farmgate, 12. Karwan Bazar, 13. Shahbagh, 14. Dhaka University.
   - "Free map" refers to OpenStreetMap (OSM).
   - Examining OSM data for the Dhaka University station:
     - Station building way: ID 1125773732 (returns "that is the building drawn around the stop").
     - Station stop node: ID 10294553569.

   Querying the TXT record for `_10294553569.padma.ductf.com`:
   $ dig +short txt _10294553569.padma.ductf.com
   Output:
   "padma/1. My point keeps a twin in the library of facts, and the twin remembers the day my doors first opened to riders. [file: yyyymmdd]"

   Answer for q1: 10294553569

3. PAGE 2: OPENING DATE OF THE STATION (Q2)

   Page one's clue directs to the station's "twin in the library of facts" (Wikidata).
   - OSM node 10294553569 contains tag `wikidata: Q118235254`.
   - Wikidata item Q118235254 ("Dhaka University metro station") records the date
     of official opening (P1619) as 2023-12-13.
   - Following the format specification `[file: yyyymmdd]`, the target is 20231213.

   Querying the TXT record for `_20231213.padma.ductf.com`:
   $ dig +short txt _20231213.padma.ductf.com
   Output:
   "padma/2. Three years and three days before those doors opened, the river crossing became whole as its last steel span settled. Which two piers took it? [file: low-high, under this page]"

   Answer for q2: 2023-12-13

4. PAGE 3: PADMA BRIDGE PIERS & THE SEAL (Q3 & Q4)

   Page two's clue calculates to:
   - 3 years and 3 days prior to 2023-12-13: 2020-12-10.
   - On December 10, 2020, the 41st and final steel truss span of the Padma Multipurpose
     Bridge was installed, connecting Pier 12 and Pier 13.
   - The clue format indicates `[file: low-high, under this page]`, meaning a subdomain
     beneath the current page: `_12-13._20231213.padma.ductf.com`.

   Querying the TXT record for `_12-13._20231213.padma.ductf.com`:
   $ dig +short txt _12-13._20231213.padma.ductf.com
   Output:
   "padma/3. seal=krishnachura-210bc70d3b81. What seals this page also opens the last one."

   Answer for q3: 12-13
   Answer for q4: krishnachura-210bc70d3b81

5. PAGE 4: THE COUNTERSIGN (Q5)

   Page three indicates that the seal value opens the final page:
   - Querying `_krishnachura-210bc70d3b81.padma.ductf.com`:
   $ dig +short txt _krishnachura-210bc70d3b81.padma.ductf.com
   Output:
   "padma/4. countersign=ilish-e072c4bb4cd2. The ledger closes. Bring the clerk everything you found."

   Answer for q5: ilish-e072c4bb4cd2

6. SUBMITTING THE LEDGER & RECEIVING THE FLAG

   Submitting the five answers to the web form:
   - q1 = 10294553569
   - q2 = 2023-12-13
   - q3 = 12-13
   - q4 = krishnachura-210bc70d3b81
   - q5 = ilish-e072c4bb4cd2

   The desk responds with:
   <div class="verdict">The ledger balances. Your receipt:<pre id="flag">DUCTF{the_1eDg3R_Ba1aNC3s_FRoM_tH3_r1veR_to_7h3_caMPus}</pre></div>

TOOLS USED:
-----------
- OpenStreetMap Overpass & Elements API
- Wikidata API
- dig (bind9-dnsutils)
- Python 3 (automated query and submission script)

FLAG: DUCTF{the_1eDg3R_Ba1aNC3s_FRoM_tH3_r1veR_to_7h3_caMPus}
