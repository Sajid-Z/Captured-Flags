# The Gach Was Dropped — ANALYSIS

## Challenge
- Category: networking (500 pts, 0 solves)
- Author: Sinha
- Description: "gach vhochkay gese" (the tree fell) — git forensics + prefix tree coding.
- Handout: `The Gach Was Dropped.tar.gz` → `The Gach Was Dropped/README.txt` + `packet/` git repo.

## README (key lines)
- "THE ENDS ARE MISSING — The archive branches survived, but every final entry was rolled back."
- "Some branches cost nothing but space. Others take one."
- "The endings spoke first. Can Git still account for them?"
- "message.txt is the encoded transmission. Preserve whitespace and hidden files."
- "Work directly in packet/; cloning loses recovery evidence."

## Repo Structure & Mechanics (KEY FINDING)
- `packet/` has 30 `archive-<12hex>` branches whose final commits were rolled back (`git reset HEAD~1`), leaving 19 unique internal parent commits as branch tips and 30 unreachable leaf commits in `.git/objects`.
- `git fsck --full` recovers all 30 `dangling commit` objects. Each has subject `<char> — archive maintenance completed` for one of 30 unique characters (`D`, `U`, `C`, `T`, `F`, `{`, `}`, `_`, `!`, etc.).
- Together, the commit graph from root (`4181dd74`, where `counter` = `100\n`) to the 30 dangling leaf commits forms a binary prefix tree (Huffman coding tree).
- Along every commit edge from parent to child, `counter` (`<number><trailing spaces>\n`) changes in one of two ways:
  - **"cost nothing but space"**: trailing spaces increase by 1 (`s2 == s1 + 1`, `n2 == n1`) → bit `0`.
  - **"take one"**: integer decreases by 1 (`n2 == n1 - 1`, `s2 == s1`) → bit `1`.

## Prefix Code Table (from 30 Dangling Leaf Commits)
- `e`: `001`, `_`: `010`, `t`: `0111`
- `k`: `00000`, `n`: `00001`, `o`: `00010`, `u`: `00011`
- `{`: `01100`, `}`: `01101`
- `!`: `10000`, `3`: `10001`, `A`: `10010`, `B`: `10011`, `D`: `10100`, `H`: `10101`, `K`: `10110`, `U`: `10111`
- `a`: `11000`, `g`: `11001`, `m`: `11010`, `5`: `110110`, `C`: `110111`
- `F`: `111000`, `G`: `111001`, `M`: `111010`, `R`: `111011`, `S`: `111100`, `T`: `111101`, `h`: `111110`, `i`: `111111`

## Decoding `message.txt` (SOLVED)
- Decoding the 250-bit string in `message.txt` using the prefix code table recovered from the 30 dangling commits yields:
  `DUCTF{BUS_3R_HDHAKKA_khai53_BaGgguetttee_!not!_Memme}`
