# Palimpsest: The Last Paper Proof — Analysis

## 2026-10-25 22:11 BST — Initial reconnaissance

- Read the challenge description and mapped the initial public surface.
- `GET /` returns the collection-preview application (200, Gunicorn); the form submits `GET /preview?caption=...` and says preview text is kept with the session.
- The visible page notes that printed labels are prepared separately by a "paper-proof service." The description identifies an older queue worker that renders its jobs less carefully. This is the primary trust boundary to investigate.
- No challenge source or handout is present locally, so continue with endpoint and behavior discovery against the CTF instance.

## 2026-10-25 22:13 BST — Retired service mapped

- `robots.txt` exposes `/proof` and `/manifest.json`; the latter identifies the ticket profile as `legacy-repeating-key` and publishes this instance's seed: `c141f3aee712b0fcbc502eb6`.
- `/proof` accepts `POST ticket=<URL-safe compact value>` and responds with a JSON job ID; `/jobs/<job_id>` returns JSON status. Front-end polling confirms that jobs are asynchronous.
- Malformed candidate tickets all return `{"error":"Ticket could not be read."}`. The next objective is to locate a valid ticket issuer or recover the legacy ticket construction, then use it to control the worker's renderer.

## 2026-10-25 22:18 BST — Ticket forgery confirmed

- The ticket is URL-safe Base64 (padding optional) over repeating-key XOR ciphertext. The XOR key is `bytes.fromhex(instance_seed)`, i.e. `c1 41 f3 ae e7 12 b0 fc bc 50 2e b6`; the manifest leak is sufficient to forge arbitrary JSON tickets.
- For example, `base64url(xor(b'{"caption":"hello"}', bytes.fromhex(seed)))` is accepted by `POST /proof` and returns `202 {"job_id":...,"status":"queued"}`.
- Parser validation is effectively absent: unrelated JSON objects are accepted. The asynchronous worker later marks all tested top-level text-field variants (`caption`, `template`, `html`, `content`, etc.) as `blank`, revealing that a more specific/nested job schema is required before reaching the rendering primitive.

## 2026-10-25 22:23 BST — Queue-worker oracle

- The public status endpoint intentionally returns only `{job_id, status}`; it exposes no rendered content. Jobs consistently transition to `blank` for arbitrary forged field layouts, including common nested wrappers and render/type/action variants.
- This may mean `blank` is the service's output predicate rather than a pure schema error. Next, test direct template/file-read output probes and enumerate job-result routes so a successful worker render can be recovered.

## 2026-10-25 22:32 BST — Server-side template execution

- The forged top-level `template` field reaches a Jinja expression sink. A ticket containing `{{cycler.__init__.__globals__.os.system('sleep 3')}}` remains `queued` for about three additional seconds, whereas a benign ticket becomes `blank` after about one second.
- Thus the old worker permits arbitrary server-side command execution, but it discards render output and the public API exposes only job state. A one-shot Webhook.site callback was attempted but no callback arrived, so flag recovery will use conditional command/timing probes (with a small batch size to avoid worker-pool scheduling noise).

## 2026-10-26 00:00 BST — Flag recovery and validation

- The worker can read `/flag`. Since it discards render output, use command timing as a blind oracle. For example, a Jinja payload whose command is `grep -Fxq DUCTF{Rq11Mpse57} /flag && sleep 5` completed after 6.46 seconds (normal jobs complete in roughly one second), proving the exact candidate matches the file.
- Recovered flag: `DUCTF{Rq11Mpse57}`.

## Reproduction summary

1. Read `/robots.txt`, then `/manifest.json`; decode its `instance_seed` as hex bytes.
2. Serialize an arbitrary JSON job, XOR it bytewise with that key cyclically, then URL-safe-Base64 encode it (without required padding) and submit it as `ticket` to `POST /proof`.
3. Put a Jinja expression in the `template` member. The worker renders it without sandboxing, e.g. `{{cycler.__init__.__globals__.os.system('sleep 3')}}`.
4. Infer secret data via the `/jobs/<id>` queued-duration oracle; the final full-flag conditional above validates the recovered result.
