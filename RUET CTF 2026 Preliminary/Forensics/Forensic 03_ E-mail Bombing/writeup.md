---
title: "Forensic 03: E-mail Bombing"
ctf: "RUET CTF 2026 Preliminary"
date: 2026-12-08
category: forensics
difficulty: easy
points: 0
flag_format: "RUETCTF{something_secret}"
author: "AVENGERS"
---

# Forensic 03: E-mail Bombing

## Summary

Inspecting `r.hasan`'s Chrome browsing history reveals visits to a local MailHog webmail server (`http://192.168.56.1:8025/`). Extracting Chrome's `Cache_Data` recovers the cached MailHog API JSON responses containing the 100-message email flood, inside which message #64 hides the Base64-encoded flag.

## Solution

### Step 1: Identify Webmail Activity in Chrome History

Querying `Users/r.hasan/AppData/Local/Google/Chrome/User Data/Default/History` (inode `117642-128-3` on the NTFS partition at sector `104448`) shows repeated visits to MailHog:

```text
[1] MailHog | http://192.168.56.1:8025/
[7] MailHog | http://192.168.56.1:8025/#
```

### Step 2: Extract Chrome Cache and Recover the Hidden Message

Extract `Users/r.hasan/AppData/Local/Google/Chrome/User Data/Default/Cache/Cache_Data/f_00004c` (inode `120034-128-3`), which holds the cached MailHog `/api/v2/messages` JSON response (`2026-12-02T23:39:17-08:00`), then parse the messages and Base64-decode the outlier payload in message #64:

```bash
icat -o 104448 /tmp/win11.raw 120034-128-3 > f_00004c.json
```

```python
import base64
import json
import re

with open("f_00004c.json", "r", encoding="utf-8", errors="ignore") as f:
    data = json.load(f)

for item in data["items"]:
    body = item.get("Content", {}).get("Body", "")
    # MailHog message #64 ("Weekly summary") contains a Base64-encoded flag
    for token in re.findall(r"[A-Za-z0-9+/]{24,}={0,2}", body):
        try:
            decoded = base64.b64decode(token).decode("utf-8")
            if decoded.startswith("RUETCTF{"):
                print(decoded)
        except Exception:
            pass
```

Output:
```text
RUETCTF{Ma1l_S3cr3ts_4r3_n0t_s0_s3cur3}
```

## Flag

```
RUETCTF{Ma1l_S3cr3ts_4r3_n0t_s0_s3cur3}
```
