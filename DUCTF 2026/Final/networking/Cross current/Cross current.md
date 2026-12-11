===============================================================================
DUCTF 2026 - Cross current Writeup
Category: networking
Points: 329
Author: Tauseef
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
A relay migration left a partial capture and conflicting release receipts. Recover the flag from the committed release.

Artifact: crosscurrent.pcap
Flag format: DUCTF{...}

FILES PROVIDED:
--------------
- crosscurrent.zip (containing crosscurrent/crosscurrent.pcap)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE & TRAFFIC SEPARATION

   Inspecting crosscurrent.pcap (601,569 packets, ~83 MB) by IP subnet and
   protocol reveals four distinct traffic flows:
   - 10.90.x.x -> 10.91.x.x (UDP): 600,000 unfragmented background noise packets.
   - 10.72.0.61 -> 10.72.0.20:8080 (TCP): 29 packets carrying an HTTP request
     and response for GET /maintenance/capture-support.tar.
   - 10.72.0.20 -> 10.72.0.99:514 (UDP): 4 syslog packets (frames 601566-601569)
     recording release.commit events in the relay ledger.
   - 10.73.x.x -> 10.74.0.9 (UDP): 1,536 fragmented IPv4 packets across 24
     source hosts (10.73.0.20..31 and 10.73.1.20..31).

2. RECOVERING THE SUPPORT TARBALL & PROTOCOL SPECIFICATION

   The TCP response from 10.72.0.20:8080 contains out-of-order and retransmitted
   segments using HTTP chunked transfer encoding and gzip compression. Sorting
   the server TCP segments by sequence number, de-chunking, and decompressing
   yields capture-support.tar, which contains:
   - wire-format.txt: Specification for "Relay diagnostic transport ABI 2"
   - calibration.bin: 3,072-byte factory calibration source image
   - calibration.sha256: 636724bd8192143c7fdbc7836a955705d962f01e43202f48fcbabf7c63b3d2b3

   According to wire-format.txt:
   - Each UDP message has a 30-byte header (magic 0xd752, version 2, flags,
     8-byte transfer_id, 12-byte nonce, shard_index, k=6, n=10, reserved=0,
     shard_length=512), followed by a 512-byte encrypted shard and a 4-byte
     IEEE/zlib CRC32 over bytes 0..541.
   - A 3,072-byte object is split into k=6 consecutive 512-byte source blocks
     (rows 0..5 = identity) and encoded into n=10 shards using a Cauchy
     reed-solomon parity matrix over GF(256) (polynomial 0x11d), where for
     rows r=6..9 and columns c=0..5:
       coeff(r, c) = inverse_GF256((r - 6) XOR (16 + c))
   - Each 512-byte shard i is encrypted with ChaCha20-IETF using the device's
     256-bit boot key, the 12-byte nonce in the header, and initial block
     counter 1 + 8*i.
   - When flags bit 0 is set (flags = 1), the payload is calibration.bin fed
     directly into the object coder. Ordinary objects (flags = 0) use an OBJ2
     envelope: 4-byte magic "OBJ2", 4-byte big-endian compressed JSON length,
     32-byte SHA-256 of uncompressed JSON, zlib-compressed JSON, and padding to
     3,072 bytes.

3. IDENTIFYING THE COMMITTED RELEASE

   The 4 syslog messages at the end of the capture contain:
   - revision 101: object_sha256 = 4e7fbc213d48427b85e0db0d1bc1d17eecb583a6f73f18c9aa9bcca9e2d39117
   - revision 102: object_sha256 = 1252936dc4d62fe4ce1de7fc3a7323a014f2f2c7a4c67aed280ad52c43127797
   - revision 103: object_sha256 = cba58c5b7e96b653530ea6ca83ffc9153188cc5df5b800f531b74fcc0ff38904
   - revision 104: object_sha256 = 507e82a14c5091d04264abe47b68d25d59b0b7f58a6c60da8fd98b9cd224772a

   Per wire-format.txt, only the highest-revision release.commit record
   (revision 104, SHA-256 507e82a1...) selects the committed object.

4. IP FRAGMENT REASSEMBLY & CRC32 FILTERING

   The 1,536 packets on 10.73.x.x -> 10.74.0.9 form 480 fragmented IPv4 UDP
   datagrams (each split across offsets 0, 192, and 384, with duplicate and
   corrupted fragments injected). Testing fragment combinations per
   (src, dst, ip_id) and verifying the trailing CRC32 yields 432 valid shard
   messages across 48 transfers (2 transfers per host: one with flags=1 and one
   with flags=0).

5. EXPLOITING CHACHA20 NONCE REUSE & GF(256) ERASURE DECODING

   Inspecting the transfers per host reveals that every device reused the exact
   same 12-byte ChaCha20 nonce for both its factory calibration transfer
   (flags = 1) and its release receipt transfer (flags = 0):
   - Calibration transfer (flags = 1) has 8 valid shards: {0, 1, 2, 3, 6, 7, 8, 9}
   - Ordinary transfer (flags = 0) has 8 valid shards: {2, 3, 4, 5, 6, 7, 8, 9}

   Because calibration.bin is known, we encode calibration.bin into its 10
   coded shards and XOR them against the encrypted calibration shards to
   recover the 512-byte ChaCha20 keystream for each shard index. For the 6
   overlapping shard indices {2, 3, 6, 7, 8, 9}, we XOR the recovered
   keystreams with the encrypted shards of the ordinary transfer (flags = 0)
   to obtain 6 plaintext coded shards.

   Finally, we invert the 6x6 submatrix of the generator matrix corresponding
   to rows {2, 3, 6, 7, 8, 9} over GF(256) to reconstruct all 6 source blocks
   (3,072 bytes) for each of the 24 hosts.

6. VERIFICATION & FLAG EXTRACTION

   Checking the SHA-256 of each reconstructed 3,072-byte object against revision
   104 (507e82a14c5091d04264abe47b68d25d59b0b7f58a6c60da8fd98b9cd224772a)
   matches host 10.73.0.21 (nonce 840018c163f2efdd57c2f135). Decompressing its
   OBJ2 zlib payload yields:
   {"build":"69aefaa1333b387a","flag":"DUCTF{cr0sscurr3nt_n0nc3_r3us3_unm4sk3d}","kind":"release-receipt","region":"central"}

TOOLS USED:
-----------
- capinfos / tshark
- Python 3 (custom IPv4 fragment reassembler, ChaCha20 keystream recovery, and GF(256) Reed-Solomon decoder)

FLAG: DUCTF{cr0sscurr3nt_n0nc3_r3us3_unm4sk3d}

