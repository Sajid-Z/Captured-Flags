# Glitched Screen — Analysis

## Challenge prompt
“My terminal froze and dumped this weird glitched image right before asking for an 8-digit PIN.” Flag format: `RUETCTF{...}`.

## Initial observations
- Attachment: `files/glitched.png`, PNG, 320×182, RGB, 8-bit channels.
- The visible image contains repeated horizontal bands of multicolored vertical strokes; no text is immediately legible.
- The image is only 5,765 bytes, so it may encode data through a simple pixel/channel transform or a compact image artifact.

## Work in progress
- Inspecting PNG chunks, decompressed scanlines, channels, and repeated spatial patterns for an 8-digit code.

## Key finding: banded run data
- The PNG has repeated 12-pixel bands (full bands begin at y=24, 36, …, 156); each band spans 320 columns.
- Within a band, colored vertical runs form a consistent, non-random pattern. Their run lengths are mostly short (1 px) or long (11 px), with intermediate lengths.
- Thresholding run length at 6 produces 320-bit rows. A first-pass MSB-first byte packing yields structured but non-printable bytes, so the PIN likely requires a different interpretation or use of the RGB values as well.

## Key finding: Piet program
- The PNG contains exactly 20 RGB colors, and the 18 non-black/white colors match Piet’s six hues × three lightness levels exactly (e.g. dark red `(192,0,0)`, red `(255,0,0)`, light red `(255,192,192)`).
- This identifies the attachment as a Piet program. The next step is to interpret it and collect the program’s output, expected to contain the 8-digit PIN.

## Status when paused
- Confirmed the exact Piet palette and that the image should be interpreted as a Piet program (codel size 1 is consistent with the pixel layout).
- Built a temporary interpreter in `/tmp` and began tracing the program. It encounters many stack operations and input commands along the first row; a first run without the expected interactive input produced repetitive control-character output and looped. A run with a single `12345678` line did not yet recover a PIN.
- The temporary interpreter is not validated as a reference implementation. Correct white-block traversal, stack-underflow behavior, and the expected input format still need to be checked before treating any output as meaningful.
- **Unsolved at pause:** no verified 8-digit PIN or flag has been recovered. No flag was submitted.

## SOLVED
- Wrote a clean Piet interpreter (`solve_piet.py`, codel size 1, npiet-style white sliding). Usage: `python solve_piet.py files/glitched.png $'PIN\n'`.
- Program reads one number N, splits A = N // 10000, B = N % 10000, and checks:
  - 9A + 3B == 105480
  - 9A − 7B == 29040
- Solving: B = 7644, A = 9172 → **PIN 91727644**.
- Output with that PIN: `RUETCTF{FiRST_tim3_C7F_In_rU3T_H4V3_y0U_p4RticIP4TE}`
