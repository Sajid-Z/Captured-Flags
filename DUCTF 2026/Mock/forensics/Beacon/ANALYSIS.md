# Beacon - Forensics Challenge Analysis

## Overview
- **Category:** Forensics
- **Target URL:** `https://beacon-c458ba68bdec.inst.mock.ductf.com`
- **File:** `files/forensics_beacon/beacon.pcap`
- **Challenge Description Summary:**
  - A workstation in the department lab pings the outside world.
  - "The greetings themselves are innocent, the same tired ping over and over, and nothing is hidden in what it sends."
  - "But someone taught the machine to speak in the spaces between words, in how long each answer takes to come back."
  - "Three strangers reply, and every one of them sounds plausible, yet the machine was only ever confiding in one of them. Work out which, and what it said."
  - "Recover the single line the machine was really whispering and type it below [into the answer desk], exactly as it reads, and the desk will hand you your flag."

## Key Findings & Progress
1. **Network Analysis**:
   - Workstation IP: `10.0.0.37`.
   - 3 Target IPs ("strangers"):
     - `185.199.108.153` (180 echo reply packets)
     - `104.18.32.47` (148 echo reply packets)
     - `151.101.1.140` (144 echo reply packets)
   - ICMP ping payloads are standard Linux ping bytes (`\x08\t\n...\x1f !"#$%&'()*+,-./01234567`).

2. **RTT Distribution & Demodulation**:
   - For all three IPs, RTTs fall into 4 sharply separated clusters:
     - Level 0: ~10 - 25 ms (~18 ms) -> bits `00`
     - Level 1: ~50 - 75 ms (~65 ms) -> bits `01`
     - Level 2: ~100 - 120 ms (~110 ms) -> bits `10`
     - Level 3: ~145 - 165 ms (~155 ms) -> bits `11`
   - 4 discrete levels = 2 bits per ping (quaternary / 0, 1, 2, 3), grouped MSB-first: `(s0 << 6) | (s1 << 4) | (s2 << 2) | s3`.

3. **Decoded Messages from All Three Responders**:
   - `151.101.1.140` (144 symbols / 36 bytes):
     `DUCTF{th1s_b34c0n_1s_4_d3c0y_n0t_1t}` (Decoy)
   - `104.18.32.47` (148 symbols / 37 bytes):
     `DUCTF{4n0th3r_pl4us1bl3_but_f4k3_0n3}` (Decoy)
   - `185.199.108.153` (180 symbols / 45 bytes):
     `DUCTF{rtt_1s_th3_r34l_ch4nn3l_f0ll0w_th3_dns}` (Real channel, confirmed by initial DNS lookup `cdn-sync.telemetry-node.net` resolving to `185.199.108.153`)

4. **Submission & Verification**:
   - Submitted `DUCTF{rtt_1s_th3_r34l_ch4nn3l_f0ll0w_th3_dns}` to the DU Forensics Answer Desk at `https://beacon-c458ba68bdec.inst.mock.ductf.com/submit`.
   - Response:
     `Correct. Flag: DUCTF{R77_is_the_r3al_CH4nNe1_F01low_7He_Dn5}`

## Flag
`DUCTF{R77_is_the_r3al_CH4nNe1_F01low_7He_Dn5}`


