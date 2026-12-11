===============================================================================
RUET CTF 2026 Preliminary - Pandora's Notes Writeup
Category: Pwn
Points: 500
Author: DOCTOR_STRANGE
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
A note vault lets users seal, edit, view, and release notes. The release operation
leaves a dangling pointer behind.

FILES PROVIDED:
--------------
- `files/public.zip` (notes binary, loader, and libc)
- Remote service: `chal.ctfruetcsefest2k27.site:30884`

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   Extracted the archive and checked the binary. It is amd64 PIE with Full
   RELRO and NX, and has no stack canary. The supplied libc is Ubuntu glibc
   2.35. The service runs the binary through `socat` with a raw PTY, which
   preserves the binary heap data sent by the exploit.

2. IDENTIFY THE USE-AFTER-FREE

   The menu's `release` operation calls `free(ptrs[i])` but does not clear the
   slot. `peek` and `whisper` continue to use that pointer, giving a use-after-
   free read/write and allowing tcache poisoning. Note sizes reach 0x500, so a
   freed 0x510 chunk can also provide an unsorted-bin libc leak.

3. LEAK THE HEAP AND LIBC BASES

   - Seal and release a 0x40-byte note, then peek at it. Its safe-linked NULL
     `next` pointer is `heap_base >> 12`; shifting the leak left by 12 recovers
     the heap page base.
   - Allocate a 0x500-byte note and a guard, then release and peek at the first
     note. Its unsorted-bin forward pointer is at libc offset 0x21ace0. Subtract
     that offset to recover the libc base.

4. BUILD THE FAKE FILE OBJECTS

   The measured heap offsets from `heap_base` are:
   - Fake `_IO_FILE` (slot 3): `+0x2f0`
   - Fake `_IO_wide_data` (slot 4): `+0x400`
   - Tcache victim (slot 6): `+0x5a0`

   The fake FILE uses `_flags = "  /bin/sh\0"`, `_IO_write_base = 0`,
   `_IO_write_ptr = 1`, `_mode = 0`, `_wide_data = W`, and its vtable points to
   libc's `_IO_wfile_jumps`.

   In the fake wide data, leave `_IO_buf_base` at offset 0x30 NULL. Point the
   `_wide_vtable` field at offset 0xe0 to a fake table at `W+0x80`, and put
   `system` at the fake table's `__doallocate` slot (`W+0xe8`). This lets the
   wide-file overflow path reach `system(FILE->_flags)` during stream flushing.

5. POISON TCACHE TO OVERWRITE `_IO_list_all`

   Allocate two 0x80-byte notes, then free them in order A and B. Use the
   dangling pointer to B to replace its safe-linked `next` with
   `(B >> 12) ^ _IO_list_all`. The next two allocations return B and then the
   `_IO_list_all` address; writing the fake FILE pointer into that address
   replaces the stream list head.

6. TRIGGER HOUSE OF APPLE 2

   Choose the menu exit option. The exit-time flush walks `_IO_list_all`,
   reaches the forged FILE and wide-data objects, and calls
   `system("  /bin/sh")`. The exploit then reads `/home/ctf/flag.txt` through
   the shell.

7. VERIFY

   Validated the fake stream locally by executing a shell command and receiving
   `HOUSE_APPLE_OK`, then ran the exploit against the remote service and
   retrieved the confirmed flag.

TOOLS USED:
-----------
- `checksec`, `readelf`, `objdump`
- Python and pwntools
- Local process memory inspection for heap chunk offsets

FLAG: RUETCTF{ONcE_R3IE4sED_l7_NeVER_TRuly_Ie4VE5_7he_b0x}
