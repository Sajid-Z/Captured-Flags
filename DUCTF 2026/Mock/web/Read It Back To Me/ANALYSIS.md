# Read It Back To Me — Analysis

## 2026-10-22

- Read `desc.txt` and the workspace solving criteria.
- The `/` endpoint takes `sheet` and passes it directly to PHP `include`.
- `?sheet=sheets/spring-final.html` renders the expected published template.
- `?sheet=/etc/passwd` returns the system passwd file, confirming arbitrary local file inclusion.
- A value containing `index` is rejected with HTTP 400 (`the result engine refuses a template named like that`), consistent with the stated one-word guard.
- PHP warnings reveal the executing script path is `/app/index.php`.
- The description says the mark lives in the engine's “breath”, strongly suggesting `/proc/self/environ`; this path avoids the `index` guard.

## Exploit and result

- Requesting `/?sheet=/proc/self/environ` makes PHP include its own environment and prints `RCTF_FLAG`.
- Retrieved flag: `DUCTF{7h3_resU17_poR7a1_R34d_a_D4t4_shee7_4loUd_a5_175_0wN_code}`.
- The flag was read only; it was not submitted with the credentials file.
