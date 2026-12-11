# Challenge Analysis: too strong

## Challenge Information
- **Name:** too strong
- **Category:** OSINT
- **Author:** @sh
- **Points:** 500
- **Flag Format:** `ductf{s0me_t3xt}`
- **Description:**
  > One of the best moments in a prestigious competition. I would love to see their reaction

## Provided Files
- `files/image.png`: A 65x44 PNG image depicting a green cell from a competitive programming contest scoreboard:
  - Top number: `33`
  - Bottom text: `1 try`
  - Green background indicates a problem was accepted on the 1st try at minute 33 (or similar ICPC/DOMjudge scoring convention).

## Findings & Progression

### 1. Image Identification
- File: `files/image.png` (65x44 RGBA PNG, created with `gnome-screenshot` on Oct 15, 2026).
- Visual: A single cell from a competitive programming contest scoreboard.
  - Background color: `#1daa1d` (standard DOMjudge green for Accepted problem).
  - Top text: `33` (Time of problem solution: minute 33 of the contest).
  - Bottom text: `1 try` (Solved on first attempt, 0 wrong submissions).
- Scoreboard software: **DOMjudge**.
  - In DOMjudge, accepted problems are styled with green background displaying `<time>` and `<number> try/tries`.

### 2. Challenge Clues & Context
- Title: `too strong`
- Author: `@sh` (Ayon Shahrier, member of `DU_NotStrongEnough` from University of Dhaka!)
- Points: 500
- Description: `One of the best moments in a prestigious competition. I would love to see their reaction`
- Flag format: `ductf{s0me_t3xt}`

### 3. Major Breakthrough: 46th ICPC World Finals (Year 2022)
- Polling all years (2022, 2023, 2024, 2025) of `https://news.icpc.global/reactions/` for minute 33, 1 try solves revealed the true target:
  - **Contest:** **46th ICPC World Finals (Year 2022 / Luxor)**
  - **Run ID:** `361`
  - **Team ID:** `46111`
  - **Team Name:** **`DU_NotStrongEnough`** (University of Dhaka, Bangladesh!)
  - **Team Members:** Ayman Rasheed, Jubayer Rahman Nirjhor, Ayon Shahrier (`@sh`).
  - **Problem Solved:** Problem **T** (`carlsvacation`, *"Carl's Vacation"*)
  - **Contest Time:** `1987019` ms (~`00:33:07` -> minute 33, 1 try)
  - **Milestone:** **First to solve** Problem T (`isFirstToSolve: True`), causing the team to leap from **88th place to 18th place**!
  - **Title Origin:** The challenge is titled **`too strong`** as a play on their team name **`DU_NotStrongEnough`**!

### 4. Reaction Video Details
- Direct Video URL:
  `https://d1x79igug69x01.cloudfront.net/wf/2022/reactions/reaction-361.mp4`
- Portal Link:
  `https://news.icpc.global/reactions/2022/?runId=361`
- CloudFront Cache Verification:
  - Last-Modified: Tue, 01 Oct 2024
  - Cached hit by the first solver!
- Video Visuals:
  - Banner: `88th place | DU | T | DU_NotStrongEnough #UnivofDhaka | AC 00:33:07` -> shifts to 18th place!
  - Webcam: Ayman Rasheed, Ayon Shahrier, and Jubayer Rahman Nirjhor laughing and celebrating with hands on their heads/faces.
  - Screen: DOMjudge terminal showing:
    ```
    team46111@team46111:~/Desktop$ submit T.cpp
    Submission received: id = s361, time = 12:21:06
    Check https://domjudge/team/submission/361 for the result.
    ```
    Scoreboard row 18 for University of Dhaka with problem T accepted at minute 33 on 1 try (green square `33 / 1 try`, matching `files/image.png`).

### 5. Candidate Flags
Targeting `reaction-361` / `DU_NotStrongEnough`:
1. Direct URLs:
   - `ductf{https://d1x79igug69x01.cloudfront.net/wf/2022/reactions/reaction-361.mp4}`
   - `DUCTF{https://d1x79igug69x01.cloudfront.net/wf/2022/reactions/reaction-361.mp4}`
   - `ductf{https://news.icpc.global/reactions/2022/?runId=361}`
   - `DUCTF{https://news.icpc.global/reactions/2022/?runId=361}`
2. Reaction ID / File:
   - `ductf{reaction-361.mp4}`
   - `DUCTF{reaction-361.mp4}`
   - `ductf{reaction-361}`
   - `DUCTF{reaction-361}`
   - `ductf{reaction_361}`
   - `DUCTF{reaction_361}`
   - `ductf{361}`
   - `DUCTF{361}`
3. Team / Event Details:
   - `ductf{DU_NotStrongEnough}`
   - `DUCTF{DU_NotStrongEnough}`
   - `ductf{du_notstrongenough}`
   - `DUCTF{du_notstrongenough}`
   - `ductf{not_strong_enough}`
   - `DUCTF{not_strong_enough}`
   - `ductf{DU_NotStrongEnough_Carls_Vacation}`
   - `DUCTF{DU_NotStrongEnough_Carls_Vacation}`
   - `ductf{DU_NotStrongEnough_T}`
   - `DUCTF{DU_NotStrongEnough_T}`




