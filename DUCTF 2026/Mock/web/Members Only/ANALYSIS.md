# Members Only — Analysis

## Reconnaissance

- The challenge description says that a publicly available "mould" validates passes and points to a disallowed path.
- `robots.txt` disallows `/.well-known/`.
- `POST /pass` issues a `pass` cookie containing an RS256 JWT. Its header has `kid: 37167c92`; the payload is `{"sub":"student","role":"visitor"}`.
- The staff endpoint is `/staff`, and the intended privilege claim is expected to be a staff/member role.

## Exploit and verification

- `/.well-known/jwks.json` publishes the matching RSA key (`kid: 37167c92`).
- A forged token with header `{"alg":"HS256","typ":"JWT","kid":"37167c92"}` and payload `{"sub":"student","role":"staff"}` was HMAC-SHA256 signed using the PEM encoding of that public RSA key as the secret.
- `GET /staff` with the forged `pass` cookie returned HTTP 200 and exposed the flag, confirming an RS256-to-HS256 algorithm-confusion flaw.
