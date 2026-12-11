===============================================================================
DUCTF 2026 - The Eighth Circle Writeup
Category: Misc
Points: 300
Author: redrum
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
```
D'`;_?>\I}XFzUwvvttr0No^9+7k(ED2$Acyx>`^)yxwpon4UTjing-kMibgf_^]#[C_X|\[ZYXW9OTMq43OHlLEDCBfFE'=<A@?8\<|{9870T.3,10/(L,+*j('~D|#z!x>v{zyrwp6tmrkpongf,jLbafedc\"CBX]VUTx;:VONSRQJnNMLKJIHG)?cCBA#">7[|{9870T432+O/(-,+$)"F&%ed"y~w={]yxwvo5mrqj0nPOkjib(Ie^]\[Z~X]\UZYXWPtNSRKJnNMLK-IBfFE>&<`@?>7[;{z81UB
```
We received this data being transmitted straight from hell. It seems to be corrupt, or is it?

FILES PROVIDED:
--------------
- code.mb (extracted from challenge description)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   The challenge title "The Eighth Circle" refers to Dante's Inferno, where the eighth circle of Hell is Malebolge.
   This points directly to Malbolge, an infamous esoteric programming language created by Ben Olmstead in 1998.
   The note "It seems to be corrupt, or is it?" hints that while the given data looks like random or corrupted characters, it is actually valid source code.

2. EXAMINING THE DATA

   Inspecting the transmitted payload reveals 298 printable ASCII characters in the range 33 ('!') to 126 ('~').
   This matches the input character constraints of the Malbolge virtual machine.

3. UNDERSTANDING MALBOLGE EXECUTION

   Malbolge operates on a 59,049-cell ternary memory array:
   - Instructions are fetched and decoded via a positional lookup table:
     instruction = xlat1[(mem[c] - 33 + c) % 94]
   - The 8 core opcodes are:
     * 'j': d = mem[d] (data pointer load)
     * 'i': c = mem[d] (code jump)
     * '*': a = mem[d] = rotate_right(mem[d])
     * 'p': a = mem[d] = crazy(a, mem[d])
     * '<': output character in register a
     * '/': input character into register a
     * 'v': halt execution
     * 'o': no-op
   - After each step, executed memory cells are encrypted in place using a second substitution table:
     mem[c] = xlat2[mem[c] - 33]

4. IMPLEMENTATION & EXECUTION

   We implemented a standalone Python interpreter (`solve.py`) implementing the ternary crazy operation table, pointer increments, and encryption steps.
   Running the payload through the interpreter executed all instructions without corruption errors, printing the output sequentially to stdout until reaching the halt instruction.

5. VERIFICATION

   The execution produced the complete flag cleanly:
   DUCTF{3ch035_fr0m_th3_8th_c1rcl3}

TOOLS USED:
-----------
- Python 3 (custom Malbolge VM solver script)
- Reference Ben Olmstead Malbolge interpreter

FLAG: DUCTF{3ch035_fr0m_th3_8th_c1rcl3}

