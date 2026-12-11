# Dead Air — Analysis

- **Category:** misc
- **Author:** Tauseef
- **Points:** 500
- **Solves:** 0
- **Flag Format:** `DUCTF{...}`
- **Artifacts:** `desc.txt`, `files/dead-air.zip`

---

## 1. Problem Statement (`desc.txt`)
- Description: "An old receiver still catches something between the stations. Some transmissions leave more behind than static."
- Attached Files: `dead-air.zip` (27,558,977 bytes)
- Initial hypothesis: Audio or SDR / radio signal processing, spectrogram, SSTV, Morse, digital modes, or static analysis of embedded audio / RF capture.

---

## 2. Evidence & Inspection
- Download completed: `dead-air.zip` (27.5 MB) containing `dead-air.apk`.
- Decompiled APK via `jadx`.
- Package: `org.dead.air`
- Key findings in `MainActivity.kt`:
  - 3 audio tracks stored as `.dat` files in `assets/reels/`:
    1. `41a7.dat`: "01 / Station ident" (stereo 16-bit PCM 22050Hz, 15.27s)
    2. `86c2.dat`: "02 / Maintenance log" (stereo 16-bit PCM 22050Hz, 18.55s)
    3. `b019.dat`: "03 / Weather at the boundary" (stereo 16-bit PCM 22050Hz, 44.00s, 970200 samples)
  - Selected track by default in `MainActivity`: index 2 (`b019.dat`, "03 / Weather at the boundary").
  - On-screen Engineer's Note:
    > "Two witnesses. The same storm. Their disagreement is what matters."
  - Cassette tape text: "SIDE B / STEREO"
  - 1100 classes `ArchiveUnit0001` to `ArchiveUnit1100` each containing 160 dummy methods `route000`..`route159` (classes2.dex to classes6.dex), completely unreferenced in `MainActivity`.

---

## 3. Audio Analysis Plan & Execution
- Audio files analyzed:
  - `41a7.dat`: Left and Right are 100% identical. Spoken audio (Station ident).
  - `86c2.dat`: Left and Right are 100% identical. Spoken audio (Maintenance log).
  - `b019.dat`: Stereo differences present (610,575 non-zero differences out of 970,200 samples).
- Stereo difference extraction:
  - Extracted `diff = left - right` into `diff_amplified.wav`.
  - Spectrogram analysis of `diff` revealed high-frequency tone matrix (7 rows spaced by 360 Hz: 7240, 7600, 7960, 8320, 8680, 9040, 9400 Hz) between 2.5s and 10.7s.
  - High-resolution reconstruction of glyphs:
    - Char 1: `F`
    - Char 2: `D`
    - Char 3: `0` (slashed zero `Ø`)
    - Char 4: `3`
    - Char 5: `4`
    - Char 6: `D` (the initially ambiguous glyph was corrected)
    - Char 7: `7`
    - Char 8: `7`
    - Identified sequence: `FD034D77`
- In addition to the spectrogram glyphs, `diff` contains lower-frequency speech formants throughout the 44 seconds.
- Automated speech recognition (Whisper) running to transcribe all 3 tracks + the difference channel.

## 4. Speech Transcription (confirmed)
- The two reference reels contain normal station-identification and maintenance narration. The maintenance log explicitly repeats the engineer's stereo-channel hint.
- The third reel's ordinary narration says to keep both channels connected and offers no flag body.
- Whisper transcription of the amplified `left - right` channel reveals the hidden instructions: “This is the missing transmission. Write in lowercase. Two. Underscore. Ears. Underscore. One. Underscore. Secret. Underscore. Finish with the eight characters drawn above the hiss. Wrap the body in the usual competition prefix and curly braces.” It repeats the components later.
- Thus the flag body begins with the spoken words `two_ears_one_secret_`, followed by eight lowercase glyphs encoded in the high-frequency spectrogram. The eight glyphs read `FD034D77` (the sixth is **D**, not zero); the hidden speech requires lowercase, giving `fd034d77`.

## 5. Candidate Correction
- Initial candidate `DUCTF{2_ears_1_secret_fd034d77}` was reported wrong by the user. It incorrectly substituted digits for the explicitly spoken words “two” and “one.”
- Re-ran transcription with Whisper base, which again renders the instruction as “write in lowercase, two, underscore, ears, underscore, one, underscore, secret, underscore.”
- Revised candidate: `DUCTF{two_ears_one_secret_fd034d77}`.
- User confirmed `DUCTF{two_ears_one_secret_fd034d77}` is accepted. The final writeup is `Dead_Air.md` in this challenge directory.


