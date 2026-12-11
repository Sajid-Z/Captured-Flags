# Glass Index - Challenge Analysis

## 1. Challenge Overview
- **Challenge:** Glass Index
- **Category:** Reverse Engineering (500 pts)
- **Author:** Tauseef
- **Description:** "An archivist vanished, leaving a thousand scattered pages and a lens of uncertain purpose. Somewhere among the fragments, a secret remains whole."
- **Google Drive Link:** `https://drive.google.com/file/d/1VOWMlSvsw8ql1MJguOoYgnBArHZjDdP7/view?usp=sharing`

## 2. Initial Triage & File Acquisition
- Downloaded `archive.bin` (124,360,704 bytes, ZIP archive).
- Extracted contents:
  - `lens.exe`: PE32 executable for MS Windows 4.00 (console), Intel i386, 51,712 bytes.
  - `receipt.bin`: 58-byte binary file starting with magic `GLASS001` (`474c415353303031`), followed by 50 bytes.
  - `folios/`: 1,056 text files (`folio_0000.txt` to `folio_041f.txt`, each `0x30984` = 199,044 bytes: 388-byte header + 2,048 rows of 96 hex chars + newline).

## 3. Reverse Engineering `lens.exe`
- `main` (`0x409b20`) takes `<decimal-folio-id>` (`0..1055`, i.e., `0..0x41f`) and `<64-hex-token>` (decoded to 32 bytes `token`).
- **Bootstrap Check (`folio_id == 0` at `0x409c80`):**
  - Copies `token` into 8 little-endian 32-bit words `state[0..7]`.
  - Runs a 128-round ARX permutation (`i = 0..127`, `step = i + 1`):
    - `ebx = (((step * 0x9e3779b9) & 0xffffffff) ^ state[step & 7]) + state[i & 7]`
    - `state[i & 7] = rol32(ebx & 0xffffffff, (i % 31) + 1)`
  - Compares final `state` against 32 bytes at `0x40b028` (after `"B00TGLS1"` magic at `0x40b020`).
  - Inverting this 128-round permutation from `i = 127` down to `0` yields the bootstrap token for `folio_0000.txt`:
    `token0 = c1d79e4268ab35f090b2e6cd7419af835de0b4c9672158faab630de412f98756`
- **Folio Record Decryption & Verification (`0x409be1`):**
  - `row_hash = SHA256("row/v1" || token || le16(folio_id))`
  - `row_idx = uint32_le(row_hash[0..3]) & 0x7ff`
  - `page_hash = SHA256(folio_bytes_without_selected_row)`
  - `mask = SHA256("ink/v1" || token || page_hash || le16(folio_id) || 0x00) || SHA256("ink/v1" || token || page_hash || le16(folio_id) || 0x01)[:16]` (48 bytes)
  - `plain = record_bytes ^ mask` (48 bytes)
  - `seal = SHA256("seal/v1" || token || page_hash || plain[:36])[:12]`
  - Verifies `seal == plain[36:48]`.
  - Computes `walk_hash = SHA256("walk/v1" || token || page_hash || plain[:48])` and `fingerprint = SHA256(plain[:48] || walk_hash)[:16]`.

## 4. Traversing the Linked Folio Chain & Recovering the Flag
- Each decrypted 48-byte `plain` record has the layout:
  - `plain[0:2]`: `uint16_le` `next_folio_id` (`0x0000..0x041f`, terminating with `0xffff` at step 1055).
  - `plain[2:4]`: `uint16_le` `step_idx` (`0..1055`).
  - `plain[4:36]`: 32-byte `payload` shard.
  - `plain[36:48]`: 12-byte `seal`.
- Starting at `(folio_id = 0, token = token0)` and advancing via `(next_folio_id, walk_hash)` visits all 1,056 folios in a single unbroken Hamiltonian chain of 1,056 steps (`s = 0..1055`), with every record passing seal authentication.
- Observing that the XOR sum of all 1,056 32-byte `payload` shards had all bytes `< 0x70` (characteristic of XORing ASCII blocks), grouping the 1,056 step payloads by `s % 3` (`k = 0, 1, 2`) and XOR-reducing each stride-3 stream yields the 3 consecutive 32-byte blocks of the flag:
  - `k = 0` (`steps[0::3]`): `DUCTF{1056_gl4ss_sh4rds_0n3_unbr`
  - `k = 1` (`steps[1::3]`): `0k3n_thr34d_r3st0r3_th3_l0st_1nd`
  - `k = 2` (`steps[2::3]`): `3x}\x00...`

## 5. Recovered Flag
`DUCTF{1056_gl4ss_sh4rds_0n3_unbr0k3n_thr34d_r3st0r3_th3_l0st_1nd3x}`
