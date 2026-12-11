===============================================================================
RUET CTF 2026 Preliminary - Almost There Writeup
Category: Misc
Points: 500
Author: ANT_MAN
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
You know the feeling, when you are so close, maybe only 1 step left to reach
the goal, but for some reason you can't reach it. It's time to feel that again.
The flag is split into 4 parts. Each part of the challenge will reveal one of
them. Find all of them to craft the final flag.
Flag format: RUETCTF{something_here}

FILES PROVIDED:
--------------
- chall_almost_there.zip (353 MB), containing:
  - passwords.txt (`shut_up_pdf`, `shut_up_zip`, `shut_up_7zip`)
  - secret.pdf (3.29 MB, 186 pages, AES-256 encrypted)
  - secret.zip (488 KB, encrypted ZIP)
  - secret.png (266 MB, 50000 x 28125 RGBA PNG)
  - secret.7z (125 MB, encrypted 7-zip archive)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   Extracted `chall_almost_there.zip` and read `passwords.txt` to obtain the
   passwords for the three encrypted archives (`secret.pdf`, `secret.zip`,
   `secret.7z`). Each of the four files hides one part of the flag behind a
   different "almost there" obstacle.

2. PART 1 — `secret.pdf` (HIDDEN UNDERLYING IMAGE LAYER)

   - Decrypted `secret.pdf` with `qpdf --decrypt --password=shut_up_pdf`.
   - Extracting text (`pdftotext`) revealed a 0.1pt white base64 string on page
     91 (15 layers with junk prefixes) decoding to `flag_part=[basic-linux]`,
     which turned out to be a decoy.
   - Running `pdfimages -list` showed 186 pages reusing the same 64 tiled JPEG
     objects, except page 62, which contained 128 images (two stacked 8x8 tile
     layers). Visually, the top layer ("Nothing here dude, just go away!")
     completely covered the bottom layer.
   - Extracted page 62's images with `pdfimages -all -f 62 -l 62` and stitched
     the bottom 8x8 grid (`img-000.jpg` through `img-063.jpg`) with Pillow:
     `Flag_part[1]=RUETCTF{4lW4Y5_`

3. PART 2 — `secret.zip` (DUPLICATE-NAMED ARCHIVE ENTRIES)

   - Listing `secret.zip` showed 1,797 entries all named `flag.zip` (168 bytes
     each). A normal `unzip` overwrites `flag.zip` repeatedly, hiding all but
     the last entry.
   - Used Python's `zipfile.ZipFile.infolist()` to iterate over every entry
     individually, decrypting both the outer and inner ZIP layers with
     `shut_up_zip`.
   - 1,796 entries contained `f.txt` with a decoy message, while entry index
     1172 revealed:
     `Flag_part[2]=7w0_573p5_`

4. PART 3 — `secret.png` (50000 x 28125 PIXEL DECOMPRESSION BOMB)

   - `secret.png` has dimensions 50000 x 28125 RGBA (~5.6 GB uncompressed),
     which crashes naive viewers and PIL's default pixel limit.
   - Wrote a small streaming C tool using `libpng` to read one scanline at a
     time and generate a 25x downsampled preview (2000 x 1125).
   - The preview showed yellow text ("The flag is here: Just look below I
     promise") and a blue arrow pointing to a small blue box around
     `x=21500..28500, y=20200..21700`.
   - Cropped that bounding box at full 1:1 resolution with a second streaming
     `libpng` C program, revealing:
     `flag_part_3=4w4y_fr0M`

5. PART 4 — `secret.7z` (800 GB STREAMING ARCHIVE)

   - Listing `secret.7z` with `7z l -pshut_up_7zip` revealed a single file
     `flag_is_here_find_it.txt` with an uncompressed size of 858,993,459,200
     bytes (800 GB), far too large to extract to disk.
   - Peeking the first 500 bytes via `7z x -so` showed pure `'a'` (`0x61`)
     padding.
   - Streamed the entire archive directly to stdout and filtered out `'a'`
     bytes in memory without touching disk:
     `7z x -so -pshut_up_7zip secret.7z | tr -d 'a'`
   - Near the end of the 800 GB stream, this yielded `flg_prt_4=_D154573r}`
     (originally `flag_part_4=_D154573r}`, with the two `'a'`s stripped from
     the label; `D154573r` uses `4` for `A` so no `'a'` was lost in the flag):
     `flag_part_4=_D154573r}`

6. ASSEMBLE THE FINAL FLAG

   Concatenating Parts 1–4 in order:
   `RUETCTF{4lW4Y5_` + `7w0_573p5_` + `4w4y_fr0M` + `_D154573r}`

TOOLS USED:
-----------
- `qpdf`, `pdftotext`, `pdfimages`, Pillow (PDF decryption & layer stitching)
- Python `zipfile` (duplicate ZIP entry extraction)
- C + `libpng` (row-by-row PNG downsampling and 1:1 cropping)
- `7z` + `tr` (zero-disk streaming decompression of 800 GB archive)

FLAG: RUETCTF{4lW4Y5_7w0_573p5_4w4y_fr0M_D154573r}
