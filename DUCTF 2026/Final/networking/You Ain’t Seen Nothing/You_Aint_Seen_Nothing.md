===============================================================================
DUCTF 2026 - You Ain’t Seen Nothing Writeup
Category: Networking
Points: 500
Author: Sinha
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
I gave the flag to cookie while he was debugging and thinking of ways to siphon money.
He said "lol nice" then I went away for a coffee. I could hear vigorous typing from 
his room and when I returned he said "HAHA kisu hoy nai mama lol" 

This is what he was working on at that moment? did he leak the flag?

FILES PROVIDED:
--------------
- you-aint-seen-nothing.tar.gz
  - packet/ (Git repository with README.txt, maintenance.log, and rotation.txt)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   Extracting `you-aint-seen-nothing.tar.gz` yields a Git repository in
   `packet/`. `README.txt` states:
   - "An overnight cleanup rewrote the maintenance history."
   - "The current ledger looks ordinary. Find what the local checkout remembers."
   - "Work with this extracted repository directly; cloning it discards local recovery evidence."

2. INSPECT LOCAL REFLOG HISTORY

   Examining `.git/logs/HEAD` (`git reflog`) shows the original commit sequence
   prior to an interactive rebase:
   - `f90a8e44`: `Import maintenance ledger`
   - `0c719a6e`: `Record recovery marker`
   - `f49e7625`: `Document rotation policy`

   During the rebase onto `f90a8e44`, only `Document rotation policy` was picked
   (creating `c4a5c5ae`), dropping commit `0c719a6e` (`Record recovery marker`)
   from the `main` branch.

3. RECOVER THE DROPPED COMMIT DIFF

   Running `git show 0c719a6e` (or diffing the two `maintenance.log` blobs
   `85e0e5a` and `025978a`) reveals a single modified line at line 51274
   (`seq=051273`):

   ```text
   +2026-01-15T12:14:33Z seq=051273 worker=37 status=ok trace=150aaf542dafdb02c84643c9dcb2be49 recovery_token=DUCTF{GiTs_BiZZ@R3_AdVenTuRES}
   ```

TOOLS USED:
-----------
- `git` (`reflog`, `cat-file`, `diff` / `show`)

FLAG: DUCTF{GiTs_BiZZ@R3_AdVenTuRES}

