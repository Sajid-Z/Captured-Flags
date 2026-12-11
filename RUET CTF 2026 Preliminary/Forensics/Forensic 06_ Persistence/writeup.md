---
title: "Forensic 06: Persistence"
ctf: "RUET CTF 2026 Preliminary"
date: 2026-12-08
category: forensics
difficulty: medium
points: 500
flag_format: "RUETCTF{full\\path\\to\\filename.ext_IP_PORT}"
author: "AVENGERS"
---

# Forensic 06: Persistence

## Summary

Inspecting `r.hasan`'s `NTUSER.DAT` registry hive reveals a `Run` persistence entry (`rulebook`) pointing to `C:\Users\r.hasan\AppData\LocalLow\Microsoft\Windows Securtiy\WindowsUpdate.exe` (note the deliberate typo `Securtiy`). Disassembling the 7.5 KB x86-64 PE payload reveals Metasploit `reverse_tcp` shellcode connecting to `10.29.33.81:5555`.

## Solution

### Step 1: Identify the Persistence Key in `NTUSER.DAT`

Extract `Users/r.hasan/NTUSER.DAT` (inode `105308-128-4` on the NTFS partition at sector `104448`) and inspect `\Software\Microsoft\Windows\CurrentVersion\Run`:

```bash
icat -o 104448 /tmp/win11.raw 105308-128-4 > rhasan_NTUSER.DAT
```

Querying the `Run` key with `regipy` shows the attacker's persistence entry:

```text
rulebook = C:\Users\r.hasan\AppData\LocalLow\Microsoft\Windows Securtiy\WindowsUpdate.exe
```

### Step 2: Extract `WindowsUpdate.exe` and Recover C2 IP/Port

Extract `C:\Users\r.hasan\AppData\LocalLow\Microsoft\Windows Securtiy\WindowsUpdate.exe` (inode `105461-128-4`) and parse the `movabs r12, <sockaddr_in>` (`0x49 0xBC 0x02 0x00`) sequence at file offset `0x1af0` (VA `0x1400050f0`):

```bash
icat -o 104448 /tmp/win11.raw 105461-128-4 > WindowsUpdate.exe
```

```python
import socket
import struct
from regipy.registry import RegistryHive

hive = RegistryHive("rhasan_NTUSER.DAT")
run_key = hive.get_key(r"\Software\Microsoft\Windows\CurrentVersion\Run")
persist_path = next(v.value for v in run_key.iter_values() if v.name == "rulebook")

data = open("WindowsUpdate.exe", "rb").read()
idx = data.index(b"\x49\xbc\x02\x00")
port = struct.unpack(">H", data[idx + 4 : idx + 6])[0]
ip = socket.inet_ntoa(data[idx + 6 : idx + 10])

print(f"RUETCTF{{{persist_path}_{ip}_{port}}}")
```

Output:
```text
RUETCTF{C:\Users\r.hasan\AppData\LocalLow\Microsoft\Windows Securtiy\WindowsUpdate.exe_10.29.33.81_5555}
```

## Flag

```
RUETCTF{C:\Users\r.hasan\AppData\LocalLow\Microsoft\Windows Securtiy\WindowsUpdate.exe_10.29.33.81_5555}
```
