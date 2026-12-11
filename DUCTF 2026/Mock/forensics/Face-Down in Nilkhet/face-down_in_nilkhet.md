===============================================================================
DUCTF 2026 Mock - Face-Down in Nilkhet Writeup
Category: Forensics
Points: 500
Author: ductf
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
A phone turned up face-down between the book stacks of Nilkhet, the same week an
exam paper walked out of a locked cabinet.

Its owner swears they were nowhere near campus that day. The phone remembers
otherwise: where it was, what it read, and a message someone tried very hard to
take back.

Make it testify.

Found between a pirated textbook and a 10-taka photocopy, still warm.

FILES PROVIDED:
---------------
- `forensics_face-down-in-nilkhet.zip`
  - `witness-ios-dump.tar.gz` (iOS forensic triage extraction)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   Extracting `witness-ios-dump.tar.gz` revealed an iOS triage directory containing:
   - `data/Library/Safari/History.db`: Safari browser history database.
   - `data/Media/PhotoData/Photos.sqlite`: CoreData database for the Photos library.
   - `data/Media/DCIM/100APPLE/`: Photos directory (`IMG_0001.JPG` to `IMG_0009.JPG`).
   - `data/Containers/Data/Application/A87E7BD0-3E22-403C-9D5C-546D7CFECF8B/`: Container for `com.ductf.adda`:
     - `Library/Preferences/com.ductf.adda.plist`
     - `Documents/adda.sqlite`

   The challenge is paired with an interactive verification service ("DU Forensics Answer Desk") that demands five precise answers derived from the phone's artifacts before issuing the flag.

2. CLUE 1: "WHERE IT WAS" (PHOTOS & GEOLOCATION)

   Querying `ZASSET` and `ZADDITIONALASSETATTRIBUTES` in `Photos.sqlite` for recent captures:
   ```sql
   SELECT a.Z_PK, a.ZFILENAME, attr.ZORIGINALFILENAME, a.ZDATECREATED,
          datetime(a.ZDATECREATED + 978307200, 'unixepoch') AS utc_time,
          a.ZLATITUDE, a.ZLONGITUDE
   FROM ZASSET a
   JOIN ZADDITIONALASSETATTRIBUTES attr ON a.Z_PK = attr.ZASSET
   WHERE a.Z_PK IN (7, 8, 9)
   ORDER BY a.ZDATECREATED ASC;
   ```

   Results:
   - Asset 8 (`IMG_0008.JPG`, original `IMG_0431_curzon.jpg`):
     - Timestamp: `2026-10-20 10:45:12` UTC (16:45:12 Asia/Dhaka)
     - Coordinates: `23°43'41.16" N, 90°24'10.08" E` (`23.7281, 90.4028`) -> **Curzon Hall, University of Dhaka**.
     - This is the earliest photo taken around campus, directly refuting the owner's alibi.
   - Asset 9 (`IMG_0009.JPG`, original `IMG_0447_shaheed.jpg`):
     - Timestamp: `2026-10-21 05:30:00` UTC at Central Shaheed Minar (`23.7276, 90.3995`).
   - Asset 7 (`IMG_0007.JPG`, original `IMG_0452_nilkhet.jpg`):
     - Timestamp: `2026-10-21 12:05:33` UTC (18:05:33 Asia/Dhaka)
     - Coordinates: `23°43'57.36" N, 90°23'15.36" E` (`23.7326, 90.3876`) -> Nilkhet book market.

3. CLUE 2: "WHAT IT READ" (SAFARI HISTORY)

   Inspecting `data/Library/Safari/History.db`:
   ```sql
   SELECT items.url, visits.title, datetime(visits.visit_time + 978307200, 'unixepoch')
   FROM history_items items
   JOIN history_visits visits ON items.id = visits.history_item;
   ```
   - Target URL: `https://du.ac.bd/`
   - Page Title: `Home :: Dhaka University`
   - Visit time: `2026-10-22 06:09:13` UTC.

4. CLUE 3: "A MESSAGE SOMEONE TRIED VERY HARD TO TAKE BACK" (ADDA APP)

   Opening `data/Containers/Data/Application/.../Documents/adda.sqlite`:
   - Active messages table:
     - ID 1..4, 6..7 were present in the live table.
     - Message ID 5 was missing (deleted by Shiblu: `"ok mucche felbo"`).
   
   Scanning SQLite unallocated / freelist pages in `adda.sqlite` carved the deleted message at offset `0x1ea6`:
   - Text: `paper confirmed. drop token adda-drop-a3f90c -- mujib er dokaner pashe, delete after reading`
   - Thread: `Nilkhet Drop` | Sender: `Rumel`
   - Parsed serialized timestamp: `0x30887bf8` (814251000 Cocoa seconds) -> `2026-10-21 04:50:00` UTC.

5. PENDING DROP PARAMETERS

   Parsing `data/Containers/Data/Application/.../Library/Preferences/com.ductf.adda.plist`:
   - `AddaUserName`: `rumel.hasan`
   - `draftNote`: `exam material handoff - keep quiet`
   - `pendingDrop`: `WjJGMFpUMXVhV3hyYUdWMExUUTdjR2x1UFRjM016RTdjbVZtUFRWbE1qRmlPQT09`
   
   Decoding nested Base64:
   ```
   Base64 Layer 1 -> Z2F0ZT1uaWxraGV0LTQ7cGluPTc3MzE7cmVmPTVlMjFiOA==
   Base64 Layer 2 -> gate=nilkhet-4;pin=7731;ref=5e21b8
   ```
   - Reference: `5e21b8`

6. ANSWERING THE VERIFICATION DESK

   Submitting all 5 questions to the DU Forensics Answer Desk instance:
   - Question 1 (Earliest photo around university): `Curzon Hall`
   - Question 2 (Nilkhet camera timestamp in UTC): `2026-10-21 12:05:33`
   - Question 3 (Taken-back message timestamp in UTC): `2026-10-21 04:50:00`
   - Question 4 (Pending drop reference): `5e21b8`
   - Question 5 (Seconds between deleted message and Nilkhet photo):
     $$814277133 - 814251000 = 26133$$

   The service validates all 5 answers and releases the flag.

TOOLS USED:
-----------
- Python 3 (sqlite3, plistlib, struct, urllib)
- exiftool / strings
- tar / gzip / unzip

FLAG: DUCTF{7h3_Rec0v3r3D_pH0ne_r3Members_eveRy_dele73D_m35sa63}
===============================================================================

