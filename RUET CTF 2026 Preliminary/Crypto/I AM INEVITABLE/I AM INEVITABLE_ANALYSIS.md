# I AM INEVITABLE — Analysis

## Initial triage
- Challenge type: crypto, dynamic attachment.
- Flag format: `RUETCTF{...}`.
- Prompt describes a fractured transmission, torn invitation, bunker recording, and static reel; the likely solve combines data from the local attachment and shared roster archive, then uses the alignment console.
- Local files: `files/i_am_Iron_Man.zip` (~2.37 MB) and `files/gallery_pack.zip`.
- Console: `https://inevitable.ctfruetcsefest2k27.site`; shared archive URL is listed in `desc.txt`.

## Progress
- Read `solve.md` and challenge description. No flag has been submitted.
- Next: inspect archive metadata and contents; query the console's public interface and determine the intended cryptographic workflow.
- REA/Ghidra identified the stripped Go client's entry functions. `main.main` dispatches `peel`, `vm`, and `tag`; `peel` applies the byte transform above, then parses an envelope. The client embeds SHA-256/AES code and has helper routines for the inner stages.
- `ddakji_card.png` displays the assembly shapes, Player No. 456, “perfectly balanced / only one survives”; PNG metadata additionally says `rev1.0 cipher=AES-128-CBC iv=deadbeef0102030405060708090a0b0c pair=001+456`. Treat this as a clue to validate against the actual client/version, not as verified crypto parameters.
- The unwrapped outer envelope is two big-endian length-prefixed TLVs: 121-byte header and 2,087-byte body. The 121-byte header itself contains two TLV-encoded 8-element vectors plus `k=8`: x-coordinates `[237,188,151,250,55,125,239,82]`, y-values `[50,225,196,161,107,140,46,137]`.
- Interpolation over GF(256), reduction polynomial `0x11d`, recovers `rs_msg = 9a22f30bfabe04ca` (8 bytes). This is layer 1. The shared roster loop has 57 cards labelled `001,009,...,449`, stepping by 8; the separate reel is 24 frames of static and needs alignment/unmasking.
- The console HTML specifies `fingerprint`, `k1`, `k2`, `k3`, `w`, and `pin`, then a ring angle and acoustic frequency. Its endpoints are `/api/session/init`, `/ring.png`, `/carrier.wav`, and `/api/session/lock`. An empty init request returned `proof-of-progress mismatch` and created no session.
- Decoding `bunker_voicenote.ogg` as DTMF with `multimon-ng` yields PIN `7392485` (seven symbols). Whisper transcription was incoherent, consistent with the audio being tones rather than speech.
- The server-hosted gallery archive exactly matches the local archive entry-for-entry. The static reel is 24 frames; the frame average is uniform gray, so simple temporal averaging does not reveal its signal.
- Reversing `main.f2`/`main.f4` in the Go binary recovered the inner stream construction: a HMAC-SHA256 iterative generator, with key bytes XORed by `0x37` decoding to `I_AM_INEVITABLE!`; domains similarly decode to `sn4p_l1`, `sn4p_l2`, `sn4p_l3`, and `sn4p_fin`. `f4` XORs the generated stream with the supplied data. This is the client’s actual layer method, unlike the old AES-CBC metadata note.
- Resolved the exact expansion and verified it against `snap_client tag` for 3-byte, 32-byte, and 2,216-byte inputs: `PRK=HMAC-SHA256(master_key, seed)`, then `T_i=HMAC-SHA256(PRK, T_(i-1)||domain||byte(i))` with `T_0` empty and `i` starting at 1; stream is the concatenated `T_i` blocks, truncated to requested length. The previous-block bytes belong in the message while PRK remains fixed.
- Decrypting body layer 1 (`f4(0, rs_msg, body)`) yields a well-formed pair of length-prefixed values: a 36-byte metadata block followed by a 2,043-byte payload. The metadata itself contains length-prefixed ASCII values `"2"`, `"131594050487"`, and `"56009235625"`; these are the Rev 2 discrete-log parameters or public values and will be identified next.
- The layer-1 values are Rev 2 marker `2`, prime modulus `p=131594050487`, and public value `2^x mod p=56009235625`. Solving the discrete log base 2 gives `x=4060397769=0xf204c0c9`; minimal big-endian bytes `x_bytes=f204c0c9` decrypt the next payload successfully.
- Decrypting the 2,043-byte payload with `x_bytes` reveals a 1,887-byte metadata vector followed by a 148-byte blob. The vector contains 64 length-prefixed 25-digit weights and a length-prefixed 27-digit target `132311503584831361239493392`. BKZ-40 solves the low-density subset sum; selected zero-based weight indices are `[2,3,4,5,9,12,14,16,19,20,22,23,25,26,28,29,30,33,34,35,36,37,38,39,40,42,43,44,46,50,53,55,57,58,59,61,62]` (37 ones). This is the 64-bit `sub`; the exact byte representation still needs validation.
- The raw 64-byte vector (`00`/`01` per weight, in listed order) is confirmed: applying layer 3 reveals two length-prefixed values, a 12-byte nonce and a 128-byte AES-GCM ciphertext-plus-tag. The proof fingerprint is `b6e0972d71c9ebbbfe8ab2554212794264929bdd92de37c11c8669e23a763e1a`.
- Roster scan found a single exception: `player_230.png` is a photo card while the other 455 stills use the numbered template. This makes `k3=230` a strong candidate for “Victor Player #”; the independently suggested Josephus result from step 8 is `142`, so I am validating which clue the console expects before treating either as final.
