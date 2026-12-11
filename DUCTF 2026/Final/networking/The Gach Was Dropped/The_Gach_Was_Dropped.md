===============================================================================
DUCTF 2026 - The Gach Was Dropped Writeup
Category: Networking
Points: 500
Author: Sinha
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
After baguette failed to plant the flag and gave me the planted gach instead
I ran with it. No like seriously ran with it and tripped. This caused another 
classic d_doggo problem and the gach vhochkay gese. Can you fix it?

FILES PROVIDED:
--------------
- The Gach Was Dropped.tar.gz
  - README.txt
  - packet/ (Git repository with counter and message.txt)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   Extracting `The Gach Was Dropped.tar.gz` gives `README.txt` and a `packet/`
   Git repository. The README states:
   - "THE ENDS ARE MISSING"
   - "The archive branches survived, but every final entry was rolled back."
   - "Some branches cost nothing but space. Others take one."
   - "The endings spoke first. Can Git still account for them?"
   - "message.txt is the encoded transmission. Preserve whitespace and hidden files."
   - "Work directly in packet/; cloning loses recovery evidence."

2. RECOVER DANGLING LEAF COMMITS

   The repository has 30 `archive-<12hex>` branches whose final commits were
   rolled back, leaving only internal `Checkpoint <16hex>` commits reachable
   from branch refs. Because the unreferenced leaf commits still reside in
   `.git/objects`, running `git fsck --full` inside `packet/` enumerates 30
   `dangling commit` objects.

   Inspecting each dangling commit shows a subject line of the form:
   `<char> — archive maintenance completed`
   where `<char>` is one of 30 unique characters (`D`, `U`, `C`, `T`, `F`, `{`,
   `}`, `_`, `!`, etc.).

3. RECONSTRUCT THE HUFFMAN PREFIX TREE

   Each dangling leaf commit retains its full ancestry chain back to the single
   root commit (`4181dd74`, where `counter` starts at `100\n`). Tracing
   `git rev-list --reverse <dangling_commit>` for each of the 30 leaves and
   comparing `counter` (`<number><trailing spaces>\n`) across each parent-to-child
   transition reveals the binary path encoding:
   - "cost nothing but space": the integer is unchanged and 1 trailing space is
     appended (`0`).
   - "take one": the integer decreases by 1 and the trailing space count is
     unchanged (`1`).

   Collecting these bit sequences from the root to each of the 30 dangling
   commits yields the full Huffman prefix code table.

4. DECODE THE TRANSMISSION

   Decoding the 250-bit string in `packet/message.txt` left-to-right using the
   reconstructed 30-symbol prefix table recovers the flag.

TOOLS USED:
-----------
- `git` (`fsck --full`, `rev-list`, `show`)
- Python (script to traverse dangling commit histories and decode `message.txt`)

FLAG: DUCTF{BUS_3R_HDHAKKA_khai53_BaGgguetttee_!not!_Memme}

