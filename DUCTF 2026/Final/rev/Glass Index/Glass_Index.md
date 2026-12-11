===============================================================================
DUCTF 2026 - Glass Index Writeup
Category: Reverse Engineering
Points: 500
Author: Tauseef
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
An archivist vanished, leaving a thousand scattered pages and a lens of uncertain purpose. Somewhere among the fragments, a secret remains whole.

Flag format: `DUCTF{...}`

FILES PROVIDED:
--------------
- lens.exe
- receipt.bin
- folios/ (folio_0000.txt through folio_041f.txt, 1,056 files)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE
   
   Extracting the challenge archive yielded:
   - `lens.exe`: 32-bit Windows console executable (PE32, i386, stripped).
   - `receipt.bin`: 58-byte binary artifact with `"GLASS001"` magic header.
   - `folios/`: 1,056 text files (`folio_0000.txt` to `folio_041f.txt`), each
     exactly 199,044 (`0x30984`) bytes consisting of a 4-line 388-byte ASCII
     header followed by 2,048 rows of 96 hex characters (48 bytes per row).

2. DISASSEMBLING LENS.EXE AND THE BOOTSTRAP CHECK
   
   Disassembling `lens.exe` (`0x409730` - `0x40a11b`) revealed custom SHA-256
   routines (`0x4097b6`, `0x4099ee`, `0x409aad`) and `main` at `0x409b20`.
   The CLI expects `<decimal-folio-id>` (`0..1055`) and `<64-hex-token>` (32
   bytes).
   
   When `folio_id == 0` (`0x409c80`), `lens.exe` copies the 32-byte token into
   eight 32-bit little-endian words `state[0..7]` and applies a 128-round ARX
   transformation (`i = 0..127`, `step = i + 1`):
   - `ebx = (((step * 0x9e3779b9) & 0xffffffff) ^ state[step & 7]) + state[i & 7]`
   - `state[i & 7] = rol32(ebx & 0xffffffff, (i % 31) + 1)`
   
   The resulting 32-byte state is compared against a static target at `0x40b028`
   (immediately following `"B00TGLS1"` in `.data`):
   `efd28e323ad7751acda36a91d92d57a504347f8852a980095e00afcd002b83fb`
   
   Inverting the 128 rounds from `i = 127` down to `0` recovered the initial
   32-byte bootstrap token for `folio_0000.txt`:
   `token0 = c1d79e4268ab35f090b2e6cd7419af835de0b4c9672158faab630de412f98756`

3. FOLIO RECORD DECRYPTION AND SEAL AUTHENTICATION
   
   For a given `(folio_id, token)`, `lens.exe` performs the following pipeline:
   - Computes `row_hash = SHA256("row/v1" || token || le16(folio_id))` and
     selects `row_idx = uint32_le(row_hash[0..3]) & 0x7ff` (`0..2047`).
   - Hashes the entire 199,044-byte folio file excluding the 97-byte selected
     row into `page_hash = SHA256(folio_prefix || folio_suffix)`.
   - Generates a 48-byte keystream `mask` by concatenating:
     - `SHA256("ink/v1" || token || page_hash || le16(folio_id) || 0x00)` (32 B)
     - `SHA256("ink/v1" || token || page_hash || le16(folio_id) || 0x01)[:16]` (16 B)
   - XORs the 48-byte row record with `mask` to obtain `plain[0..47]`.
   - Authenticates the record by checking:
     `plain[36..47] == SHA256("seal/v1" || token || page_hash || plain[0..35])[0..11]`
   - Derives the step transition digest:
     `walk_hash = SHA256("walk/v1" || token || page_hash || plain[0..47])`

4. TRAVERSING THE 1,056-STEP LINKED CHAIN
   
   Inspecting the decrypted 48-byte `plain` record for `folio_0000.txt` (row
   1499) revealed its internal structure:
   - `plain[0..1]`: `uint16_le` `next_folio_id` (`0x0122` = 290)
   - `plain[2..3]`: `uint16_le` `step_idx` (`0x0000` = 0)
   - `plain[4..35]`: 32-byte `payload` shard
   - `plain[36..47]`: 12-byte `seal`
   
   Using `walk_hash` as the next 32-byte `token` and `next_folio_id` as the
   next folio index walked all 1,056 folios in a single unbroken chain from
   `step_idx = 0` (`folio_0000.txt`) to `step_idx = 1055` (`folio_02f6.txt`,
   where `next_folio_id = 0xffff`), with every single seal authenticating.

5. RECONSTRUCTING THE FLAG FROM THE 1,056 SHARDS
   
   XORing all 1,056 32-byte `payload` shards together produced a 32-byte buffer
   whose bytes were all `< 0x70`, indicating the XOR of three 32-byte ASCII
   blocks. Grouping the 1,056 shards by `step_idx % 3` (`k = 0, 1, 2`) and
   XOR-reducing each stream directly yielded the three 32-byte flag blocks:
   - Stream `k = 0`: `DUCTF{1056_gl4ss_sh4rds_0n3_unbr`
   - Stream `k = 1`: `0k3n_thr34d_r3st0r3_th3_l0st_1nd`
   - Stream `k = 2`: `3x}\x00...`

TOOLS USED:
-----------
- objdump / rabin2 (PE32 static disassembly and section inspection)
- Python 3 (`hashlib`, `struct` solver script)

FLAG: DUCTF{1056_gl4ss_sh4rds_0n3_unbr0k3n_thr34d_r3st0r3_th3_l0st_1nd3x}

