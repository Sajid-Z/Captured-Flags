===============================================================================
RUET CTF 2026 Preliminary - Hall of Echoes Writeup
Category: Pwn
Points: 500
Author: DOCTOR_STRANGE
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
The Hall of Echoes answers only what you leave behind. It grants you the
barest whisper of room - just enough to turn around once - and a quiet space
to lay your words down in advance. One backward glance is all the hall will
give you, so be sure it lands somewhere worth returning to.

Flag Format: RUETCTF{...}

FILES PROVIDED:
--------------
- echoes                   (64-bit ELF, non-PIE, Full RELRO, NX, no canary)
- libc.so.6                (bundled glibc, matches remote)
- ld-linux-x86-64.so.2     (bundled loader)
- Dockerfile, run.sh       (Ubuntu 22.04; socat EXEC:echoes,stderr,su=ctf)

The description is a riddle for the whole exploit:
  "a quiet space to lay your words down in advance" -> a large pre-staged
    input buffer (the chant stage) that survives into the real attack.
  "just enough to turn around once" / "one backward glance" -> a single
    stack pivot using leave; ret to turn RSP around into that staged buffer.

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   checksec: non-PIE (base 0x400000), Full RELRO, NX on, NO stack canary.
   The binary is tiny and unstripped. Two interesting routines:

     chant() @ 0x4011a8
       printf("chant> ...")
       read(0, stage=0x404040, 0x4800)   <- huge read into .bss

     echo()  @ 0x4011e0
       printf("echo> ...")
       read(0, [rbp-0x40], 0x50)         <- 0x50 bytes into a 0x40 buffer
       leave ; ret                       <- epilogue at 0x401217

   A hand-rolled gadget table sits at 0x4011a0:
       0x4011a0: pop rdi ; ret
       0x4011a2: pop rsi ; ret
       0x4011a4: pop rdx ; ret
       0x4011a6: pop rbp ; ret

2. THE VULNERABILITY

   echo() reads 0x50 (80) bytes into a 0x40 (64) byte buffer at [rbp-0x40].
   That is a 16-byte overflow:
       offset 0x40 (64) -> saved RBP
       offset 0x48 (72) -> saved RIP
   No canary, so both saved RBP and saved RIP are directly controllable,
   but only 16 bytes of overwrite - not enough room for a ROP chain here.

3. THE "WORDS LAID DOWN IN ADVANCE" - STAGING IN .bss

   chant() runs first and reads up to 0x4800 bytes into the fixed .bss
   address stage = 0x404040. That is our scratch space: we drop the entire
   ROP chain there before echo() is ever reached.

4. THE "ONE BACKWARD GLANCE" - STACK PIVOT VIA leave; ret

   In echo() we only overwrite:
       saved RBP = CHAIN - 8        (CHAIN = stage + 0x400 = 0x404440)
       saved RIP = 0x401217         (the leave; ret inside echo)

   When echo returns it executes leave; ret a SECOND time:
       leave = mov rsp, rbp ; pop rbp
       -> rsp = CHAIN - 8, pop rbp, ret pops CHAIN[0]
   RSP is now pivoted into our pre-staged .bss chain. One pivot, one turn
   around - exactly the "one backward glance" from the description.

   Note: the chain was placed at stage+0x400 (not stage itself). Pivoting
   at stage directly makes libc calls grow their frames downward into the
   read-only GOT/RELRO region (0x403e20-0x403fe0) and fault. stage+0x400
   leaves clean writable room below the pivot.

5. STAGE 1 - LEAK libc

   Full RELRO means the GOT is populated and read-only, but still readable.
   The chain puts()'s five GOT entries to leak libc pointers:
       puts, printf, read, setvbuf, __libc_start_main
   Their low 12 bits are all distinct, so for each leaked pointer we test
   "leak - offset(sym)" and keep the candidate that is page-aligned; the
   base agreed on by the most leaks is the libc base. Leaking five symbols
   (instead of one) also avoids a pointer whose bytes hide an early NUL and
   survives ASLR high-byte variation (observed 0x7d/0x7e/0x7f).

   The same chain then read()'s a second stage into stage+0x1000 and pivots
   into it with: pop rbp ; (stage+0x1000)-8 ; leave; ret.

6. STAGE 2 - execve("/bin/sh") INSTEAD OF BLIND ORW

   run.sh is just:
       socat -T120 TCP-LISTEN:9006,fork EXEC:"/home/ctf/echoes",stderr,su=ctf
   There is NO seccomp. socat wires the socket to fds 0, 1, and 2 of the
   process. So rather than a fragile open/read/write chain that assumes the
   flag path and that open() returns fd 3, the second stage simply does:

       pop rdi ; "/bin/sh"      (string staged in the second-stage buffer)
       pop rsi ; 0
       pop rdx ; 0
       call libc execve

   execve uses almost no stack, so it survives the low-.bss pivot cleanly,
   and the new shell inherits fds 0/1/2 = the socket -> a fully interactive
   remote shell.

7. RECOVER THE FLAG

   Over the shell:
       uid=1000(ctf)  pwd=/home/ctf
       cat /home/ctf/flag.txt

DEBUGGING NOTE:
---------------
An earlier pure-ROP open/read/puts (ORW) chain worked locally but returned
zero bytes against the remote. To diagnose, the exact remote environment was
reproduced locally with a forked socat-equivalent harness (socket dup'd to
fds 0/1/2, chdir /home/ctf, execv) using the bundled libc + loader. The ORW
chain succeeded there, confirming path and fd were correct - which pointed to
the real lesson: with no seccomp, popping a shell is both simpler and more
robust than blind ORW, and it recovered the flag immediately.

TOOLS USED:
-----------
- checksec / objdump (static triage)
- pwntools (ELF, ROP staging, remote tube)
- a forked socat-equivalent Python harness (faithful remote repro for debugging)
- patchelf (run bundled libc/loader locally)

FLAG: RUETCTF{M19RATe_The_5T4cK_1N7o_the_3Ch0_CH4M83r_4nD_R3t2IlbC}
