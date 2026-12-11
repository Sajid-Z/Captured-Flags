---
title: "Forensic 02: The Forgotten Answers"
ctf: "RUET CTF 2026 Preliminary"
date: 2026-12-08
category: forensics
difficulty: easy
points: 0
flag_format: "RUETCTF{username_ans1_ans2_ans3}"
author: "AVENGERS"
---

# Forensic 02: The Forgotten Answers

## Summary

Windows 10/11 stores local account password-recovery security questions and their plaintext answers as a UTF-16LE JSON blob in the `SAM` registry hive under `\SAM\Domains\Account\Users\<RID>\ResetData`. Extracting `Windows/System32/config/SAM` from the VDI and parsing `ResetData` for RID `000003E9` (`r.hasan`) immediately recovers all three answers.

## Solution

### Step 1: Extract the `SAM` Hive

With `Windows11.vdi` exposed read-only at `/tmp/win11.raw` (main NTFS partition at sector `104448`), extract `Windows/System32/config/SAM` (inode `101295-128-4`):

```bash
icat -o 104448 /tmp/win11.raw 101295-128-4 > SAM
```

### Step 2: Parse `ResetData` from the `SAM` Hive

Iterate over `\SAM\Domains\Account\Users\*` in `SAM` using `regipy` to locate any account with a `ResetData` value, decode it from UTF-16LE JSON, and assemble the flag:

```python
import json
from regipy.registry import RegistryHive

hive = RegistryHive("SAM")

# RID 0x000003E9 (1001) corresponds to local user "r.hasan"
key = hive.get_key(r"\SAM\Domains\Account\Users\000003E9")
for v in key.iter_values(as_json=False, trim_values=False):
    if v.name == "ResetData":
        raw = v.value if isinstance(v.value, bytes) else bytes.fromhex(v.value)
        data = json.loads(raw.decode("utf-16-le").rstrip("\x00"))
        for i, q in enumerate(data["questions"], 1):
            print(f"Q{i}: {q['question']} -> {q['answer']}")
        answers = "_".join(q["answer"] for q in data["questions"])
        print(f"\nRUETCTF{{r.hasan_{answers}}}")
```

Output:
```text
Q1: What is the first name of your oldest cousin? -> rcf
Q2: What is the name of the city where you were born? -> Melbourne
Q3: What was your first pet's name? -> shuzi

RUETCTF{r.hasan_rcf_Melbourne_shuzi}
```

## Flag

```
RUETCTF{r.hasan_rcf_Melbourne_shuzi}
```
