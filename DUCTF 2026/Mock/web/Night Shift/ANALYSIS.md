# Night Shift — Analysis

## 2026-10-22 (initial recon)

- Read `desc.txt` and the workspace solving rules in `solve.md`.
- The login UI sends JSON to `POST /api/enter` with `username` and `password`.
- The description explicitly signals a timing side channel: incorrect and partially correct credential inputs receive the same visible rejection but take distinguishable server-side paths.
- No credentials from `creds.txt` will be used.

## Next

- A reused HTTP connection establishes a roughly 0.30 s failure baseline; new connections add approximately 0.6 s of setup latency. Measurements must therefore use warmed persistent connections.
- Responses are deliberately uniform for malformed and ordinary JSON inputs: HTTP 401, 49-byte JSON body, and no distinguishing cookies or headers.
- A preliminary concurrent sweep produced a non-reproducible high-latency candidate (`evidence-419`); direct repeated probes disproved it. Do not treat one-off concurrent latency spikes as valid credential signals.
- Straightforward account-name variants (`night_clerk`, `nightshift`, `central_clerk`, etc.) did not produce a repeatable full-user timing branch.

## 2026-10-22 (status-code oracle)

- JSON values shaped as `{"$regex": "^"}` return HTTP 202 when used for both credentials, whereas ordinary incorrect values return 401 with the same 49-byte JSON message.
- Anchored single-character regex probes recover the first credential characters: username `G`, password `O`.
- This is a NoSQL-style prefix oracle, not a reliable timing oracle. The supplied `solve.py` extends a matching prefix one character at a time using only the status code.

## 2026-10-22 (oracle semantics clarified)

- The 202 oracle is NOT a plain prefix check. Requests whose `$regex` values contain
  unescaped regex metacharacters (`. ( ) $ * + ?` etc.) are **rejected with 401
  regardless of whether they would match**. A lone trailing backslash is also rejected
  (malformed escape).
- Only "literal-safe" patterns probe the actual credentials:
  - plain non-metacharacters match themselves;
  - escaped pairs (`\.`, `\+`, `\(`, `\$`, `\)`, `\]`) match their literal
    character in the credential.
- Consequence: earlier sweeps through plain printable singles stalled at positions
  where the credential contains metacharacters, and one-off concurrent probes can
  contradict semantics. Repeated + escaped verification is required.
- Recovered so far (regex-safe encoding):
  - username: `Gwl\.\+,77@E` → plaintext `Gwl.+,77@E` (complete, no extension found)
  - password: starts `O(tn@~$X'J/ht%XJu;_)CFs.Aea6K],iReHCa4cteBK~]'R;iqrw2qt…`
    (long, ~41 chars and extending; contains `(` `$` `)` `.` `]` `'` `;` `%` `/`
    `@` `~` digits and letters)
- Login requires the FULL plaintext password; a prefix-correct password yields 401.

## Next

- Keep sweeping the password tail; then authenticate with the plaintext pair.

## 2026-10-22 (solved)

- Password extended to 61 chars via the escape-pair-safe prefix sweep:
  `O(tn@~$X'J/ht%XJu;_)CFs.Aea6K],iReHCa4cteBK~]'R;iqrw2qt;siE,L`
- Final credentials (plaintext):
  - username: `Gwl.+,77@E`
  - password: `O(tn@~$X'J/ht%XJu;_)CFs.Aea6K],iReHCa4cteBK~]'R;iqrw2qt;siE,L`
- `POST /api/enter` with the plaintext pair → HTTP 200:
  `{"authenticated":true,"flag":"DUCTF{n16H7_C1erk_leFt_7h3_qU3rY_UnloCkeD}",
  "message":"Night-clerk access restored.","ok":true}`
- **FLAG: `DUCTF{n16H7_C1erk_leFt_7h3_qU3rY_UnloCkeD}`**
- Why the original `solve.py` stalled: the backend rejects `$regex` values containing
  unescaped metacharacters (401 even when they would match), so metacharacter
  positions can only be discovered with escape-pair probes. Generic char-alphabet
  sweeps miss those positions entirely.
