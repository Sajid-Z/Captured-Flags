# Any Map You Point It At — analysis

## 2026-10-22 — initial triage

- The description describes an SSRF fetcher (“kiosk”) and a hostname-based denylist.
- The expected vulnerability is a TOCTOU/name-resolution mismatch: a user-controlled hostname that passes validation can resolve or redirect to the internal cartographer service, which returns the flag only to an internal caller.
- Next: identify the fetch endpoint and its accepted URL parameter, then test DNS alias / redirect behavior with a minimal request.

## 2026-10-22 — confirmed exploit

- `POST /fetch` accepts a form field named `url`.
- Direct internal destinations are rejected: `http://127.0.0.1:8081/` returns `403 the kiosk will not reach '127.0.0.1'`; `localhost` is also blocked.
- The cartographer is reachable through alternate numeric spellings of loopback, proving validation compares the parsed hostname text instead of the resolved IP. All of these returned the cartographer index: `2130706433`, `0x7f000001`, `0177.0.0.1`, and `127.1` (port `8081`).
- The index disclosed `/control/flag`. Fetching `http://2130706433:8081/control/flag` through the kiosk returned the challenge flag.
- No CTF-platform credentials were used and no flag was submitted.
