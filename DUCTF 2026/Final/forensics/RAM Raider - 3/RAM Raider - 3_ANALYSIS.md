# RAM Raider - 3 — Analysis Log

## Problem Statement
> Something on this box never once touched userspace. It tucked a secret deep in kernel memory, quietly unlinked itself, and vanished.
>
> No off-the-shelf tool will walk you to it. The pieces are scattered through the kernel's memory and threaded together — find the loose end, follow the ring all the way around, and read it off in order.

## Step 1: Initial Clues from `/root/setup.sh` and `/root/setup.log`
- From `/root/setup.sh` and `/root/setup.log` recovered earlier:
  - The system compiled and loaded `/mnt/share/evtlogd/evtlogd.ko` (`insmod /mnt/share/evtlogd/evtlogd.ko`).
  - `dmesg` logged:
    `[   85.623767] evtlogd: evt_log slab active, ring keyed xorshift32`

## Step 2: Locating `evtlogd.ko` and the `evt_log` Slab in `memory.lime`
- Found the ELF header of `evtlogd.ko` in `memory.lime` at offset `0xb5811a0` (and its loaded `.rodata` / `.data` at `0x7134174`).
- Disassembling `evtlogd.ko`'s `init_module` (`0xb581239`..`0xb581320`) revealed:
  1. It calls `kmem_cache_create("evt_log", 0x40, 0, 0, NULL)` to create a 64-byte (`0x40`) slab cache.
  2. It allocates 6 slab objects (`i = 0..5`), writes the 4-byte tag `"1TVE"` (`0x45565431`) at offset `+0x10`, copies an 8-byte slice (`unsigned char [6][8]`) to offset `+0x14`, and inserts each object at the tail of a circular doubly-linked `list_head` ring (`0xffffffffc073f050`).
  3. It allocates a 7th unlinked ("loose end") slab object (`next = 0, prev = 0`) with tag `"0TVE"` (`0x45565430`) at `+0x10` and `xorshift32` seed `0x5eedc0d3` (`\xd3\xc0\xed^`) at `+0x14`.

## Step 3: Chasing the Slab Ring Through the Kernel Direct Map & Decrypting the Flag
- Accounting for the LiME segment headers (`phys 0x08100000..0x090fffff -> file_off 0x0809e140`) and the x86_64 kernel direct map base (`PAGE_OFFSET = 0xffff888000000000`), physical page `0x082a6000` (`va = 0xffff8880082a6000`, `file_off = 0x08244140`) holds the `evt_log` slab objects:
  - Loose-end seed node (`0TVE`) at `va = 0xffff8880082a6d40` (`file_off = 0x08244e80`): `seed = 0x5eedc0d3`.
  - Ring traversal starting from the head link (`prev = 0xffffffffc073f050`) at `va = 0xffff8880082a6e80` (`file_off = 0x08244fc0`):
    - Step 0 (`0xffff8880082a6e80` -> `0xffff8880082a6880`): `ec112135cac993d6`
    - Step 1 (`0xffff8880082a6880` -> `0xffff8880082a6ac0`): `e12619ad8672c94e`
    - Step 2 (`0xffff8880082a6ac0` -> `0xffff8880082a6680`): `baf3123638641913`
    - Step 3 (`0xffff8880082a6680` -> `0xffff8880082a6000`): `1feff9f08e23f04a`
    - Step 4 (`0xffff8880082a6000` -> `0xffff8880082a61c0`): `5b113355459bc70f`
    - Step 5 (`0xffff8880082a61c0` -> `0xffffffffc073f050`): `e40df726308f609d`
- Stepping `xorshift32(0x5eedc0d3)` once per byte and XORing the concatenated 48-byte ring payload with `s & 0xff` yields the flag:
  - **Flag:** `DUCTF{sl4b_l1st_ch4s3_thr0ugh_th3_d1r3ct_m4p}`

