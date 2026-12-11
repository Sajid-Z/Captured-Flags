# Pieces here and there — analysis

## Challenge brief

- The recovery appliance lost its directory, but its journal survived.
- Screenshots in the disk image contain overlapping flag fragments.
- Goal: recover committed images and merge their text into `DUCTF{...}`.
- Source: public Google Drive file linked in `desc.txt` (105 MB download).

## Progress

- The local `files` directory was empty, so the image is being fetched from the supplied link.
- The connected Drive app requires reauthentication; the public link works with `gdown`.
- The download header identifies a custom `SIGNAL-VAULT/1` image with 25,600 arena pages of 4,096 bytes each and 241 journal records.
- Bootstrap notes specify SHA-256 verification for the arena, HMAC-SHA256 routing and seals, SHAKE256 body masking, and a final authenticated commit.
- The committed PNGs are assembled from four separately offset lanes, then zlib decompressed. The final flag text must be merged by overlap.
- `solve.py` implements journal replay, integrity checks, and reconstruction. It is ready for the completed download.

## Recovery results

- The downloaded file is exactly 100 MiB. The metadata's `page_count=25600` counts all pages, including the four bootstrap pages; the arena has 25,596 pages.
- Records use a `kind` key (`extent`, `catalog`, `checkpoint`, `commit`).
- The arena SHA-256, all page body hashes, 241 route/seal checks, final commit SHA-256, and committed PNG SHA-256 values verify.
- The authoritative commit contains four images, recovered in `recovered/flag-fragment-01.png` through `flag-fragment-04.png`.
- Visually read fragments:
  1. `DUCTF{pixelated_fragments`
  2. `fragments_reassemble`
  3. `reassemble_the_signal`
  4. `signal_7f3a}`
- Merge overlapping words `fragments`, `reassemble`, and `signal` to get **`DUCTF{pixelated_fragments_reassemble_the_signal_7f3a}`**.

## Reproduction

Run `~/.venv/bin/python solve.py` from this directory. The script reads `files/challenge.download`, verifies the image, replays the journal, and writes the four committed PNGs to `recovered/`.
