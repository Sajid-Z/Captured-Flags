# The Cook Who Only Grunts — Analysis

## 2026-10-22

- Read `desc.txt`: the service accepts arbitrary encrypted "tins" and produces a single positive response only when the decrypted slip "reads clean".
- This is strongly suggestive of a plaintext-validity oracle, most likely CBC padding validation. Next step is protocol reconnaissance against the provided CTF endpoint.
- Protocol reconnaissance confirmed it: the issued 96-byte ciphertext returns `1`; modifying its final byte returns `0`. The service is a CBC padding oracle and the ciphertext consists of a 16-byte IV plus five 16-byte ciphertext blocks.
- Plan: decrypt each ciphertext block using a crafted two-block ciphertext (`modified previous block || target block`) and the validity bit, batching each set of 256 byte guesses on one persistent TLS connection.
- Recovery completed. Each target block was paired with a controlled predecessor; for padding length `p`, solved suffix bytes were set to decrypt as `p`, and the valid predecessor-byte guess revealed the intermediate byte. The final-byte `0x01` ambiguity was filtered by toggling its neighbour.
- Decrypted padded plaintext: `DUCTF{7h3_c4nte3n_C00k_f11ps_0N3_Bl0Ck_0F_CHa_4ND_5P01ls_7h3_pot}` followed by fifteen `0x0f` bytes. This is valid PKCS#7 padding, leaving the flag shown above.
- `solve.py` is the reusable batched TLS oracle solver. It stores per-block progress in generated `recovered.txt` while running.
