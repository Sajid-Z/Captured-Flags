# Warden — analysis log

## Initial triage

- `warden` is a stripped, statically linked x86-64 ELF with no PIE, NX enabled, and a stack canary.
- Before reading input it installs a seccomp filter. The permitted useful syscalls include `read` (0), `write` (1), `open` (2), `openat` (257), `close` (3), `lseek` (8), `fstat` (5), `newfstatat` (262), `rt_sigreturn` (15), and `exit` (60). `execve` is absent.
- `main` reserves `0xf0` bytes and uses the buffer at `rsp+0xa0` for both inputs. It reads `0x49` bytes for the name, prints it via `printf("%s", buf)`, then reads `0x200` bytes into the same buffer.
- The canary begins at `buf+0x48`; saved RIP is at `buf+0x58`. Supplying 73 name bytes replaces only the terminating zero byte of the canary, causing the following `printf` to disclose its remaining seven bytes. The second read can then preserve the recovered canary and overwrite RIP.

## Exploit direction

Use the overflow for a static, fixed-address syscall ROP chain. First ROP reads a filename into `.bss`, then invokes `open`, `read`, and `write` to return the flag, avoiding the blocked `execve` path.

## Local validation

- Gadgets: `pop rax; ret` `0x42851b`, `pop rdi; pop rbp; ret` `0x4024d8`, `pop rsi; pop rbp; ret` `0x40a772`, `pop rdx; ret` `0x475662`, and `syscall; ret` `0x411466`.
- A local chain successfully read and wrote `/proc/self/maps` after the overflow. The payload is 488 bytes (below the second read's 512-byte limit), and finishes with `exit(0)`.

## Remote result

- `/flag` was not present. Reading `/proc/self/environ` with the same allowed `open` → `read` → `write` chain revealed the `RCTF_FLAG` environment variable and completed the challenge.
