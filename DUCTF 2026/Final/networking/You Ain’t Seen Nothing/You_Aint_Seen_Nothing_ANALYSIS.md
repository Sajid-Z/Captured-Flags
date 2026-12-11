# You Ain’t Seen Nothing — ANALYSIS

## Challenge
- Category: networking (500 pts, 0 solves)
- Author: Sinha
- Handout: `you-aint-seen-nothing.tar.gz` → `you-aint-seen-nothing/packet/` Git repository.

## README (key lines)
- "ARCHIVE RECOVERY"
- "An overnight cleanup rewrote the maintenance history. The current ledger looks ordinary. Find what the local checkout remembers."
- "Work with this extracted repository directly; cloning it discards local recovery evidence."

## Reflog & Dropped Rebase Commit (KEY FINDING)
- Inspecting `.git/logs/HEAD` (or `git reflog`) shows that the branch originally had 3 commits:
  1. `f90a8e44` — `Import maintenance ledger`
  2. `0c719a6e` — `Record recovery marker`
  3. `f49e7625` — `Document rotation policy`
- An interactive rebase (`rebase (start): checkout f90a8e44...`, `rebase (pick): Document rotation policy` → `c4a5c5ae`) dropped commit `0c719a6e` (`Record recovery marker`) from `main`.
- Diffing `0c719a6e` against its parent `f90a8e44` (or diffing blob `85e0e5a` vs `025978a` of `maintenance.log`) reveals the added recovery token on line 51274:
  `2026-01-15T12:14:33Z seq=051273 worker=37 status=ok trace=150aaf542dafdb02c84643c9dcb2be49 recovery_token=DUCTF{GiTs_BiZZ@R3_AdVenTuRES}`

## Flag (SOLVED)
- `DUCTF{GiTs_BiZZ@R3_AdVenTuRES}`

