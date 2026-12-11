# RAM Raider - 1 — Analysis Log

## Problem Statement
> We pulled a 2 GB memory image from a workstation mid-shift. A note-taking helper was open at the time — a thought half-typed, nothing saved to disk. Whatever it was holding is still in that RAM.
>
> The first thing that decodes cleanly is exactly what it wants you to believe. The real note learned its alphabet somewhere else on the box.

## Step 1: Initial Triage
- Located `memforensics.zip` (~584 MB) in `forensics/RAM Raider - 1/files/memforensics.zip`.
- Extracted `memforensics/memory.lime` (1,727,499,520 bytes) and `memforensics/symbols/linux/kernel.json` (46 MB Volatility 3 Linux ISF symbol table).
- Ran Volatility 3 `linux.psaux` and identified key processes spawned by `/bin/bash /root/setup.sh` (PID 607):
  - PID 678: `notesd` (`python3 hold.py notesd notesd.blob`)
  - PID 679: `indexer` (`python3 hold.py indexer indexer.blob`)
  - PID 680: `shotd` (`python3 hold.py shotd shotd.blob`)
  - PID 681: `spooler` (`python3 hold.py spooler spooler.blob`)
  - PID 682: `keyd` (`python3 hold.py keyd keyd.blob`)
  - PID 2122: `avml` (`/mnt/share/avml acquire /mnt/share/memory.lime`)

## Step 2: Inspecting Process Memory & Page Cache
- Extracted `/root/setup.sh` and `/root/setup.log` from page cache via `linux.pagecache.InodePages`.
- `/root/setup.sh` mounts a 9p share at `/mnt/share`, changes directory to `/mnt/share`, and launches five background Python holder processes:
  - `python3 hold.py notesd notesd.blob` (PID 678)
  - `python3 hold.py indexer indexer.blob` (PID 679)
  - `python3 hold.py shotd shotd.blob` (PID 680)
  - `python3 hold.py spooler spooler.blob` (PID 681)
  - `python3 hold.py keyd keyd.blob` (PID 682)
- Dumped all virtual memory areas (VMAs) for PIDs 607 and 678–682 using `linux.proc.Maps --dump`.
- Now extracting `hold.py` bytecode/source and the contents of `notesd.blob`, `indexer.blob`, `shotd.blob`, `spooler.blob`, and `keyd.blob` from the process memory dumps.

## Step 3: Recovering `hold.py` and `PyByteArrayObject` Blobs
- Recovered full source of `/mnt/share/hold.py` from PID 678 heap (`0x5576dba59000` at offset `0x9bd00`):
  ```python
  import sys, ctypes, time

  PR_SET_NAME = 15
  libc = ctypes.CDLL("libc.so.6", use_errno=True)
  name = sys.argv[1].encode()[:15]
  buf = ctypes.create_string_buffer(name)
  libc.prctl(PR_SET_NAME, ctypes.byref(buf), 0, 0, 0)

  held = []                      # keep references so nothing is freed
  for path in sys.argv[2:]:
      with open(path, "rb") as f:
          held.append(bytearray(f.read()))   # mutable -> lands in the heap

  # touch the data so pages are resident
  for b in held:
      if b:
          b[0] = b[0]

  while True:
      time.sleep(3600)
  ```
- Each process stores its `.blob` file inside a `PyByteArrayObject` (`ob_refcnt, ob_type, ob_size, ob_alloc, ob_bytes, ob_start, ob_exports`). Scanning the VMA dumps of PIDs 678–682 to locate `PyByteArrayObject` headers and dump the exact `.blob` buffers.

## Step 4: Extracting `notesd.blob` and `indexer.blob` & Decoding Flag
- Located `PyByteArrayObject` structs across the 5 holder processes:
  - **PID 678 (`notesd`)**: `PyByteArrayObject` at `0x7fd52f8cec70` (`size=83`, `ob_bytes=0x7fd52f8c04b0`):
    ```
    notes.txt autosave (v2)
    #OR[f>C-:9`eO#Q%c1@p.>UZ>`6op%:/eUBF0AAkZiQBXcX=;IZe:UVtM[
    ```
  - **PID 679 (`indexer`)**: `PyByteArrayObject` at `0x7f004072ac70` (`size=159`, `ob_bytes=0x7f00407200d0`):
    ```
    idx v2
    bm90aGluZyB0byBzZWUgaW4gdGhpcyBpbmRleCwga2VlcCBtb3Zpbmc=
    charset: 9PEGU/ml(,IL!<^ZtK:3A#>jrN*k7bn`.uJFc%\T0W-"1=Meif][Vq'CSs@2pQ?4X&R;)o8aD+6Hg_5$hOdBY
    ```
- The Base64 line in `indexer.blob` decodes cleanly to the decoy message: `nothing to see in this index, keep moving`.
- Following it is a custom 85-character alphabet (`charset: 9PEGU/ml(,IL!<^ZtK:3A#>jrN*k7bn`.uJFc%\T0W-"1=Meif][Vq'CSs@2pQ?4X&R;)o8aD+6Hg_5$hOdBY`).
- Translating the 58-character payload `#OR[f>C-:9`eO#Q%c1@p.>UZ>`6op%:/eUBF0AAkZiQBXcX=;IZe:UVtM[` from `notesd.blob` using the custom 85-character alphabet from `indexer.blob` to standard Ascii85 (`!` through `u`) and decoding with `base64.a85decode` yields the flag:
  - **Flag:** `DUCTF{sub5t1tut3d_4sc11_85_1n_4n0th3r_pr0f1l3}`

