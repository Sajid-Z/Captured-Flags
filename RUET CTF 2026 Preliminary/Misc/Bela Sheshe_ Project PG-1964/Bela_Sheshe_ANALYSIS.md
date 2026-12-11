# Bela Sheshe — Project PG-1964 Analysis

## Initial triage
- Read `desc.txt` and the provided emulator/datasheet from the archive.
- The attachments are `broadcast.gif` (48-frame static), `crt_still.png` (noisy perspective display), `padma_feed.wav` (14-second stereo PCM), and `talaimari_tape_dump.bin` (1,892,240 bytes).
- Emulator defines a 7x7 instruction grid, four physical rotations, two input bytes, and HALT/FAULT output. Datasheet specifies rev4 key = SHA256 of slash-joined grid rows, plus a 24-variable LWE system mod 12289 with 6-value periodicity; final_key hashes rev4_key and first six solution values.

## Key finding: GIF static contains metadata
- `broadcast.gif` has 48 frames. Averaging frame variation / computing pixel standard deviation suppresses the random static and reveals two overlaid lines.
- User verified the exact lines as `ROT+3 TAG: KAZLA9` and `ROT-2.5 KEY=TAG:P:0R7:B`. Treat them as intentional hints; the GIF comment itself remains a decoy.
- GIF comment directs to a Rickroll and labels it the wrong layer, so it is likely a decoy; do not follow the URL.

## Current work
- CRT still is a noisy yellow text display photographed in perspective; a yellow HSV mask and perspective warp make out multiple text rows, but they remain too degraded to transcribe.
- Tape dump has recurring 4-byte magic `a5 5a 19 64` with a 32-bit incrementing packet counter at +4; found 120 packet headers. Packet boundaries vary (~12–20 KB). The binary has near-maximum byte entropy, suggesting encrypted/compressed payload or noise.
- Audio spectrogram: right channel carries six clear 250–300 ms tones around 18 kHz (roughly 18.15, 18.30, 18.45, 18.30, 18.75, 18.60 kHz). With 150 Hz spacing above an 18 kHz baseline, the decoded symbols are tentatively `1,2,3,2,5,4`. This exactly matches the 6-value periodic secret dimension in the datasheet, but needs validation against the dump/LWE equations. There is also a ~1.2 kHz preamble and a broadband burst around 8–9 s.

## Remaining blocker
- The CRT still remains unreadable after perspective correction, yellow-channel extraction, blur/local-background subtraction and OCR. It contains seven rows of tiny noisy display text, but the characters have not been recovered reliably.
- The six-tone decode is only a hypothesis until validated against the packet dump. The LWE seed `rev4_key` depends on the missing seven grid rows, so computing the matrix/secret and final_key is currently blocked.
- No flag was submitted and no final phrase has been verified.
