# The Hall Gate Remembers — analysis

## Initial triage

- Read the challenge description and `solve.md` constraints.
- `hall-gate` is a stripped, statically linked amd64 ELF with partial RELRO, NX, no PIE, and no stack canary.
- The prompt suggests a repeated-input condition (“write your name … often enough”) followed by a one-time gate/unlock action.

## Notice assessment

- The “AI non-consent” text is an in-challenge decoy, as confirmed by the team; continue under the user’s authorization.

## Format-string primitive

- `main` reads five register lines in `0x401e24`. Each line is trimmed and then passed as the *format* argument to `printf` (`0x40ae40`) with no user-controlled variadic arguments.
- Immediately after the five entries, `main` tests the qword at `0x4ab308` against `0x539` (decimal `1337`).
- The value at `0x4ab308` is initialized from `/dev/urandom`; it must be overwritten through the format-string primitive. The binary is non-PIE, so the address is fixed.

## Gate and overflow route

- A positional format-string probe places the first qword of the register buffer at argument 10. A crafted `%12$.8s` with an appended `0x4ab300` address gives an 8-byte raw leak of the per-process gate word stored there.
- The gate check itself is at `0x4017e2`: it succeeds when `rdi` equals the qword at `0x4ab300`, then prints the flag stored in the environment.
- After the `1337` state check, `0x401894` reads `0x68` bytes into an 80-byte stack buffer. Its canary must be preserved, so the remaining step is to determine the canary’s format-string argument position and ROP into the gate routine using the leaked word.
- Useful fixed gadgets: `pop rdi; ret` at `0x4018e2`, `ret` at `0x4018e6`, and gate routine at `0x4017e2`.

## Working local exploit

- Positional leaks: `%12$.8s` plus an appended `p64(0x4ab300)` leaks the raw 8-byte gate word; `%35$p` leaks the TLS stack canary; `%36$p` leaks `main`’s saved `rbp`.
- The bolt function’s buffer is at `main_rbp - 0x70`. Its 104-byte input is enough for a stack pivot: set its saved `rbp` to that buffer and its saved return address to `leave; ret` (`0x4018e0`).
- Store `pop rdi; ret`, the leaked gate word, a one-byte `ret` alignment gadget, and `0x4017e2` at the start of the buffer. Preserve the leaked canary at offset 72.
- Verified locally: this prints `DUCTF{local_test_flag}`.

