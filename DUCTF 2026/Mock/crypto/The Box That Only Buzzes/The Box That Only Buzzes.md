===============================================================================
DUCTF 2026 Mock - The Box That Only Buzzes Writeup
Category: crypto
Points: 500
Author: ductf
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
A battered auto-rickshaw with no driver idles outside Nilkhet, a strongbox bolted where the
passenger would sit. Feed it a sealed envelope and it buzzes once if the wrapping sat right in
its claw, and sulks otherwise. It will not read a word of what is inside.

It takes its time about each buzz, slower than the campus shuttle on a Thursday, and argues
with itself like a gonoroom at two in the morning before it finally answers.

The real parcel is already loaded and waiting. Learn to speak in envelopes and the box will
roll open on its own.

FILES PROVIDED:
--------------
- None (Network target: ncat --ssl robot-88f9cb2821b5.inst.mock.ductf.com 1337)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE
   
   Connecting to the remote service over SSL returned an RSA public key (n, e) and a
   "locked manifest" integer (the ciphertext c0).
   - n is 512 bits (k = 64 bytes).
   - e = 65537.
   - The subdomain prefix `robot-...` and the description of "buzzes once if the wrapping sat right"
     strongly indicated the ROBOT / Bleichenbacher 1998 RSA PKCS#1 v1.5 padding oracle attack.

2. ORACLE BEHAVIOR CHARACTERIZATION
   
   By crafting plaintexts encrypted with (n, e) and submitting them to the oracle:
   - m = 2B returned 1
   - m = 3B - 1 returned 1
   - m = 3B returned 0
   - Plaintexts starting with 0x00 0x02 regardless of inner delimiters returned 1
   This confirmed the classic Bleichenbacher 1998 oracle condition:
     O(c) = 1 iff 2B <= (c^d mod n) < 3B, where B = 2^(8 * (k - 2)) = 2^496.

3. PIPELINED QUERY OPTIMIZATION
   
   Sequential queries over network latency (~280ms RTT) would have taken several hours to complete
   the tens of thousands of queries needed by the attack.
   Testing socket pipelining revealed that the server processes requests concurrently over an open
   SSL session: sending batches of 100-250 candidate ciphertexts in a single TCP/TLS buffer reduced
   the effective query time to >1600 queries per second (~0.3s per batch).

4. BLEICHENBACHER '98 ATTACK EXECUTION
   
   - Step 1: The original ciphertext c0 was already conforming (returned 1), so s0 = 1 and c0 = c.
   - Step 2.a: Searched for the smallest s1 >= ceil(n / (3B)) such that (c0 * s1^e mod n) is conforming.
     Found s1 = 21665 after 16,001 queries in ~59 seconds.
   - Step 2.c & Step 3: Repeatedly narrowed the single interval [a, b] by testing candidate multipliers
     s derived from r >= ceil(2 * (b * s - 2B) / n). Each step reduced the interval width by ~1-2 bits.
   - The attack converged at iteration 482 after 64,107 queries total (~8 minutes).

5. LOCKER UNLOCK & FLAG RECOVERY
   
   The converged value yielded the exact plaintext integer m:
     m = 487088795216138470797382723775964543520541566684771228087585252798122093141138578305835477027072875181520477999507035803394383904012597024032527062066
   Sending `open <m>` unlocked the parcel locker and returned the flag.

TOOLS USED:
-----------
- Python 3 (socket, ssl)
- Custom pipelined Bleichenbacher '98 solver (`solve.py`)

FLAG: DUCTF{a_pa7i3n7_R0b07_p3dals_tH3_p4dD3D_ricksHaw_hoMe_7hR0ugH_ni1kh3t_r4in}
