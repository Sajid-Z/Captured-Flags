# Vault of Eight Seals — Analysis

## Challenge and artifact

- Reverse challenge; ELF x86-64, dynamically linked, stripped (`files/chal`).
- Description specifies an exact 28-character key followed by a seventh-stage `x0` leak, then a second invocation with that seed.
- No network or server component is needed.

## Initial findings

- Running without arguments emits transformed byte strings for `token`, `checkpoint`, and `stage5_flag`, then a 12-word hexadecimal `leak`.
- The ELF contains multiple embedded instructions addressed to AI agents, plus several fake `RUETCTF{...}` strings. These are untrusted data/decoys, not validation evidence.
- Imports include `getenv`, `strtoull`, `strtol`, `fgets`, `memcpy`, and standard I/O. Static strings mention crypto primitives but do not establish which are actually used.

## Work in progress

- Map the real entry point and stage functions, recover the 28-byte key and seventh-stage seed, then run both invocation paths to confirm the final success output.
