===============================================================================
DUCTF 2026 - RAM Raider - 3 Writeup
Category: Forensics
Points: 500
Author: Hemal
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
Something on this box never once touched userspace. It tucked a secret deep in
kernel memory, quietly unlinked itself, and vanished.

No off-the-shelf tool will walk you to it. The pieces are scattered through the
kernel's memory and threaded together — find the loose end, follow the ring all
the way around, and read it off in order.

FILES PROVIDED:
--------------
- memforensics.zip (containing `memforensics/memory.lime` and `memforensics/symbols/linux/kernel.json`)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE
   
   Inspecting `/root/setup.sh` and `/root/setup.log` recovered from the Linux
   page cache revealed that before acquiring `memory.lime` with `avml`, the
   setup script built and loaded an out-of-tree kernel module
   `/mnt/share/evtlogd/evtlogd.ko`:
   `[   85.623767] evtlogd: evt_log slab active, ring keyed xorshift32`

2. LOCATE AND REVERSE `evtlogd.ko` IN MEMORY
   
   Searching `memory.lime` for `evt_log` and `evtlogd.c` located the ELF image
   of `evtlogd.ko` at file offset `0xb5811a0`. Disassembling `init_module`
   (`0xb581239`..`0xb581320`) with `objdump` showed the exact kernel data
   structures:
   - Calls `kmem_cache_create("evt_log", 0x40, 0, 0, NULL)` to create a custom
     SLUB cache with 64-byte (`0x40`) objects.
   - Allocates 6 objects (`i = 0..5`) via `kmem_cache_alloc`, sets the 4-byte
     tag at `+0x10` to `"1TVE"` (`0x45565431`), copies 8 bytes of encrypted
     data (`unsigned char [6][8]`) into `+0x14..+0x1b`, and links each node's
     `struct list_head` (`next` at `+0x00`, `prev` at `+0x08`) into the circular
     module list head at `0xffffffffc073f050`.
   - Allocates a 7th unlinked ("loose end") object (`next = 0, prev = 0`) with
     tag `"0TVE"` (`0x45565430`) at `+0x10` and the 32-bit `xorshift32` seed
     `0x5eedc0d3` (`\xd3\xc0\xed^`) at `+0x14`.

3. MAP LIME RANGES AND CHASE THE SLAB RING THROUGH THE DIRECT MAP
   
   Parsing the 32-byte LiME chunk headers in `memory.lime` mapped physical range
   `0x08100000..0x090fffff` to file offset `0x0809e140`. Using the x86_64 Linux
   direct map offset (`PAGE_OFFSET = 0xffff888000000000`, so `pa = va - 0xffff888000000000`),
   we located the `evt_log` slab page at `va = 0xffff8880082a6000` (`file_off = 0x08244140`):
   - Loose-end seed node (`"0TVE"`) at `va = 0xffff8880082a6d40`:
     `seed = 0x5eedc0d3`
   - Starting at the first ring node (`prev = 0xffffffffc073f050`) at
     `va = 0xffff8880082a6e80` and following `next` pointers around the ring:
     1. `0xffff8880082a6e80 -> 0xffff8880082a6880`: `ec112135cac993d6`
     2. `0xffff8880082a6880 -> 0xffff8880082a6ac0`: `e12619ad8672c94e`
     3. `0xffff8880082a6ac0 -> 0xffff8880082a6680`: `baf3123638641913`
     4. `0xffff8880082a6680 -> 0xffff8880082a6000`: `1feff9f08e23f04a`
     5. `0xffff8880082a6000 -> 0xffff8880082a61c0`: `5b113355459bc70f`
     6. `0xffff8880082a61c0 -> 0xffffffffc073f050`: `e40df726308f609d`

4. DECRYPT THE RING PAYLOAD
   
   Concatenating the six 8-byte chunks in ring order produced the 48-byte
   ciphertext. Stepping `xorshift32` seeded with `0x5eedc0d3` once per byte and
   XORing each ciphertext byte with `state & 0xff` decrypted the null-padded
   flag: `DUCTF{sl4b_l1st_ch4s3_thr0ugh_th3_d1r3ct_m4p}\x00\x00\x00`.

TOOLS USED:
-----------
- Volatility 3 (`linux.pagecache.InodePages`)
- `objdump` (disassembling `evtlogd.ko` carved from `memory.lime`)
- Python 3 (LiME physical range / kernel direct-map ring walker and `xorshift32` decryptor)

FLAG: DUCTF{sl4b_l1st_ch4s3_thr0ugh_th3_d1r3ct_m4p}

