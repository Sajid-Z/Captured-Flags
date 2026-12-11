---
title: "Forensic 04: First Infiltration"
ctf: "RUET CTF 2026 Preliminary"
date: 2026-12-08
category: forensics
difficulty: medium
points: 319
flag_format: "RUETCTF{username_full\\path\\to\\filename.ext}"
author: "AVENGERS"
---

# Forensic 04: First Infiltration

## Summary

The user `r.hasan` received a phishing email via MailHog carrying a macro-enabled Word document (`rulebook.docm`) and opened it from `C:\Users\r.hasan\Documents\rulebook.docm`. Despite ~150 decoy `.docm` files with synchronized timestamps in the same folder, NTFS metadata (`:Zone.Identifier` ADS and Word lockfile `~$lebook.docm`), MailHog cache, and VBA macro inspection with `olevba` pinpoint `rulebook.docm` as the initial access payload containing x64 reverse-TCP shellcode (`10.29.33.81:4444`).

## Solution

### Step 1: Isolate `rulebook.docm` Among Decoy Documents

Listing `C:\Users\r.hasan\Documents\` on the main NTFS partition (offset sector `104448`) shows ~150 `.docm` files whose timestamps were intentionally synced to match `rulebook.docm` (confirmed by a `Set-AllFileTimes.ps1` script block in `Microsoft-Windows-PowerShell%4Operational.evtx`). However, `rulebook.docm` stands out immediately via three forensic artifacts:

1. **NTFS Alternate Data Stream:** `Documents/rulebook.docm:Zone.Identifier` (inode `120552-128-9`) — the only `.docm` file marked as downloaded/saved from an external source.
2. **Microsoft Word Lockfile:** `Documents/~$lebook.docm` (inode `133113-128-1`) — proving `rulebook.docm` was opened in Word by `r.hasan`.
3. **Email Delivery:** Cached MailHog API response `Users/r.hasan/AppData/Local/Google/Chrome/User Data/Default/Cache/Cache_Data/f_000091` contains an email from `Blake <blake@ruetctf.com>` to `R Hasan <r.hasan@ruetctf.com>` (`Subject: Can you review this?`) with `rulebook.docm` attached.

### Step 2: Inspect the Malicious VBA Macro

Extract `C:\Users\r.hasan\Documents\rulebook.docm` (inode `120552-128-4`) and analyze its VBA macros with `olevba`:

```bash
icat -o 104448 /tmp/win11.raw 120552-128-4 > rulebook.docm
olevba rulebook.docm
```

`ThisDocument.cls` defines an `AutoOpen` macro that allocates RWX memory with `VirtualAlloc`, copies an x64 `ws2_32` reverse-TCP shellcode array (`10.29.33.81:4444`, encoded at bytes `2, 0, 17, 92, 10, 29, 33, 81`) via `RtlMoveMemory`, and executes it via `CreateThread`, granting initial access under user `r.hasan`.

```python
username = "r.hasan"
path = r"C:\Users\r.hasan\Documents\rulebook.docm"
print(f"RUETCTF{{{username}_{path}}}")
```

Output:
```text
RUETCTF{r.hasan_C:\Users\r.hasan\Documents\rulebook.docm}
```

## Flag

```
RUETCTF{r.hasan_C:\Users\r.hasan\Documents\rulebook.docm}
```
