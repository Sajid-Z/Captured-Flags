# RUET OS — Challenge Analysis

## Challenge Info
- **Name:** RUET OS
- **Category:** Misc (500 pts, DynamicContainer)
- **Beacon URL:** `http://chal.ctfruetcsefest2k27.site:30614` (latest user-provided instance)
- **Flag Format:** `RUETCTF{...}`
- **Description:** Freestanding x86-64 UEFI OS (no Linux, no libc). Boot the image, recover the three Padma shards, and redeem your flag from your instance beacon.

## Initial Findings
- Extracted `ruet-os-client.zip`:
  - `ruet-os.img` (64 MB UEFI disk image)
  - `run.sh`, `run.bat`, `README.txt`, `HANDOUT.md`
- Beacon API (`GET /`):
  - `POST /api/ruetos/init`: `{}` -> `{nonce, ttl}`
  - `POST /api/ruetos/claim`: `{nonce, boot_token, proof}` -> `{salt, bits, mem_kb, ttl}`
  - `POST /api/ruetos/seal`: `{nonce, counter}` -> `{vault_wrap, seal_token, ttl}`
  - `POST /api/ruetos/redeem`: `{nonce, redeem_code}` -> `{flag}`
  - `POST /api/ruetos/verify`: `{flag}` -> `{ok, verdict}`


## Active Solve Findings (2026-12-08)
- Started a beacon session with `POST /api/ruetos/init`; it returned a 32-hex nonce and 300-second TTL. Reinitialize if it expires.
- The EFI strings show the client workflow: live seal + desktop key unlock shard 1; archive token + audio code unlock shard 2; beacon claim/PoW then opens shard 3 with `vault_wrap` + archive salt; `assemble` takes the `seal_token` and produces a four-part redeem code.
- Local assets include several flag-shaped metadata strings (WAV comment, BMP trailer, `flag.txt`, EFI .rdata), likely decoys; none is yet treated as the final per-instance flag.
- The beacon robots file advertises `/api/ruetos/debug`, `/api/ruetos/admin/vault`, and `/api/ruetos/backup.json`; prior checks returned stale snapshot data and decoy flags.

- Successfully booted the image under QEMU and recovered the live seal from initialized guest RAM: `b71e11c6ea2f3740`; the OS confirms this seal and rejects an incorrect desktop key.
- DTMF demodulation of `signal.wav` yields `146*24`.
- The cache/admin routes disclosed snapshot values and stale flags; treating these as decoys while continuing the live OS redemption path.

### Current Session and Validator Notes
- User supplied successive replacement beacon instances at ports `32037` and `30614`; the latest (`30614`) confirms the same `init → claim → seal → redeem` API. No nonce has been created for `30614` yet.
- Earlier QEMU boots produced seals `ef886ccab640918b` and `028da9b18d611fe0`; both are stale now. The latest RAM snapshot is `/tmp/ruetos_ram4.bin`.
- BMP profile bytes `9b1c56ea059c741bc30eafb40000ce29` are not accepted as the desktop key directly. The 64-byte gap before pixel data is tagged as an OpenPGP packet by `zsteg`, but contains `PADMA-PROFILE-V3` metadata and zero-filled fields; this may be a decoy/container clue.
- Reversed `unlock`'s validator: it hashes the key plus fixed derived material through a bytecode VM using standard SHA-256, then compares the first eight bytes against a fixed value. It does not expose a direct key comparison, so the bitmap's actual key must still be recovered from its encoding or derivation.
- The BMP trailer is 76 bytes after declared image end and contains the fake `RUETCTF{p4dm4_v4ult_b1tm4p_ch3cksum_582917}` receipt. Do not use it as the flag.
- Guest `hint` says: “The river tile shifts each boot; look to the green sky and the wire.” The browser home source also marks `padma-local-01` as requiring acoustic credentials. Treat this as guidance to inspect the green bitplane and audio signal.
- Refined validator finding: the VM's hash primitive is standard SHA-256. The expected eight-byte value is `a05ead674fc9dacc`; the VM hashes the candidate key with fixed derived data and returns `SHARE1` only on a match.
- QEMU's guest auto-shuts down after several minutes, so capture the seal and perform any guest command sequence promptly after boot. The VM used for the latest snapshot is currently powered off.

### Checkpoint (2026-12-08, paused at user's request)
- `unlock` validation details: derived 24-byte constant is `706d8ccef37c54cfb62c2a20726be0a0a05ead674fc9dacc`; the expected final SHA-256 prefix is `a05ead674fc9dacc`. The other fixed 16-byte input is `909b4bf8a529bfc84576f0bd238d1969`. The candidate desktop key is still unknown.
- Tested the BMP profile field directly (`9b1c56ea059c741bc30eafb40000ce29`), common hashes/derivations, raw 16-byte windows across the image/assets/EFI, and RGB/bitplane extractions; none passed the local validator.
- Decoded the 14 groups of four trailing Unicode symbols in `notes.txt`. Mapping space/tab/U+200B/U+200C to `0/1/2/3` yields `8a761b2fa7190a85aea252d64743` (14 bytes); this is an unconfirmed archive-token candidate, not a verified shard.
- The WAV DTMF code remains `146*24`. Its embedded comment flag and the BMP trailer flag are decoys.
- The guest field note is “The river tile shifts each boot; look to the green sky and the wire.” The latest desktop matrix overlay, decoded from the green/colored tile, yielded `0c228735b24f71ae81799df4f04a2c71`; it did not pass `unlock` and is not confirmed as the desktop key.
- Next steps when resuming: recover the valid desktop key from the green-channel/tile clue; unlock shard 1 with the then-current live seal; validate the Unicode archive token with `146*24`; then perform beacon claim, PoW, seal, vault, assemble, and redeem against port `30614`. Do not use `creds.txt`, and do not write the final challenge writeup until the user confirms the redeemed flag.
