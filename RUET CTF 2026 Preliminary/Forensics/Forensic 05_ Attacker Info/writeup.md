---
title: "Forensic 05: Attacker Info"
ctf: "RUET CTF 2026 Preliminary"
date: 2026-12-08
category: forensics
difficulty: medium
points: 500
flag_format: "RUETCTF{IP_PORT}"
author: "AVENGERS"
---

# Forensic 05: Attacker Info

## Summary

The initial-access payload `C:\Users\r.hasan\Documents\rulebook.docm` (identified in Forensic 04) contains an `AutoOpen` VBA macro that injects x64 Metasploit `reverse_tcp` shellcode into memory. Extracting and parsing the `sockaddr_in` structure embedded in the shellcode array yields the attacker's IP (`10.29.33.81`) and port (`4444`).

## Solution

### Step 1: Extract VBA Macro Shellcode from `rulebook.docm`

Extract `C:\Users\r.hasan\Documents\rulebook.docm` (inode `120552-128-4` on the NTFS partition at sector `104448`) and dump its VBA macro with `olevba`:

```bash
icat -o 104448 /tmp/win11.raw 120552-128-4 > rulebook.docm
olevba rulebook.docm
```

In `ThisDocument.cls`, the `Auto_Open` subroutine defines three constants (`ibtbbadjpbpro = 2`, `cxifmgkj = 1`, `aomyiedpqpw = 0`) and a byte array `inlinnboicdhfbggh` containing x64 `ws2_32` reverse-TCP shellcode.

### Step 2: Decode the `sockaddr_in` Endpoint

Locate the `movabs r12, <sockaddr_in>` instruction (`0x49 0xBC`) followed by `0x02 0x00` (`AF_INET`), the 2-byte big-endian port, and the 4-byte IPv4 address:

```python
import re
import socket
import struct
import subprocess

vba = subprocess.check_output(["olevba", "rulebook.docm"], text=True, errors="ignore")

# Substitute the obfuscated integer constants
vba = vba.replace("ibtbbadjpbpro", "2").replace("cxifmgkj", "1").replace("aomyiedpqpw", "0")
m = re.search(r"inlinnboicdhfbggh\s*=\s*Array\((.*?)\)", vba, re.S)
nums = [int(x) for x in re.findall(r"\d+", m.group(1))]
sc = bytes(nums)

# Find movabs r12, <sockaddr_in> (49 bc 02 00 <port_be:2> <ip:4>)
idx = sc.index(b"\x49\xbc\x02\x00")
port = struct.unpack(">H", sc[idx + 4 : idx + 6])[0]
ip = socket.inet_ntoa(sc[idx + 6 : idx + 10])

print(f"RUETCTF{{{ip}_{port}}}")
```

Output:
```text
RUETCTF{10.29.33.81_4444}
```

## Flag

```
RUETCTF{10.29.33.81_4444}
```
