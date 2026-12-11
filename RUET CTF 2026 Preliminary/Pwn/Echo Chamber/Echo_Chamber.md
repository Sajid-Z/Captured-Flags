===============================================================================
RUET CTF 2026 Preliminary - Echo Chamber Writeup
Category: Pwn
Points: 500
Author: DOCTOR_STRANGE
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
A minimalist echo daemon repeats user input inside a restricted container.

FILES PROVIDED:
--------------
- `files/public.zip` (echo binary, loader, and libc)
- Remote service: `chal.ctfruetcsefest2k27.site:32760`

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   Extracted the archive and checked the ELF protections. The binary is amd64,
   PIE, Full RELRO, NX, and stack-canary protected. The archive also supplies
   the matching Ubuntu glibc 2.35 loader and libc.

2. FIND THE VULNERABILITIES

   In `echo_room`, the program reads up to 0x200 bytes into a 0x100-byte stack
   buffer. It then calls `printf` with that buffer as the format string. This
   gives both a stack overflow and a format-string leak. The function repeats
   the prompt up to eight times, so the first input can leak addresses and the
   next can carry the overflow.

3. LEAK STACK AND LIBC ADDRESSES

   A short format string leaks the values needed for the second stage:
   - `%1$p`: address of the input buffer
   - `%39$p`: stack canary
   - `%43$p`: return address at PIE offset 0x118c
   - `%67$p`: libc pointer at `__libc_start_main + 0x80` (offset 0x29e40)

   Subtracting the known offsets recovers the PIE and libc bases.

4. BUILD A CANARY-PRESERVING ROP CHAIN

   The saved return address is 0x128 bytes from the input buffer. The overflow
   preserves the canary, fills the saved registers, and then returns into libc
   gadgets. The seccomp filter permits the needed file operations, so the ROP
   chain performs:
   - `openat(AT_FDCWD, "/flag", 0)`
   - `read(6, buffer, 0x100)`
   - `write(1, buffer, 0x100)`

   The service child inherits descriptors 3 through 5 from `socat`, making the
   newly opened flag file descriptor 6. The output buffer is placed above the
   active ROP chain on the stack. The canary's leading NUL also ends the
   `printf` format string before it reaches the ROP bytes.

5. TRIGGER THE RETURN

   After sending the overflow, half-close the socket's send side. The next
   `read` gets EOF, the echo loop ends, and the function returns through the
   ROP chain. The flag appears at the start of the output.

6. VERIFY

   Ran `exploit.py` against the remote service and received the flag. The same
   chain was also checked locally with the bundled loader and libc using
   `/etc/hostname` as the input path.

TOOLS USED:
-----------
- `checksec`, `readelf`, `objdump`
- Python and pwntools

FLAG: RUETCTF{3Cho_1N_tH3_5Ea1ed_Room_oRW_H45_7he_14s7_w0Rd}
