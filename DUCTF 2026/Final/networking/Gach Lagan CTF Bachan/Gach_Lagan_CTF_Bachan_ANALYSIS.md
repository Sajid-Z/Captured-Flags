# Gach Lagan CTF Bachan — ANALYSIS

## Challenge
- Category: networking (500 pts, 0 solves)
- Author: Sinha
- Description hints at a tree ("gach") whose weakness is "a basic CS education", with README:
  - "A TREE OF SMALL EXPENSES"
  - "Some branches cost nothing but space. Others take one."
  - "The endings speak first."
  - "message.txt is the encoded transmission. All branch histories belong to one tree."
  - "Preserve whitespace. The repository is the puzzle; start in packet/."

## Repo Structure & Mechanics (KEY FINDING)
- `packet/` is a Git repository with 33 branches named `archive-<12hex>`.
- All 33 branches share a single root commit and form a binary prefix tree (Huffman coding tree) of commits.
- Each branch tip has commit subject `<char> — archive maintenance completed`, assigning one of 33 distinct characters to that leaf.
- Along every commit edge from parent to child, `counter` (formatted as `<integer><trailing spaces>\n`, starting at `100\n`) changes in one of two ways:
  - **"cost nothing but space"**: trailing spaces increase by 1 (`s2 == s1 + 1`, `n2 == n1`) → bit `0`.
  - **"take one"**: integer decreases by 1 (`n2 == n1 - 1`, `s2 == s1`) → bit `1`.

## Prefix Code Table
- `_`: `001`
- `{`: `00000`, `}`: `00001`, `O`: `0001`
- `Y`: `0100`, `h`: `0101`, `n`: `0110`, `a`: `0111`
- `0`: `10000`, `D`: `10001`, `E`: `10010`, `L`: `10011`, `T`: `10100`, `g`: `10101`, `o`: `10110`, `!`: `101110`, `2`: `101111`
- `5`: `110000`, `@`: `110001`, `A`: `110010`, `C`: `110011`, `F`: `110100`, `G`: `110101`, `H`: `110110`, `J`: `110111`
- `N`: `111000`, `Q`: `111001`, `R`: `111010`, `U`: `111011`, `Z`: `111100`, `i`: `111101`, `m`: `111110`, `u`: `111111`

## Decoding `message.txt` (SOLVED)
- Decoding the 279-bit string in `message.txt` using the prefix tree yields:
  `DUCTF{Am@Z0n_JoNgoL_Qu!nT2_DhOng5hO_HOiYYYaaaa_GEL0_REh}`
