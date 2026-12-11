# notekeeper — analysis

## Initial review — 2026-10-22

- The challenge source contains a seeded administrator note at ID `0`; its body is `RCTF_FLAG`.
- `/export?ids=...` authenticates the requester, but only verifies ownership of the **first** supplied ID. It then serializes every existing requested note with no per-item authorization check.
- Exploit plan: log in as a non-admin user, create a note to obtain an owned ID, then request `/export?ids=<owned-id>,0` to disclose the administrator note.
- Live target is reachable and presents the login form expected from source.

## Live validation — 2026-10-22

- Logged in as `audit`, created note ID `1`, then requested `/export?ids=1,0`.
- The target returned the owned note and the protected `admin` note, confirming the broken object-level authorization.
- Recovered flag: `DUCTF{expoR7_0nlY_cHecks_7He_f1rs7_Note_id}`.
- User confirmed the submission was accepted (AC).
