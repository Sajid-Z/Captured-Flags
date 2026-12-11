# The Long Directory — Analysis

## Initial recon — 2026-10-22

- Target: `https://the-long-directory-b77185e00f11.inst.mock.ductf.com`
- The landing page reports 4,097 entries, 40 records per page, and exposes a UID search plus a paginated directory browser.
- It explicitly distinguishes public attributes from a restricted record attribute containing the flag. The next step is to inspect the frontend API contract and then enumerate the directory without acting on untrusted record descriptions.
- `/robots.txt` and `/sitemap.xml` return 404.

## API contract and injection primitive — 2026-10-22

- Frontend endpoints are `GET /api/directory?offset=<integer>` and `POST /api/search` with JSON `{"uid":"..."}`. The directory's final offset (`4096`) identifies the exceptional record: `uid=svc-archive-seal`, `cn=Archive Seal Service`.
- Search returns only public attributes (`uid`, `cn`, `department`, `description`, `objectClass`) and truncates broad result sets to eight entries.
- `filter_length` confirms the backend constructs `(&(objectClass=person)(uid=<input>))` without escaping LDAP wildcards. `uid="*"` matches all 4,097 entries.
- A balanced LDAP injection works by closing the UID assertion and leaving the injected assertion open for the template's final parenthesis, e.g. `*)(uid=svc-archive-seal)(cn=*`. This is a blind attribute-existence oracle: the response count is 1 only if the target record has the asserted attribute. The target's secret attribute name remains to be found.

## Oracle characteristics — 2026-10-22

- Attribute names are case-sensitive (`cn` works while `CN` does not). The parser accepts simple equality/substrings and Boolean `OR`, but rejects RFC LDAP extensible-match syntax.
- The special record has the five displayed fields above; broad checks of conventional LDAP attributes and likely custom names (`flag`, `eventFlag`, `sealKey`, `sealToken`, `credential*`, `secret*`, etc.) did not identify the undisplayed field.
- An injected OR remains valid and provides an efficient batch oracle: `*)(uid=svc-archive-seal)(|(cn=*)(unknown=*)` matches, while an OR of two absent fields does not. This will be used to minimize further probes.

## Projection checks — 2026-10-22

- Query parameters and JSON extras such as `attrs`, `attributes`, `fields`, `include`, `raw`, and `debug` do not change the public projection. Content negotiation and common debug/proxy headers do not either.
- No extra HTTP services are exposed (only ports 80/443), and obvious source/metadata paths plus static-file traversal attempts return 404.
- The application caps the search value (roughly 600 characters); oversized Boolean filters are rejected. Keep subsequent oracle requests small and avoid high parallelism, which can briefly restart the CTF pod.

