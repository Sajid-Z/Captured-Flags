===============================================================================
RUET CTF 2026 Preliminary - Forensic 07: Unknown Download
Category: Forensics
Points: 500
Author: AVENGERS
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
Investigate evidence of a suspicious file download and identify the original
URL, downloaded file, and full path on the compromised workstation.

Flag format: `RUETCTF{url_full\\file\\path\\filename.ext}`

FILES PROVIDED:
---------------
- `RUET-CTF-Windows.7z`, the shared Windows evidence archive used for Forensic
  00–10. It contains the `Windows11.vdi` disk image.

SOLUTION:
---------

1. LOCATE THE DOWNLOAD AND ITS ALTERNATE DATA STREAM

   The NTFS partition begins at sector `104448`. Recursively listing it with
   Sleuth Kit reveals the downloaded archive and its `Zone.Identifier` stream:

   ```bash
   fls -o 104448 -r -p /tmp/win11.raw | rg 'Users/r\.hasan/Downloads/finale-vault\.zip'
   ```

   The results identify `Users/r.hasan/Downloads/finale-vault.zip` as inode
   `108974-128-4` and its `Zone.Identifier` stream as `108974-128-10`. Read the
   stream directly:

   ```bash
   icat -o 104448 /tmp/win11.raw 108974-128-10
   ```

   The stream contains:

   ```text
   [ZoneTransfer]
   ZoneId=3
   ReferrerUrl=https://anonfile.co/9IRV4i0Uvta1VQV
   HostUrl=https://<signed Cloudflare R2 object URL>
   ```

   `ReferrerUrl` gives the original download page. `HostUrl` is the signed
   storage URL used after the file host redirected the request.

2. CORROBORATE THE URL AND FULL PATH IN EDGE HISTORY

   The Edge `History` database is inode `105946-128-3`. It records a completed
   download with both `current_path` and `target_path` set to
   `C:\Users\r.hasan\Downloads\finale-vault.zip`. Its `downloads_url_chains`
   table records the original page, an intermediate download endpoint, and the
   signed R2 URL. The original page matches the ADS `ReferrerUrl`.

   The database can be queried in memory without writing another evidence
   file:

   ```python
   import sqlite3
   import subprocess

   raw = subprocess.check_output([
       "icat", "-o", "104448", "/tmp/win11.raw", "105946-128-3"
   ])
   db = sqlite3.connect(":memory:")
   db.deserialize(raw)

   print(db.execute(
       "SELECT current_path, target_path, referrer, tab_url "
       "FROM downloads WHERE id = 1"
   ).fetchone())
   print(db.execute(
       "SELECT chain_index, url FROM downloads_url_chains "
       "WHERE id = 1 ORDER BY chain_index"
   ).fetchall())
   ```

3. BUILD THE FLAG

   Combining the original page URL from the ADS and browser history with the
   full Windows path gives:

   ```text
   RUETCTF{https://anonfile.co/9IRV4i0Uvta1VQV_C:\Users\r.hasan\Downloads\finale-vault.zip}
   ```

TOOLS USED:
-----------
- Sleuth Kit (`fls`, `icat`)
- Python `sqlite3`

FLAG: RUETCTF{https://anonfile.co/9IRV4i0Uvta1VQV_C:\Users\r.hasan\Downloads\finale-vault.zip}
