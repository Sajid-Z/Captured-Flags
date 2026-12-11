===============================================================================
DUCTF 2026 - Gach Lagan CTF Bachan Writeup
Category: Networking
Points: 500
Author: Sinha
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
So sorry man I gave the flag to baguette and due to his negative IQ he planted a 
tree instead. Yes, again. But wait this gach... it's not a gach 
It's an enemy 「STANDO」 we are under attack. OH NO are you a 「STANDO」 user?
help us defeat this gach. it's weakness is a basic CS education. 
You have one don't you?

FILES PROVIDED:
--------------
- gach-lagan-ctf-bachan.tar.gz
  - README.txt
  - packet/ (Git repository with counter and message.txt)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   Extracting `gach-lagan-ctf-bachan.tar.gz` reveals a `README.txt` and a Git
   repository in `packet/`. The README gives the core clues:
   - "Some branches cost nothing but space. Others take one."
   - "The endings speak first."
   - "message.txt is the encoded transmission. All branch histories belong to one tree."
   - "Preserve whitespace. The repository is the puzzle; start in packet/."

2. ANALYZE THE GIT COMMIT TREE

   Inspecting `refs/heads/` in `packet/` shows 33 branches named `archive-<12hex>`.
   All 33 branches originate from a single root commit (`counter` initialized to
   `100\n`) and diverge into a binary tree of commits.
   
   The tip commit of each branch has a subject of the form:
   `<char> — archive maintenance completed`
   where `<char>` is one of 33 unique characters (`D`, `U`, `C`, `T`, `F`, `{`,
   `}`, `_`, etc.). Thus, the Git commit DAG is a Huffman / binary prefix tree
   whose leaves correspond to the 33 characters.

3. EXTRACT THE HUFFMAN PREFIX CODES

   Walking each branch from the root commit to its leaf commit and comparing
   `counter` (`<number><trailing spaces>\n`) between consecutive commits reveals
   two possible transitions at every edge:
   - "cost nothing but space": the number stays the same and the trailing space
     count increases by 1 (`0`).
   - "take one": the number decreases by 1 and the trailing space count stays
     the same (`1`).

   Recording `0` for each added space and `1` for each decrement along the path
   from the root to each branch tip yields a complete prefix-free binary code
   table for all 33 characters.

4. DECODE THE TRANSMISSION

   Reading the 279-bit binary string from `packet/message.txt` and decoding it
   left-to-right with the reconstructed prefix table directly recovers the flag.

TOOLS USED:
-----------
- `git` (`for-each-ref`, `rev-list`, `show`)
- Python (script to traverse branch histories and decode `message.txt`)

FLAG: DUCTF{Am@Z0n_JoNgoL_Qu!nT2_DhOng5hO_HOiYYYaaaa_GEL0_REh}

