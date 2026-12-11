# Templar — analysis log

## 2026-10-22 23:39 BST

- Read `desc.txt`: the app renders attacker-controlled greeting-card templates through `GET /render?tpl=...`.
- The stock input (`Hello {{.User}}, happy new year!`) strongly identifies Go `text/template`/`html/template` syntax.
- The stated constraints point to a quote-free template-injection bypass. The intended secret is likely held in-process rather than in a normal file path ("coat pocket").
- Initial `/` response exposes only the render form; ordinary metadata routes do not reveal further application routes.

## Next

- Enumerate template context and the WAF's exact blocked tokens with harmless render probes, then derive a quote-free way to inspect the process context.

## 2026-10-22 23:42 BST — solved

- `{{.}}` revealed the `Card` structure's values. Field probing established these relevant exported members:
  - `.User` = `guest`
  - `.Host` = the container hostname
  - `.FlagFile` = `/dev/shm/p4rt14l_a7f29c3e.tpl`
  - `.Store` = a `main.Vault` object
- Calling `{{.Store.Get}}` gave `wrong number of args for Get: want 1 got 0`, proving an exported one-argument accessor.
- The quote-free payload `{{.Store.Get .FlagFile}}` passes the WAF and supplies the already-held secret path to the vault accessor.
- The live response returned `DUCTF{5tripPeD_boX_no_she1l_m3tH0D_C41l_f1le_Read}`.
- No competition credentials were accessed or used, and no flag was submitted.
