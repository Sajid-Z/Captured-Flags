===============================================================================
RUET CTF 2026 Preliminary - Turing's Cage Writeup
Category: Pwn
Points: 500
Author: DOCTOR_STRANGE
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
The challenge presents a stripped x86-64 binary implementing a supposedly safe
toy CPU. The goal is to escape its guest-memory sandbox and read the flag.

FILES PROVIDED:
---------------
- public.zip: the VM binary, sample bytecode, matching loader, and libc
- desc.txt: challenge description and remote service details

SOLUTION:
---------

1. RECONNAISSANCE

The binary is a PIE executable with Full RELRO, stack canary, NX, and CET
properties. It accepts a decimal bytecode length, reads that many bytes, then
interprets the bytecode. The sample program shows the instruction encoding:

- `0x13 <register> <8-byte immediate>` loads an immediate value.
- `0x51/0x52` are the checked qword load/store instructions.
- `0x70 <register>` prints a register value.
- `0xff` ends interpretation as an invalid opcode.

2. SIGNED-OFFSET OUT-OF-BOUNDS ACCESS

The interpreter also has alternate qword memory instructions, `0x63` (load)
and `0x64` (store). These check the offset with `cmp edx, 0xfff`, a signed
comparison, then sign-extend the 32-bit offset with `movsxd`. Negative offsets
therefore pass the bounds check and access memory before the guest arena.

The host allocates a 0x420-byte scratch chunk, a 0x88-byte register structure,
and a 0x1000-byte guest arena, then frees the scratch chunk before executing
the VM. With glibc chunk sizes 0x430, 0x90, and 0x1010, the freed chunk begins
0x4c0 bytes before the arena. The 0x430-byte chunk is placed in the unsorted
bin, so an out-of-bounds load from offset `-0x4c0` reads its `fd` pointer and
leaks libc.

3. LIBC LEAK AND RETARGET

For the bundled libc, the leaked pointer is at offset `0x21ace0`. The payload
subtracts this offset to recover the libc base. It then stores a new arena
pointer at offset `-0x10`, which reaches the `memory` pointer field at
`registers + 0x80`. This retargets subsequent guest memory accesses into the
libc mapping.

4. HOUSE OF APPLE 2 FSOP

The payload places a fake FILE structure in a writable libc BSS gap and
replaces `_IO_list_all` with its address. It uses `_IO_wfile_jumps` as the
validated FILE vtable, a fake wide-data structure, and a fake wide vtable whose
`__doallocate` slot points to `system`. The FILE begins with the command string
`" sh"`, has a valid writable lock, and has its wide write pointer beyond its
write base to trigger flushing.

Relevant offsets in the bundled libc:

| Target | Offset |
| --- | ---: |
| `_IO_list_all` | `0x21b680` |
| `_IO_wfile_jumps` | `0x2170c0` |
| `system` | `0x50d00` |
| Fake FILE | `0x228100` |
| Fake wide data | `0x228300` |
| Fake wide vtable | `0x228500` |
| Fake lock | `0x228600` |

The fake wide vtable's `__doallocate` function pointer is at offset `0x68`.

When the process exits, stdio cleanup follows `_IO_list_all`, reaches the
wide-file allocation path, and calls `system(fp)`. The exploit queues
`cat /home/ctf/flag.txt; exit` after the bytecode. Since the VM reads exactly
the announced bytecode length, the spawned shell receives those remaining
bytes and prints the flag.

5. VERIFY

The exploit was tested locally against the supplied loader and libc, then run
against the remote service:

```bash
python3 exploit.py --remote
```

The remote shell returned the expected RUETCTF flag.

TOOLS USED:
-----------
- `file`, `checksec`, `strings`, and `objdump`
- Rizin for function identification and VM control-flow analysis
- Python for bytecode generation and remote interaction
- GDB for local FSOP validation

FLAG: RUETCTF{SIgn3D_lndEX_wa1kS_8ACkWards_OUT_OF_thE_C493}
