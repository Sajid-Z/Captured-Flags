# RAM Raider - 2 — Analysis Log

## Problem Statement
> The same workstation had a little screen-grab daemon running. It was holding a single frame in memory and never wrote it to a file — so there's no header to tell you what you're looking at. Just raw pixels, scrambled.
>
> The frame's shape and the thing that unscrambles it were never kept in the same place. And the process that *looks* like it's holding the picture is only holding a taunt.

## Step 1: Inspecting Extracted Blobs (`shotd.blob`, `spooler.blob`, `keyd.blob`)
- From the Volatility 3 analysis of `memory.lime`, three holder processes relate to the screen-grab / frame:
  - PID 680 (`shotd`): `shotd.blob` (359,866 bytes: `b"frame\x00"` + uint32 `359856` + 359,856 bytes of scrambled data)
  - PID 681 (`spooler`): `spooler.blob` (291,322 bytes: `b"frame\x00"` + uint32 `291312` + 291,312 bytes of unscrambled raw RGB pixels starting with `\x0c\x10\x16`)
  - PID 682 (`keyd`): `keyd.blob` (55 bytes: `b"keyd v1 session keys\nframe/xorshift32(le32) seed:\n\x11\xee\xff\xc0\n"`)

## Step 2: Identifying the Decoy Frame (`spooler.blob`)
- Measuring row-to-row pixel correlation across divisors of `291312 / 3 = 97104` pixels in `spooler.blob` identified exact dimensions `952 x 102` (mean row difference = `3.87`).
- Rendering `spooler.blob` at `952 x 102` RGB reveals the red text on dark background (`#0c1016`):
  `n0t_th3_scr33nsh0t__k33p_d1gg1ng`
- This confirms `spooler.blob` is the unscrambled taunt, while `shotd.blob` (`359856 / 3 = 119952` pixels) holds the scrambled frame.

## Step 3: Unscrambling `shotd.blob` via `keyd.blob` (`xorshift32`) and Row-Correlation Alignment
- `keyd.blob` (PID 682) contains:
  ```text
  keyd v1 session keys
  frame/xorshift32(le32) seed:
  \x11\xee\xff\xc0
  ```
- Interpreting `\x11\xee\xff\xc0` as little-endian uint32 gives `seed = 0xc0ffee11`.
- Stepping `xorshift32` (`s ^= (s << 13) & 0xffffffff; s ^= (s >> 17); s ^= (s << 5) & 0xffffffff`) once per byte and XORing each payload byte with `s & 0xff` cleanly recovers the `#0c1016` RGB background (`\x0c\x10\x16\x0c\x10\x16...`).
- Measuring vertical row-to-row pixel correlation (`mean(|row[i] - row[i-1]|)`) across all `(W, H)` divisors of `119,952` pixels identifies the unique frame geometry `W = 1176, H = 102` (row diff = `4.34` vs `>16.7` for all other divisors).
- Rendering `shotd_1176x102.png` reveals the flag:
  `DUCTF{r0ll1ng_k3ystr34m_r0w4l1gn_r3nd3r}`

