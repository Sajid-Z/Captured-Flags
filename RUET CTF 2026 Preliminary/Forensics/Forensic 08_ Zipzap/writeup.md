---
title: "Forensic 08: Zipzap"
ctf: "RUET CTF 2026 Preliminary"
date: 2026-12-08
category: forensics
difficulty: medium
points: 500
flag_format: "RUETCTF{...}"
author: "AVENGERS"
---

# Forensic 08: Zipzap

## Summary

The downloaded archive `C:\Users\r.hasan\Downloads\finale-vault.zip` contains 600 grayscale JPEGs encrypted with ZipCrypto, most stored uncompressed (`Store`). A known-plaintext attack with `bkcrack` using the 12-byte JPEG JFIF header decrypts the archive, after which timestamp/attribute outlier analysis isolates `420.jpg` and `stegseek` cracks its `steghide` passphrase (`crabwalk`) to reveal the flag.

## Solution

### Step 1: Extract `finale-vault.zip` and Break ZipCrypto via Known Plaintext

Extract `C:\Users\r.hasan\Downloads\finale-vault.zip` (inode `108974-128-4` on the NTFS partition at sector `104448`):

```bash
icat -o 104448 /tmp/win11.raw 108974-128-4 > finale-vault.zip
```

Because `finale-vault/100.jpg` is `Store`-compressed with `ZipCrypto`, we can recover the internal ZipCrypto keys using `bkcrack` and the standard 12-byte JPEG JFIF header (`FF D8 FF E0 00 10 4A 46 49 46 00 01`), then write an unencrypted archive:

```bash
printf '\xff\xd8\xff\xe0\x00\x10\x4a\x46\x49\x46\x00\x01' > jfif_hdr.bin
bkcrack -C finale-vault.zip -c finale-vault/100.jpg -p jfif_hdr.bin -o 0
# Keys: 482b1508 ed0382ea bef3c1d6

bkcrack -C finale-vault.zip -k 482b1508 ed0382ea bef3c1d6 -D unlocked.zip
7z x -y unlocked.zip -ounlocked
```

### Step 2: Isolate the Outlier Image and Crack `steghide`

Inspecting ZIP entry metadata across the 600 JPEGs shows 599 files dated `2025-06-30` with `external_attr=128`, while `finale-vault/420.jpg` has timestamp `2026-11-30 23:42:32` and `external_attr=32`:

```python
import zipfile

with zipfile.ZipFile("finale-vault.zip") as z:
    for info in z.infolist():
        if info.date_time[0] != 2025 and not info.is_dir():
            print(info.filename, info.date_time, info.external_attr)
# finale-vault/420.jpg (2026, 11, 30, 23, 42, 32) 32
```

Crack the `steghide` passphrase on `420.jpg` with `stegseek`:

```bash
stegseek unlocked/finale-vault/420.jpg /usr/share/wordlists/rockyou.txt flag.txt
cat flag.txt
```

Output:
```text
[i] Found passphrase: "crabwalk"
[i] Original filename: "flag.txt".
[i] Extracting to "flag.txt".

RUETCTF{y0u_h4v3_4_5h4rp_3y3}
```

## Flag

```
RUETCTF{y0u_h4v3_4_5h4rp_3y3}
```
