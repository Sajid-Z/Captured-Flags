===============================================================================
RUET CTF 2026 Preliminary - Kernel Panic!!! Writeup
Category: Forensics
Points: 500
Author: CAPTAIN_AMERICA
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
An implant sends telemetry to an attacker's Linux drop server. The provided
capture is from the workstation's egress tap, several hops away. Reconstruct
what the server actually received.

FILES PROVIDED:
---------------
- files/exfil_tap.pcap
- emu4.py (receiver/path reassembly model)
- dec2.py (AONT decoder)
- turtle.py (turtle trace renderer)

SOLUTION:
---------

1. ISOLATE THE TELEMETRY FLOW

The relevant TCP stream is:

    10.13.37.23:40920 -> 203.0.113.50:80
    POST /api/v2/telemetry

There are also unrelated HTTP conversations with `updateproxy.corp.local`.
Their responses contain fake flags and instructions aimed at automated
analysis; these are decoys.

2. MODEL THE PATH AND REASSEMBLE THE RECEIVE STREAM

The traceroute and ICMP traffic in the capture establish that the server is
three hops from the tap and that the path MTU is 1400 bytes. Packets with TTL
at or below three expire before reaching the server; DF packets larger than
the path MTU are dropped. Frames addressed to a MAC other than the workstation's
gateway do not pass the first hop.

Filter packets that fail IP/TCP checksums, route, PAWS, ACK/window, or sequence
checks. Reassemble IP fragments and TCP data according to the receiver model,
and handle TCP urgent data out-of-band. The supplied script applies these
filters; the RR and timestamp option variants are excluded with `POL`:

    POL=droprr,dropts python -I emu4.py files/exfil_tap.pcap /tmp/kernel_panic_stream.bin

This produces the valid HTTP request stream. It is 4,750 bytes total: 185
bytes of HTTP headers and a 4,565-byte body (`Content-Length: 4565`). The four
urgent bytes are `myll`; they are out-of-band and are not included in ordinary
`recv()` totals.

3. DECRYPT THE POST BODY

Decode the recovered stream with `dec2.py`:

    python -I dec2.py /tmp/kernel_panic_stream.bin /tmp/kernel_panic_plain.json

The JSON body contains a Base64 `aont1` blob. Split it into ciphertext `C`
and the final 16-byte value `T`, then derive:

    K = T XOR SHA256(C)[:16]
    S = scrypt(K, salt="lying-dissector/aont1", N=2^18, r=8, p=2, dklen=32)
    P = C XOR concatenated SHA256(S || u32be(i)) blocks

The resulting plaintext is valid JSON containing the turtle format and trace.
An incorrect reassembly does not yield this JSON.

4. RENDER THE TURTLE TRACE

The JSON defines `turtle2` moves as optional `m` (pen up), angle delta `dk`,
and distance `d`. For each move, update `k += dk`, then `heading += k`, and
advance by `d`. Render the trace:

    python -I turtle.py /tmp/kernel_panic_plain.json

The y-axis-flipped output, `t_b.png`, reads:

    K3RN3L_W1NS

5. GET THE SESSION KEY AND BUILD THE FLAG

The relay asks for two values from the capture. The server's SYN-ACK is frame
279, with TTL 61 at the tap. The ordinary `recv()` total for the POST is 4,750
bytes (headers plus body; the four urgent bytes are separate). After these
answers, the relay returns the session key `P4TH_R34SS3MBLY`.

Join the drawing first and the session key second with an underscore:

    RUETCTF{K3RN3L_W1NS_P4TH_R34SS3MBLY}

TOOLS USED:
-----------
- Scapy via the supplied `emu4.py` for packet filtering and reassembly
- Python `hashlib.scrypt` via the supplied `dec2.py`
- Pillow via the supplied `turtle.py` for rendering

FLAG: RUETCTF{K3RN3L_W1NS_P4TH_R34SS3MBLY}
