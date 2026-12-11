===============================================================================
RUET CTF 2026 Preliminary - BASALT Writeup
Category: Reverse Engineering
Points: 500
Author: NICK_FURY
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
A native executable. A fixed-length input. One expected result. The program
is waiting for the right input. Can you find it?
Flag Format : RUETCTF{...}

FILES PROVIDED:
--------------
- basalt

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   `file basalt` -> Mach-O 64-bit arm64 executable, a stripped Rust binary.
   It can't run on a Linux x86 box, so the whole solve is static.
   `strings` shows only Rust runtime text: the program's own output is
   hidden. Ghidra headless decompilation located the real main
   (FUN_100000980, the function pointer passed to lang_start_internal
   from entry).

2. INPUT HANDLING AND ANTI-DEBUG

   The code does the following:
   - ptrace(PT_DENY_ATTACH = 0x1f), the usual macOS anti-debug
   - Reads exactly 16 bytes from stdin; any other length -> exit(1)

3. CHECK #1 - ROLLING HASH

   The 16 bytes are folded into a 32-bit hash:
     u = ((x[0]*0x75) ^ 0x9e3779b9) * 0x81
     u = ((x[i]*mul[i]) ^ (u>>3) ^ u) * 0x81        for i = 1..15
     mul = 75 a7 11 a3 43 a5 fb 45 b1 bd 2d 1d fb 9b bf 99
   Requirement: u ^ (u>>3) == 0x7b340f5a

4. CHECK #2 - LINEAR SYSTEM MOD A PRIME (NEON-VECTORIZED)

   Most of main is NEON SIMD code. The magic multiply by 0x108d34b
   followed by >>37 is a compiler-generated division, used here to
   compute "x mod 0x1eef". 0x1eef = 7919, a prime. Cleaned up:
   - M : 128 x 16 u16 matrix          @ 0x100039b58
   - T : 128 u16 threshold values     @ 0x100039a58
   - E : 128 u16 expected results     @ 0x10003ab58
   For every row j:
     (sum_k M[j][k]*x[k] mod 7919) + adj[j] == E[j]
     adj[j] = number of t in {0x50,0xa0,0xf0,0x140,0x190} with T[j] > t
   All 128 per-row mismatch flags are OR-ed and reduced with UMAXV.
   They must all be zero, along with the hash check.

5. SUCCESS OUTPUT

   On success the program writes:
   - 8 bytes @ 0x100039a50 XOR 0xa1  -> "RUETCTF{"
   - the 16 input bytes
   - 0xa1 ^ 0xdc                     -> "}"
   - a newline
   So the flag is RUETCTF{ + input + }.

6. SOLVE

   Moved the adj[j] term to the right-hand side and ran Gaussian
   elimination over GF(7919) on the over-determined 128x16 system:
   - Unique solution; all 128 equations are consistent
   - x = "m4gm4_r1s3s_h3r3"
   - The rolling hash of x is 0x7b340f5a, so check #1 also passes

TOOLS USED:
-----------
- file / strings / rabin2 (triage)
- Ghidra 12.1.4 headless (decompilation)
- Python + LIEF (table extraction, solver over GF(7919))

FLAG: RUETCTF{m4gm4_r1s3s_h3r3}
