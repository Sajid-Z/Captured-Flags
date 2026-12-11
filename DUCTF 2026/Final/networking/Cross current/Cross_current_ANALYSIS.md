# Cross current — ANALYSIS

## Challenge
- Category: networking (329 pts, 16 solves)
- Author: Tauseef
- Description: "A relay migration left a partial capture and conflicting release receipts. Recover the flag from the committed release."
- Artifact: `crosscurrent.pcap` (~83 MB, 601,569 packets)
- Flag format: `DUCTF{...}`

## Traffic Breakdown (KEY FINDING)
- `10.90.x.x -> 10.91.x.x` (UDP): 600,000 decoy/background noise packets.
- `10.72.0.61 -> 10.72.0.20:8080` (TCP): 29 packets (`GET /maintenance/capture-support.tar HTTP/1.1` on `Host: relay-maint.local`) with out-of-order and retransmitted segments.
  - Reassembling the TCP stream by sequence number, HTTP de-chunking, and gzip-decompressing yields `capture-support.tar`, which contains:
    1. `wire-format.txt` (1,817 bytes) — Relay diagnostic transport ABI 2 specification.
    2. `calibration.bin` (3,072 bytes) — Factory calibration source image.
    3. `calibration.sha256` (`636724bd8192143c7fdbc7836a955705d962f01e43202f48fcbabf7c63b3d2b3`).
- `10.72.0.20 -> 10.72.0.99:514` (UDP Syslog): 4 packets (frames 601566..601569) containing the release ledger commits:
  - Rev 101: `object_sha256 = 4e7fbc213d48427b85e0db0d1bc1d17eecb583a6f73f18c9aa9bcca9e2d39117` (`10.73.0.20`)
  - Rev 102: `object_sha256 = 1252936dc4d62fe4ce1de7fc3a7323a014f2f2c7a4c67aed280ad52c43127797` (`10.73.0.22`)
  - Rev 103: `object_sha256 = cba58c5b7e96b653530ea6ca83ffc9153188cc5df5b800f531b74fcc0ff38904` (`10.73.0.23`)
  - **Rev 104 (Highest / Committed)**: `object_sha256 = 507e82a14c5091d04264abe47b68d25d59b0b7f58a6c60da8fd98b9cd224772a` (`10.73.0.21`)
- `10.73.x.x -> 10.74.0.9` (Fragmented IPv4 UDP): 1,536 packets forming 480 fragmented IPv4 UDP datagrams across 24 source hosts (`10.73.0.20..31` and `10.73.1.20..31`).

## Cryptographic & Coding Vulnerability (KEY FINDING)
1. **IP Fragment Reassembly & CRC32 Filtering**:
   - Each 546-byte UDP message (554 bytes with 8-byte UDP header) is fragmented into 3 IPv4 fragments at offsets `0` (192B), `192` (192B), and `384` (170B), with duplicate/corrupted fragments mixed in.
   - Testing combinations per `(src, dst, ip_id)` against the trailing IEEE/zlib CRC32 recovers 432 valid shard messages across 48 `transfer_id`s (2 transfers per host: one calibration transfer with `flags = 1` and one ordinary release receipt transfer with `flags = 0`).
2. **ChaCha20-IETF Nonce Reuse + Known Plaintext (`calibration.bin`)**:
   - Each host reuses the exact same 12-byte ChaCha20 nonce (and per-shard initial counter `1 + 8*i`) between its factory calibration transfer (`flags = 1`) and its ordinary object transfer (`flags = 0`).
   - For `10.73.0.21` (committed release, Revision 104), nonce `840018c163f2efdd57c2f135` is used for both `tid = 0x922e4d1fe005b8a7` (`flags = 1`, valid shards `{0, 1, 2, 3, 6, 7, 8, 9}`) and `tid = 0x75fdd011ef9f1bd4` (`flags = 0`, valid shards `{2, 3, 4, 5, 6, 7, 8, 9}`).
3. **GF(256) Cauchy Reed-Solomon Erasure Decoding**:
   - Encoding `calibration.bin` into 10 shards (`k = 6, n = 10`, Cauchy parity matrix `inverse_GF256((r - 6) ^ (16 + c))` in `GF(256)` modulo `0x11d`) gives the plaintext of all 10 calibration shards.
   - XORing the encrypted calibration shards with the known calibration shards yields the 512-byte ChaCha20 keystream for shards `{0, 1, 2, 3, 6, 7, 8, 9}`.
   - Intersecting with the available valid shards of the `flags = 0` transfer gives 6 decrypted coded shards `{2, 3, 6, 7, 8, 9}`.
   - Inverting the corresponding 6x6 submatrix of the generator matrix in `GF(256)` reconstructs all 6 source blocks (3,072 bytes).

## Reconstructed Committed Object (`10.73.0.21`, Revision 104) (SOLVED)
- Reconstructed 3,072-byte object SHA-256: `507e82a14c5091d04264abe47b68d25d59b0b7f58a6c60da8fd98b9cd224772a` (matches `revision: 104` in syslog).
- Decompressing the `OBJ2` zlib payload yields:
  ```json
  {"build":"69aefaa1333b387a","flag":"DUCTF{cr0sscurr3nt_n0nc3_r3us3_unm4sk3d}","kind":"release-receipt","region":"central"}
  ```
- **Flag:** `DUCTF{cr0sscurr3nt_n0nc3_r3us3_unm4sk3d}`
