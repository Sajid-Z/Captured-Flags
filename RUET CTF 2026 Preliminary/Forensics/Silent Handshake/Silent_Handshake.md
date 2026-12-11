===============================================================================
RUET CTF 2026 Preliminary - Silent Handshake Writeup
Category: Forensics
Points: 500
Author: DOCTOR_STRANGE
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
Our SOC pulled a single packet capture off a compromised segment inside the
nexora.internal network. Most of the traffic is just encrypted noise like a
modern session. But something there was not correct. So, Reconstruct the
handshake, read the conversation nobody meant for you to see, and then make
their tool talk.

Flag Format: RUETCTF{...}

FILES PROVIDED:
--------------
- silent_handshake.pcap

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   Inspected silent_handshake.pcap (512 frames) with tshark to enumerate
   protocols and conversations. Five streams stood out:
   - UDP DNS query/response for TXT record notes.nexora.internal
   - TLS 1.2 session to cdn.nexora.internal (10.13.37.20:443, ECDHE-RSA)
   - HTTP GET /backup/old-configs/server.key.bak (10.13.37.50:80)
   - TLS 1.2 session to updates.nexora.internal (10.13.37.33:443, ECDHE-RSA)
   - TLS 1.2 session to vault.nexora.internal (10.13.37.9:8443, 462 frames)

2. IDENTIFYING THE WEAK HANDSHAKE

   The DNS TXT response for notes.nexora.internal contained a key clue:
   - "keygen reused last prime + small offset, rotate before audit"

   Inspecting the TLS handshakes revealed that unlike the two ECDHE sessions,
   vault.nexora.internal (port 8443) negotiated cipher suite 0x009d
   (TLS_RSA_WITH_AES_256_GCM_SHA384), which uses static RSA key exchange
   without forward secrecy. Recovering the server's RSA private key allows full
   offline decryption of the session.

3. FACTORING THE VAULT RSA KEY

   Extracted the 2048-bit X.509 certificate for vault.nexora.internal from
   frame 56. While server.key.bak from the HTTP stream turned out to be an
   unrelated old key, the DNS hint indicated that the vault key's primes p and
   q were generated very close to each other.

   Applying Fermat's factorization method to the certificate modulus N:
   - Computed a = isqrt(N) + 1
   - Verified b^2 = a^2 - N is a perfect square on the very first step (i = 0)
   - Recovered p = a + b and q = a - b
   - Derived private exponent d = e^(-1) mod (p - 1)(q - 1) and reconstructed
     the PEM private key (vault.key)

4. DECRYPTING THE TLS SESSION

   Passed vault.key to tshark using the RSA keys UAT option:
   - tshark -r silent_handshake.pcap -o 'uat:rsa_keys:"vault.key",""'

   Decrypting port 8443 exposed two sets of HTTP traffic:
   - 14 JSON messages posted to POST /api/msg
   - A file download via GET /drop/tool.zip (283,761 bytes)

5. READING THE COVERT CONVERSATION

   Exporting HTTP objects and ordering the JSON messages by seq (0..13)
   revealed a conversation between "ghost" and "k4rma":
   - Project codename: "Black Heron"
   - Tool unlock argument: all caps, no spaces -> BLACKHERON
   - Archive password (date they first met, ddmmyyyy): 14 March 2024 -> 14032024

6. EXTRACTING AND RUNNING THE TOOL

   Unzipped tool.zip with password 14032024 to extract a UPX 4.24-packed
   x86-64 ELF binary named "tool" (usage: ./tool <codename>).

   Running:
   - ./tool BLACKHERON

   Printed the flag directly.

TOOLS USED:
-----------
- tshark (PCAP triage, certificate extraction, TLS decryption, HTTP export)
- openssl (X.509 inspection)
- Python 3 + cryptography (Fermat factorization and RSA PEM reconstruction)
- unzip (password-protected archive extraction)

FLAG: RUETCTF{ThE_silENT_haNd5HaKE_Br0KEn_8y_FeRm47_FactOR1z4tiON}
