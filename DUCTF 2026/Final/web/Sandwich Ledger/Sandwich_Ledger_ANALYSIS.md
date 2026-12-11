# Sandwich Ledger — Analysis

## Target
https://sandwich-ledger-0f620277749f.inst.ductf.com  (Flask/gunicorn, MongoDB)

## Endpoints
- POST /api/invitations {recipient} -> {id (ObjectId), issued_at}  (public invitation, +1 counter)
- POST /api/intake/flush {}          -> one-time "sync"
- POST /api/claim {id}               -> {released, flag, role} if id matches registrar invitation

## Key hint (/archive/object-id)
12-byte BSON ObjectId = 4B unix seconds (BE) + 5B process (fixed) + 3B counter (BE, +1 per ObjectId).
Public invitations, internal (registrar) invitations, and audit rows SHARE one generator/counter.
"A missing delivery can sit between two entries you create yourself."

## Observations
- Process bytes fixed: c8e9873cb0
- Each public issue increments counter by exactly 1 (176 rapid requests -> +176, no jump during active window).
- The registrar's internal (flag) invitation was created ONCE in the background during an idle window,
  consuming counter abf0c0 between two of my public issues (bf @ t=1792981754 and c1 @ t=1792981805).

## Exploit
Counter of the missing registrar invite = abf0c0 (the single skipped counter).
Timestamp unknown within ~51s idle window -> brute force seconds.
  id = <ts_hex(4B)> + c8e9873cb0 + abf0c0
Hit at ts = 0x6adebb00 (1792981824):
  id = 6adebb00c8e9873cb0abf0c0

## Flag
DUCTF{shar3d_0Bj3ct1d_C0UnteR5_R3V34l_7H3_Re615tr4r_1Nv1te}
