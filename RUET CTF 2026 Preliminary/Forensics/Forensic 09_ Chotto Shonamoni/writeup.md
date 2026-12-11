---
title: "Forensic 09: Chotto Shonamoni"
ctf: "RUET CTF 2026 Preliminary"
date: 2026-12-08
category: forensics
difficulty: medium
points: 500
flag_format: "RUETCTF{...}"
author: "AVENGERS"
---

# Forensic 09: Chotto Shonamoni

## Summary

Enumerating non-system files created across user profiles on the Windows 11 VDI locates `C:\Users\svc-backup\Documents\s3cr3t.txt` (MFT record `133478-128-3`). Although its visible contents are decoy text, the lines end with trailing spaces and tabs created by `stegsnow` with compression (`-C`) and ICE encryption using an empty passphrase (`-p ""`), which directly reveals the flag.

## Solution

### Step 1: Locate and Extract `s3cr3t.txt`

With `Windows11.vdi` exposed read-only at `/tmp/win11.raw` (main NTFS partition at sector `104448`), inspect `C:\Users\svc-backup\Documents\` (parent inode `109006`) and extract `s3cr3t.txt` (inode `133478-128-3`):

```bash
fls -o 104448 -r -p /tmp/win11.raw 109006 | grep -i 's3cr3t'
# r/r 133478-128-3: Documents/s3cr3t.txt

icat -o 104448 /tmp/win11.raw 133478-128-3 > s3cr3t.txt
```

### Step 2: Decode the Trailing Whitespace with `stegsnow`

Inspecting the raw bytes of `s3cr3t.txt` shows trailing tabs (`\t`) and 0–7 spaces per line — the signature of `stegsnow` (SNOW whitespace steganography). Passing both `-C` (compression) and `-p ""` (empty passphrase for ICE decryption) extracts the flag:

```bash
stegsnow -C -p "" s3cr3t.txt
```

Output:
```text
Warning: an empty password is being used
RUETCTF{Sh1tk44l_3r_ch0t0_fl4g}
```

## Flag

```
RUETCTF{Sh1tk44l_3r_ch0t0_fl4g}
```
