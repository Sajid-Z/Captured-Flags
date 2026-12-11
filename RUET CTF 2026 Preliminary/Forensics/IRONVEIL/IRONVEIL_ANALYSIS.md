# IRONVEIL Analysis

## Challenge and handling rules

- Category: Forensics. Flag format: `RUETCTF{...}`.
- The prompt describes a closed corporate incident with an incomplete surviving packet capture.
- From `solve.md`: never submit a flag using the stored credentials. Create the final challenge writeup only after the user confirms the recovered flag. Nothing has been submitted and no final writeup has been created.

## Evidence and capture state

- Workspace evidence: `files/ironveil.pcap`, 192,823,296 bytes, SHA-256 `4cb06b399f4a31b23abd0fc0f3108a2438016924120f7420ca9a46ed25aa1f26`. It is truncated during a packet; Wireshark reads 182,192 complete packets.
- The official attachment was re-fetched read-only during the latest verification and verified against `desc.txt`: 332,981,136 bytes, SHA-256 `52ca4f85d94cdd54098a3ecbd1a3a6a762f0316edf4da1e658df6b2b84d247dc`. The verified full copy is currently at `/tmp/ironveil-full.pcap`; the retained workspace capture remains truncated. The full capture has 304,763 packets over 497.540205 seconds.
- The complete capture had 304,763 packets over 497.54 seconds. Broad protocol review found no direct `RUETCTF{...}` string.

## Primary finding: repeated AES-GCM nonce

Two UDP messages from `10.9.8.1:9999` to `10.9.8.7` are distinguishable from the surrounding chaff by their ASCII AAD labels:

| Frame | Time | Destination port | AAD | Nonce | Ciphertext | Tag |
|---|---:|---:|---|---|---:|---|
| 16767 | 200.756782 s | 47867 | `DOCID:00001` | `a1b2c3d4e5f6a7b8c9d0e1f2` | 96 bytes | `d8c27a625b9ea528935f7a9cebfd4c30` |
| 16785 | 200.767398 s | 42432 | `DOCID:00002` | `a1b2c3d4e5f6a7b8c9d0e1f2` | 96 bytes | `ccc06aa60ef37d2b20fd3cc2e6ebe029` |

The payload layout is `nonce(12) | aad_length(2) | AAD | ciphertext_length(2) | ciphertext | tag(16)`. The two messages reuse the same nonce, so their ciphertext XOR equals their plaintext XOR. The other packets in the burst are chaff; the repeated nonce occurs only on these two well-formed DOCID messages.

The 96-byte XOR is:

```text
6dc0e58af618c105dd24874266b91b27
2e103c604330761c2076215e77102445
4241466e4a102d2c3a7822637d361e24
3e217d443a721a0b1a01646166640b0c
1618080b1a741b4f4c4c4f57532e2043
4c454152414e43453a204c4556454c35
```

The repeated-nonce tag equation for AAD `DOCID:00001` / `DOCID:00002` was independently verified over `GF(2^128)`, with the GHASH bit-reflection mapping checked against the NIST multiplication. The degree-eight equation has two roots for `H`:

- `0f5ab8b92bd7374dfb770b5b13c1f2bc`
- `52f23f46b267f2154183f3d2994a0483`

This supports the GCM interpretation but does not reveal the AES key: neither root's tag mask matches the known trailer, session, nonce, or tag values.

## Best-supported plaintext cribs

At offsets 16–30, cribbing message A as `CORP-SECRET-DOC` gives message B `m_n0nc3_r3us3_g`.

A mutually reinforcing continuation is:

- B offsets 31–34: `hash`.
- This makes A offsets 31–34 `-#2.`. With A offset 35=`1` and offset 36=`:`, the document header reads `CORP-SECRET-DOC-#2.1:`.
- Cribbing A from offset 35 as `1: AUTHORIZATION GRANTED. DOCUMENT FOLLOWS. CLEARANCE: LEVEL5` yields B offsets 35–70 as `_p0lyn0m14l_pwn3d} [END OF DOCUMENT]`.
- B offsets 71–95 are 25 zero bytes under that crib.

Together, the best-supported text is:

```text
Message A, offsets 16–95:
CORP-SECRET-DOC-#2.1: AUTHORIZATION GRANTED. DOCUMENT FOLLOWS. CLEARANCE: LEVEL5

Message B, offsets 16–70:
m_n0nc3_r3us3_ghash_p0lyn0m14l_pwn3d} [END OF DOCUMENT]
```

These cribs strongly support a flag ending in `_n0nc3_r3us3_ghash_p0lyn0m14l_pwn3d}`, but the GCM key has not been recovered, so bytes outside the crib are not authenticated plaintext.

## Prefix status and rejected candidates

The flag-sized prefix is still unresolved. Assuming message B starts with the standard prefix, the candidate leading bytes considered were `RUETCTF{aes128gc` and `RUETCTF{aes256gc`; both are compatible with the known XOR crib because message A's corresponding first 16 bytes are binary.

The full candidates using `aes128gcm` and `aes256gcm` were both rejected by the user and must not be treated as correct. The 16-byte Ethernet-trailer value `4f8a2e1b7c3d9f56a0e4b8c2d61f3a7e` suggested AES-128 but did not authenticate the DOCID packets; it does not prove the key size. `aes192gcm` is the third standard AES-GCM key-size spelling compatible with B[8:16] if the flag begins at B[0], but there is not yet evidence for it.

The full `aes192gcm` candidate was also rejected by the user. Do not try or present another AES key-size spelling as the answer. It was only inferred by enumerating standard AES key sizes after the AES-128 and AES-256 candidates failed; it was not derived from authenticated plaintext.

Candidate-key checks so far:

- Direct and derived key families from trailer bytes, cookies, `sess`, TCP opcode 02/03 values, hashes, HMACs, PBKDF2/HKDF, X25519, and nested AES wrapping did not verify the GCM tags or match the known keystream block.
- An unauthenticated AES-CTR pass over the DOCID ciphertexts with 8,480 candidate keys did not produce additional readable text.
- A separate 5,088-key check found no candidate whose `E_K(0^128)` matched either GHASH root.
- Expanded the GHASH-root check to 18,308 candidate keys, including additional X25519/HKDF salt and info-label variants; still no root match. This does not distinguish AES-128 from AES-256 because the true key derivation remains unknown.
- A targeted 219,982-candidate AES-192 search (24-byte windows, concatenations, hashes/HMACs, and selected PBKDF2 outputs) also found no `E_K(0^128)` root match.
- Because all three standard key-size spellings have now been rejected, AES key-size enumeration is not a valid way to finish the flag. Recover the key/plaintext or independent evidence from the capture before proposing any further flag text.
- Re-parsing the verified full capture found 4,490 well-formed UDP payloads from `10.9.8.1:9999` to `10.9.8.7`; exactly one nonce is repeated, on the two `DOCID` messages listed above. This confirms there is no third same-nonce packet in the previously truncated tail.
- The custom TCP `:8521` messages have valid CRC-32 values over their `magic | opcode | length | body` fields. Opcodes 02 and 03 each carry 32 bytes; the ten opcode-07 bodies concatenate to 352 bytes. Direct AES mode checks using those values and the resulting X25519 shared secret did not authenticate the DOCID tags or produce readable opcode-07 plaintext.

## Other traffic reviewed

These channels did not yield a flag and are lower priority than the DOCID XOR:

- One unusual HTTP request from `10.9.8.7` to `update.corp-internal.net`, path `/api/v2/data/b58bf336`, with eight 4-byte cookie fragments and a 16-byte `sess`; response body is `{"status":"ok"}`.
- A custom TCP management stream from `10.9.8.7` to `10.9.8.1:8521`: magic `9e4a2f3b`, opcode, big-endian length, body, CRC-32; banner `CORP-MGMT-SVC/2.1`, two 32-byte values, then ten opcode-07 chunks. Tested as key material and ciphertext without recovering plaintext.
- 500 TXT queries under `exfil.corp-internal.net` from 41 LAN clients decode to high-entropy blocks; no TXT replies. A separate DNS beacon from `10.9.8.7` and the 80 one-byte UDP probes appeared random/noisy.
- 300 SMB-like transfers from `192.168.1.20` reconstruct into synthetic or corrupt files (including invalid PNG/PDF/ZIP data); no flag or text recovered.
- ICMP includes HiPerConTracer probes; `.7` also probes a `10.9.8.7:4444` fragment, with no observed port-4444 traffic.
- SIP/RTP from `192.168.1.75` to `.80` is noisy/non-speech; basic DTMF, FSK, UART, and 7-bit decoding found no text. SMTP/FTP credentials and repeated office traffic looked templated.

## Current status and next step

- No flag has been submitted; no final writeup has been created.
- The DOCID XOR and document cribs are verified as XOR relationships, but the plaintext and flag spelling remain unauthenticated without the key. The AES-128, AES-256, and AES-192 full candidates are all rejected. No further candidate should be proposed without file-backed verification.


## Additional verification checks

- Checked the tail of `/tmp/ironveil-full.pcap` (packets 182,193–304,763): 0 packets involving `10.9.8.0/24` and 0 non-zero Ethernet trailers after packet 182,192.
- Tested `MD5`/`SHA-256` of `A[16:96]`, `DOCID:00001`, `CORP-SECRET-DOC-#2.1`, and `H1`/`H2` as `A[0:16]` XORed against `ct1[0:16] ^ ct2[0:16]`; none produced readable ASCII for `B[0:16]`.
- Scanned all 332 MB of `/tmp/ironveil-full.pcap` for 32-char and 64-char hex strings (50 unique candidates) and tested each against `E_K(0^128) in {H1, H2}`; no match.
- Tested PCAP strings/passwords (raw, MD5, SHA-1, SHA-256) and `PBKDF2-HMAC-SHA256` (100,000 iterations) on `trailer`, `sid`, `sess`, `op02`, `op03` against `H1`/`H2`; no match.
- Tested the concatenated 352-byte `op=0x07` blob with RC4, repeating-key XOR, AES-CTR (16-byte IV), AES-CFB, and AES-OFB across those keys/IVs; no plaintext recovered.
