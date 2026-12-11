===============================================================================
DUCTF 2026 - RAM Raider - 1 Writeup
Category: Forensics
Points: 500
Author: Hemal
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
We pulled a 2 GB memory image from a workstation mid-shift. A note-taking
helper was open at the time — a thought half-typed, nothing saved to disk.
Whatever it was holding is still in that RAM.

The first thing that decodes cleanly is exactly what it wants you to believe.
The real note learned its alphabet somewhere else on the box.

FILES PROVIDED:
--------------
- memforensics.zip (containing `memforensics/memory.lime` and `memforensics/symbols/linux/kernel.json`)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE
   
   Extracted `memforensics.zip`, which provided a 1.72 GB LiME memory image
   (`memory.lime`) along with its corresponding Volatility 3 Linux ISF symbol
   table (`symbols/linux/kernel.json`).

2. ENUMERATE PROCESSES AND PAGE CACHE
   
   Ran `vol -f memory.lime -s symbols linux.psaux` and inspected `/root/setup.sh`
   from the Linux page cache (`linux.pagecache.InodePages`). This revealed five
   background Python holder daemons launched from `/mnt/share`:
   - PID 678 (`notesd`):  `python3 hold.py notesd notesd.blob`
   - PID 679 (`indexer`): `python3 hold.py indexer indexer.blob`
   - PID 680 (`shotd`):   `python3 hold.py shotd shotd.blob`
   - PID 681 (`spooler`): `python3 hold.py spooler spooler.blob`
   - PID 682 (`keyd`):    `python3 hold.py keyd keyd.blob`

3. RECOVER `hold.py` AND EXTRACT HEAP BLOBS
   
   Dumped the virtual memory areas (VMAs) for the target processes using
   `linux.proc.Maps --dump`. Recovering the source of `/mnt/share/hold.py` from
   PID 678's heap showed that each process sets its `comm` name via `prctl`,
   reads its `.blob` argument into a mutable `bytearray` (`held.append(bytearray(f.read()))`),
   touches the first byte to keep pages resident, and sleeps forever.

   Scanned the dumped VMAs of PIDs 678 (`notesd`) and 679 (`indexer`) for
   CPython `PyByteArrayObject` headers (`ob_refcnt`, `ob_type`, `ob_size`,
   `ob_alloc`, `ob_bytes`, `ob_start`, `ob_exports`) and dereferenced `ob_bytes`
   to extract both buffers cleanly:
   - `notesd.blob` (83 bytes):
     `notes.txt autosave (v2)`
     `#OR[f>C-:9`eO#Q%c1@p.>UZ>`6op%:/eUBF0AAkZiQBXcX=;IZe:UVtM[`
   - `indexer.blob` (159 bytes):
     `idx v2`
     `bm90aGluZyB0byBzZWUgaW4gdGhpcyBpbmRleCwga2VlcCBtb3Zpbmc=`
     `charset: 9PEGU/ml(,IL!<^ZtK:3A#>jrN*k7bn`.uJFc%\T0W-"1=Meif][Vq'CSs@2pQ?4X&R;)o8aD+6Hg_5$hOdBY`

4. IDENTIFY THE DECOY AND CUSTOM ALPHABET
   
   Decoding the Base64 line in `indexer.blob` produced the decoy message:
   `nothing to see in this index, keep moving` — matching the prompt's hint that
   "The first thing that decodes cleanly is exactly what it wants you to believe.
   The real note learned its alphabet somewhere else on the box."

   Immediately below the decoy in `indexer.blob` is an 85-character custom
   substitution alphabet (`charset: ...`), which is a permutation of the
   standard 85 printable ASCII characters used by Ascii85 (`!` through `u`).

5. DECODE THE NOTE
   
   Translated each character of the 58-character payload in `notesd.blob` from
   the custom 85-character `charset` in `indexer.blob` back to the standard
   Ascii85 alphabet (`chr(33)` to `chr(117)`) and decoded it with Python's
   `base64.a85decode`, revealing the flag.

TOOLS USED:
-----------
- Volatility 3 (`linux.psaux`, `linux.pagecache.Files`, `linux.pagecache.InodePages`, `linux.proc.Maps`)
- Python 3 (CPython `PyByteArrayObject` heap parser & custom Ascii85 decoder)

FLAG: DUCTF{sub5t1tut3d_4sc11_85_1n_4n0th3r_pr0f1l3}

