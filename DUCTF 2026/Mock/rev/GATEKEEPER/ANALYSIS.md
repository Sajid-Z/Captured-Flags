# Challenge Analysis: GATEKEEPER

## Basic Information
- **Category:** rev
- **Author:** k4w53r
- **Points:** 500
- **Path:** `rev/GATEKEEPER`

## Findings
1. **Brainfuck in `desc.txt` decoded:**
   ```
   Ten witnesses survived, though their testimonies disagree about sequence.
   The gate accepts a state, not a story; a seal proves a piece, not its place.
   One ordering was printed for the record, while another waits in what remains unsaid.
   Reconstruct what is valid, then decide which history deserves to be believed.
   ```
2. **Ten Witnesses (Records/Edges):**
   Across `vendor_portal/` and `evidence/`:
   - `P0`: `MOZD9ifujRnqD09rySzwYYRa5i4o` (21 bytes, LEN=9) (from `evidence/asset_03.bin`)
   - `T1`: `e2vRjhZH+uuuNVsGx/BGJWbG+Xhjgw==` (22 bytes, LEN=10) (from `evidence/asset_01.png`)
   - `M2`: `EkHEKEJn7LqmlN6yFfY/cybjJLH7HQ==` (22 bytes, LEN=10) (from `vendor_portal/r04.txt`)
   - `A3`: `gNtPS7RqQSYzQoZQCjjm6xcAKO+0Qg==` (22 bytes, LEN=10) (from `vendor_portal/r02.html`)
   - `B4`: `SuQjd/NwulXGgIyZs8ZOigTutudh8w==` (22 bytes, LEN=10) (from `vendor_portal/r06.txt`)
   - `C5`: `ho+D/OTBD9McDMOfuy69KzxnhUSj` (21 bytes, len=9) (from `evidence/asset_04.pkg`)
   - `H6`: `VJx2XfNVEAn51OMHY6TniiwVG9HtOA==` (22 bytes, LEN=10) (from `evidence/asset_02.pcapng`)
   - `Q7`: `My7xRnVOZ3V6IXNMp/HNvpYG+f/4vA==` (22 bytes, LEN=10) (from `vendor_portal/r03.html`)
   - `R8`: `2kk+rIme5vTdgTlAJ74V6jgPKUdYVQ==` (22 bytes, LEN=10) (from `vendor_portal/r05.txt`)
   - `K9`: `vn6ykf1cP6FaWsOiqUt4DtTZpGL3pw==` (22 bytes, LEN=10) (from `vendor_portal/r01.html`)

3. **Structural Symmetry:**
   - Every witness blob has `len(blob) - LEN = 12` bytes exactly!
   - 12 bytes = seal.
   - LEN bytes = piece.
   - P0 (index 0) has LEN=9, followed by T1..B4 (indices 1..4) each with LEN=10 -> $9 + 4 \times 10 = 49$ bytes.
   - C5 (index 5) has LEN=9, followed by H6..K9 (indices 6..9) each with LEN=10 -> $9 + 4 \times 10 = 49$ bytes.
   - Total piece length = $49 + 49 = 98$ bytes.

4. **The Two Histories:**
   - **History 1 ("printed for the record"):** The HMAC-sorted order printed by `gatekeeper.bin`:
     `A3 P0 M2 C5 Q7 T1 B4 H6 K9 R8`
   - **History 2 ("waits in what remains unsaid"):** The explicit digit-based ordering:
     `P0 T1 M2 A3 B4 C5 H6 Q7 R8 K9`

5. **Binary Analysis (`gatekeeper.bin`):**
   - Command line: `./gatekeeper.bin --request <http_request.txt> [--candidate <flag>] [--trace]`
   - Target commitment SHA-256: `4968df70d30bdce9437af2061bf1fde1b86118c5b034a033f8dcbf26457f27bc`
   - Strings obfuscated via rolling XOR cipher (`func_0x00102780` with 4-byte key at `0x316c`).
   - `--selftest` performs Diffie-Hellman (g=5, priv_key at `0x31a0`, p at `0x31c0`) and prints SHA256 of result.
   - HTTP parsing accepts POST `/api/diagnostic` with `X-Mode: review`, `X-Len: <len>`.
   - Body check at 0x40: `AGP2SEAL` + `0xd8c2a747`.
   - Generates session key via HMAC-SHA256, HMACs the 10 edges, sorts and prints:
     `STATE ACCEPTED`
     `ORDER: A3 P0 M2 C5 Q7 T1 B4 H6 K9 R8`

6. **Verified session material and commitment check (2026-10-22):**
   - Rolling-XOR decoding gives the static HMAC key
     `999452efa3d7f10720f53274b15fde6fa5053929d792acfa69d4e4b5f25356a0`
     and the session label `AGP2SEAL`.
   - The binary derives the session HMAC key as
     `HMAC-SHA256(static_key, "session:d8c2a747:414750325345414c")` =
     `cec442fa4c9651eeaf2135c952d4f33375fa7aff54876f06ee8381493f249d3f`.
   - `--candidate` independently computes SHA-256 of the supplied candidate
     and compares it to the target commitment. It does not directly consume
     the witness files.
   - Concatenating the apparent payload portions (first `LEN` decoded bytes)
     in either the digit order or the printed HMAC order does **not** match the
     commitment. The 12-byte suffixes therefore cannot be discarded as a
     simple ordinary ordering exercise; their validation/decoding role still
     needs reconstruction.

7. **Eliminated reconstruction shortcuts:**
   - Exhaustively hashing all `10!` permutations of the decoded payloads,
     seals, complete records, reversed payloads, and payload-XOR-seal values
     produced no commitment match.
   - The same was checked for direct Base64 and hex textual representations,
     including wrapping the representation in `DUCTF{...}`.
   - Therefore the intended candidate is not a direct serialization of the
     recovered witness blobs. Treat the payload bytes as ciphertext/committed
     data and continue from the seal-to-plaintext transformation.
