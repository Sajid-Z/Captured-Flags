# Challenge Analysis: Face-Down in Nilkhet

## Problem Overview
- **Category:** Forensics
- **Description:** A phone was found face-down between book stacks in Nilkhet (Dhaka) the same week an exam paper walked out of a locked cabinet.
- **Narrative Clues:**
  1. "where it was"
  2. "what it read"
  3. "a message someone tried very hard to take back"
- **Artifact:** `forensics_face-down-in-nilkhet.zip` containing `witness-ios-dump.tar.gz`.

## Extracted Structure
1. `data/Library/Safari/History.db` -> Safari browsing history
2. `data/Containers/Data/Application/A87E7BD0-3E22-403C-9D5C-546D7CFECF8B/` (`com.ductf.adda` messaging app)
   - `Library/Preferences/com.ductf.adda.plist`
   - `Documents/adda.sqlite`
3. `data/Media/DCIM/100APPLE/` -> Photos IMG_0001 to IMG_0009
4. `data/Media/PhotoData/Photos.sqlite` (+ wal, shm) -> Photos database with location/metadata

## Analysis & Key Findings

### 1. Clue 1: "where it was" (Location & Photos Evidence)
- The owner claimed they were nowhere near campus that day.
- In `Media/PhotoData/Photos.sqlite` and `Media/DCIM/100APPLE/`:
  - Default simulator images: Assets 1 to 6 (`IMG_0001.JPG` through `IMG_0006.HEIC`).
  - Added suspect images (AppleDouble xattr original filenames in `ZADDITIONALASSETATTRIBUTES`):
    - **Asset 8 (`IMG_0008.JPG`, original `IMG_0431_curzon.jpg`)**:
      - Captured: `2026:10:20 16:45:12` (Asia/Dhaka)
      - GPS: `23°43'41.16" N, 90°24'10.08" E` (Lat: `23.7281`, Lon: `90.4028`)
      - Location: **Curzon Hall, University of Dhaka** (breaking the campus alibi).
    - **Asset 9 (`IMG_0009.JPG`, original `IMG_0447_shaheed.jpg`)**:
      - Captured: `2026:10:21 11:30:00` (Asia/Dhaka)
      - GPS: `23°43'39.36" N, 90°23'58.20" E` (Lat: `23.7276`, Lon: `90.3995`)
      - UserComment: `study-group meetup`
      - Location: **Central Shaheed Minar / DU Campus**.
    - **Asset 7 (`IMG_0007.JPG`, original `IMG_0452_nilkhet.jpg`)**:
      - Captured: `2026:10:21 18:05:33` (Asia/Dhaka)
      - GPS: `23°43'57.36" N, 90°23'15.36" E` (Lat: `23.7326`, Lon: `90.3876`)
      - UserComment: `receipt`
      - Location: **Nilkhet book market**.

### 2. Clue 2: "what it read" (Safari Browsing History)
- In `Library/Safari/History.db`:
  - Table `history_items` & `history_visits`:
    - URL: `https://du.ac.bd/`
    - Title: `Home :: Dhaka University`
    - Visit Timestamp: `814342153.659005` (Cocoa epoch: `2026-10-22 06:09:13 UTC` / `12:09:13 Asia/Dhaka`).

### 3. Clue 3: "a message someone tried very hard to take back" (Adda Messaging App)
- Container: `Containers/Data/Application/A87E7BD0-3E22-403C-9D5C-546D7CFECF8B/` (`com.ductf.adda`)
- File 1: `Library/Preferences/com.ductf.adda.plist`:
  - `AddaUserName`: `rumel.hasan`
  - `draftNote`: `exam material handoff - keep quiet`
  - `pendingDrop`: `WjJGMFpUMXVhV3hyYUdWMExUUTdjR2x1UFRjM016RTdjbVZtUFRWbE1qRmlPQT09`
    - Level 1 Base64: `Z2F0ZT1uaWxraGV0LTQ7cGluPTc3MzE7cmVmPTVlMjFiOA==`
    - Level 2 Base64: `gate=nilkhet-4;pin=7731;ref=5e21b8`
- File 2: `Documents/adda.sqlite`:
  - Schema: `CREATE TABLE messages(id INTEGER PRIMARY KEY, thread TEXT, sender TEXT, body TEXT, ts REAL);`
  - Active rows:
    - ID 1: CSE Final Batch | Rupa: `asche ki test er proshno ta? :p`
    - ID 2: CSE Final Batch | Rumel: `dekhi, ekta source peyechi`
    - ID 3: CSE Final Batch | Rupa: `cha khabi TSC te?`
    - ID 4: Nilkhet Drop | Shiblu: `pdf ta locker e rakhlam`
    - ID 6: Nilkhet Drop | Shiblu: `ok mucche felbo`
    - ID 7: Nilkhet Drop | Rumel: `done`
  - Missing ID 5 deleted!
  - Carved from unallocated freelist space at offset `0x1ea6`:
    - Thread: `Nilkhet Drop`
    - Sender: `Rumel`
    - Deleted Body: `paper confirmed. drop token adda-drop-a3f90c -- mujib er dokaner pashe, delete after reading`

## Answer Desk Verification (Instance: https://ioswitness-61b517113287.inst.mock.ductf.com)

The challenge uses a web verification instance titled **"DU Forensics Answer Desk"** asking five specific forensic questions based on the phone's artifacts:

1. **Question 1:** *"Three of its photos were taken around the university. Where was the earliest of them taken?"*
   - Earliest photo: Asset 8 (`IMG_0008.JPG`, original filename `IMG_0431_curzon.jpg`)
   - Taken: `2026-10-20 10:45:12` UTC at coordinates `23.7281, 90.4028`.
   - **Answer:** `Curzon Hall` (or `Curzon`)

2. **Question 2:** *"The camera put the phone at Nilkhet. When, to the second? (UTC, YYYY-MM-DD HH:MM:SS)"*
   - Nilkhet photo: Asset 7 (`IMG_0007.JPG`, original filename `IMG_0452_nilkhet.jpg`)
   - Cocoa Timestamp: `814277133` $\rightarrow$ Unix `1792584333`
   - **Answer:** `2026-10-21 12:05:33`

3. **Question 3:** *"One message in the 'Nilkhet Drop' conversation was taken back. When was it sent? (UTC, YYYY-MM-DD HH:MM:SS)"*
   - Deleted record 5 carved from `adda.sqlite` freelist/unallocated space.
   - Timestamp bytes: `48 136 123 248` $\rightarrow$ Cocoa integer `814251000` $\rightarrow$ Unix `1792558200`
   - **Answer:** `2026-10-21 04:50:00`

4. **Question 4:** *"A drop is still pending somewhere on the phone. What is its reference?"*
   - Decoded from `com.ductf.adda.plist` key `pendingDrop`:
     `WjJGMF...` $\rightarrow$ `gate=nilkhet-4;pin=7731;ref=5e21b8`
   - **Answer:** `5e21b8`

5. **Question 5:** *"How many seconds passed between that taken-back message and the moment the camera saw Nilkhet?"*
   - Nilkhet photo timestamp: `814277133`
   - Taken-back message timestamp: `814251000`
   - Difference: $814277133 - 814251000 = 26133$ seconds.
   - **Answer:** `26133`

### Solved Flag
```text
DUCTF{7h3_Rec0v3r3D_pH0ne_r3Members_eveRy_dele73D_m35sa63}
```




