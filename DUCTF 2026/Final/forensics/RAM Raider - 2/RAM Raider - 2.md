===============================================================================
DUCTF 2026 - RAM Raider - 2 Writeup
Category: Forensics
Points: 500
Author: Hemal
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
The same workstation had a little screen-grab daemon running. It was holding a
single frame in memory and never wrote it to a file — so there's no header to
tell you what you're looking at. Just raw pixels, scrambled.

The frame's shape and the thing that unscrambles it were never kept in the same
place. And the process that *looks* like it's holding the picture is only
holding a taunt.

FILES PROVIDED:
--------------
- memforensics.zip (containing `memforensics/memory.lime` and `memforensics/symbols/linux/kernel.json`)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE
   
   From the Volatility 3 process listing (`linux.psaux`) and `/root/setup.sh`,
   three Python holder processes relate to the screen-grabber and its session
   keys:
   - PID 680 (`shotd`):   `python3 hold.py shotd shotd.blob`
   - PID 681 (`spooler`): `python3 hold.py spooler spooler.blob`
   - PID 682 (`keyd`):    `python3 hold.py keyd keyd.blob`

2. EXTRACT THE BLOBS FROM PROCESS HEAPS
   
   Dumping the VMAs (`linux.proc.Maps --dump`) and parsing the CPython
   `PyByteArrayObject` headers recovered all three buffers:
   - `shotd.blob` (359,866 bytes): 10-byte header (`b"frame\x00"` + little-endian
     uint32 length `359856`) followed by 359,856 scrambled bytes (`119,952` RGB
     pixels).
   - `spooler.blob` (291,322 bytes): 10-byte header (`b"frame\x00"` + uint32
     length `291312`) followed by 291,312 unscrambled RGB bytes (`97,104` pixels)
     beginning with a repeating `#0c1016` background (`\x0c\x10\x16...`).
   - `keyd.blob` (55 bytes):
     `keyd v1 session keys`
     `frame/xorshift32(le32) seed:`
     `\x11\xee\xff\xc0`

3. IDENTIFY THE DECOY FRAME (`spooler.blob`)
   
   Testing candidate `(W, H)` factorizations of `97,104` pixels in `spooler.blob`
   by minimizing the mean vertical row-to-row pixel difference
   (`mean(|row[i] - row[i-1]|)`) identified the frame shape `952 x 102`
   (mean row diff = `3.87`). Rendering `spooler.blob` as a `952 x 102` RGB image
   revealed the taunt message:
   `n0t_th3_scr33nsh0t__k33p_d1gg1ng`

4. UNSCRAMBLE `shotd.blob` USING `keyd.blob`
   
   `keyd.blob` provides the 4-byte little-endian `xorshift32` seed
   `\x11\xee\xff\xc0` = `0xc0ffee11`. Stepping standard `xorshift32` once per
   byte and XORing each payload byte of `shotd.blob` with `state & 0xff`:
   ```python
   state ^= (state << 13) & 0xffffffff
   state ^= (state >> 17) & 0xffffffff
   state ^= (state << 5) & 0xffffffff
   out[i] = body[i] ^ (state & 0xff)
   ```
   cleanly restored the `#0c1016` RGB background (`\x0c\x10\x16\x0c\x10\x16...`).

5. RECOVER FRAME GEOMETRY AND RENDER THE FLAG
   
   Evaluating vertical row-to-row correlation across all `(W, H)` factorizations
   of `359,856 / 3 = 119,952` pixels selected `W = 1176, H = 102` with a sharp
   minimum row difference of `4.34` (versus `>16.7` for all other divisors).
   Rendering the unscrambled RGB buffer at `1176 x 102` displayed the flag in
   monospace green text.

TOOLS USED:
-----------
- Volatility 3 (`linux.psaux`, `linux.proc.Maps`)
- Python 3 (`numpy`, `Pillow` for `xorshift32` keystream decryption and row-alignment scoring)

FLAG: DUCTF{r0ll1ng_k3ystr34m_r0w4l1gn_r3nd3r}
