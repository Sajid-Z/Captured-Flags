# Analysis: The Box That Only Buzzes

## 1. Challenge Overview
- **Name:** The Box That Only Buzzes
- **Category:** Crypto
- **Target:** `ncat --ssl robot-88f9cb2821b5.inst.mock.ductf.com 1337`
- **Description Summary:**
  - Auto-rickshaw / strongbox outside Nilkhet.
  - "Feed it a sealed envelope and it buzzes once if the wrapping sat right in its claw, and sulks otherwise. It will not read a word of what is inside."
  - "It takes its time about each buzz... argues with itself... before it finally answers."
  - "The real parcel is already loaded and waiting. Learn to speak in envelopes and the box will roll open on its own."

## 2. Initial Hypotheses & Clues
- Subdomain prefix: `robot-...` -> ROBOT Attack (Bleichenbacher '98 padding oracle on PKCS#1 v1.5).
- Modulus size: 512 bits ($k = 64$ bytes). $B = 2^{8 \times (64 - 2)} = 2^{496}$.
- Public exponent $e = 65537$.

## 3. Key Findings & Oracle Behavior
- Tested crafted plaintexts encrypted under $(n, e)$:
  - $m = 2B$: returns `1`
  - $m = 2B + 1$: returns `1`
  - $m = 3B - 1$: returns `1`
  - $m = 3B$: returns `0`
  - Valid PKCS#1 v1.5: returns `1`
  - $m$ starting with `00 02` without 00 delimiter: returns `1`
  - $m$ starting with `00 01`: returns `0`
- **Conclusion:** The oracle is the standard, pure Bleichenbacher oracle:
  $$\mathcal{O}(c) = 1 \iff 2B \le (c^d \bmod n) < 3B$$
- Response time is fast (~0.28s network RTT, 0 server-side sleep).
- The goal is to recover the plaintext $m$, specifically "recovered manifest number", and send `open <recovered manifest number>`.

## 4. Bleichenbacher Attack Plan & Optimization
- Standard Bleichenbacher 98 algorithm:
  - Step 1: Blinding not needed since original locked manifest $c$ is already PKCS conforming ($\mathcal{O}(c) = 1$). $s_0 = 1, c_0 = c$.
  - Step 2.a: Finding $s_1 \ge \lceil n / 3B \rceil$ such that $\mathcal{O}(c_0 s_1^e \bmod n) = 1$.
    - Modulus is 512 bits. $B = 2^{496}$.
    - $n / B \approx 46,000$. Expected queries to find $s_1$: $\approx 15,000 - 45,000$.
  - Step 2.b / 2.c: Iterative interval narrowing.
    - Subsequent steps take < 1,000 queries total.
- **Pipelining Acceleration:**
  - Tested TCP/SSL pipelining: 500 queries in a single flush execute in ~0.30s (>1600 queries/sec).
  - Pipelining Step 2.a in batches of 200-500 candidates.
  - Pipelining Step 2.c across candidate $r$ values in batches of 50-100 candidates.
  - Total expected wall-clock time: ~15 to 30 seconds!
- **Local Simulation Verification:**
  - Tested complete Bleichenbacher implementation on synthetic 512-bit RSA.
  - Reconstructed $m$ exactly ($a == m_{real}$) after 19,215 queries.
- **Manifest Unpacking:**
  - Convert recovered $m$ to 64 bytes (`00 02 ... 00 <payload>`).
  - Extract payload and test `open <manifest>` candidates over the active session.

## 5. Live Solver Execution
- Script: `crypto/The Box That Only Buzzes/solve.py`
- Target: `robot-88f9cb2821b5.inst.mock.ductf.com:1337`
- Session Parameters:
  - $n = 3517434921025092864642911126130035472321498378707572950230253736600663484441546665247266127361841445620066893674485134469018250366290365392540246456060723$ (511 bits)
  - $e = 65537$
  - Locked manifest $c_0 = 2427832624876258521773865996182495412051547324692514803826074531734326168755185451194808451377831662888360254911701778699663494766816476658247329343365535$
  - $c_0$ verified conforming.
  - Step 2.a succeeded at $s_1 = 21665$ in 59.59s (16,001 queries).
  - Step 2.c interval narrowing actively converging (~1.5 iterations/sec):
    - Iteration 64: diff = 418 bits (22,307 queries)
    - Iteration 154: diff = 328 bits (31,307 queries)
    - Iteration 256: diff = 226 bits (41,507 queries)
    - Iteration 343: diff = 138 bits (50,207 queries)
    - Iteration 434: diff = 48 bits (59,307 queries)
    - Iteration 482: diff = 0 bits (64,107 queries) -> Converged!

## 6. Flag Recovery & Result
- Recovered Plaintext $m$: `487088795216138470797382723775964543520541566684771228087585252798122093141138578305835477027072875181520477999507035803394383904012597024032527062066`
- Raw Decoded Bytes: `b'\x00\x02a~\xc2Cd\xe8x}n{\x9a<\x94\\\x0f\x9c\xa32OU\x17O.\xee\xcfYmZ\xf2\xf5\x84\x8d\x01\x17-\xe7\x155\xe6\rX%\xec\xd6\xf3\x00w\x96|\x0fmL\x13\xabR\xf7T\xedq\xd5\x942'`
- Unlocked locker via command: `open 487088795216138470797382723775964543520541566684771228087585252798122093141138578305835477027072875181520477999507035803394383904012597024032527062066`
- Server Response: `locker opens: DUCTF{a_pa7i3n7_R0b07_p3dals_tH3_p4dD3D_ricksHaw_hoMe_7hR0ugH_ni1kh3t_r4in}`
- **Flag:** `DUCTF{a_pa7i3n7_R0b07_p3dals_tH3_p4dD3D_ricksHaw_hoMe_7hR0ugH_ni1kh3t_r4in}`









