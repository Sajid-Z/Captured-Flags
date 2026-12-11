# GATEKEEPER 8877 v3.0 — Participant-Only Terminal Walkthrough

This walkthrough is designed to work with **only the participant archive `gatekeeper.zip` and this document**. The cryptographic parameters and obfuscated commitment bytes used in the final script are values recovered by inspecting the participant ELF; the script then independently extracts and verifies the records, recovers their order, and asks the participant binary to validate the result.

> Run this only on a Linux x86-64 environment. The supplied ELF uses OpenSSL 3's `libcrypto.so.3`. Do not upload the author archive to the challenge host or distribute it to players.

## 1. Extract and inspect the participant archive

Put the participant ZIP in an empty working directory and name it `gatekeeper.zip` (or change the filename below to match yours):

```bash
unzip -t gatekeeper.zip
mkdir -p gk-work
unzip -q gatekeeper.zip -d gk-work
cd gk-work/gatekeeper-8877-v3-rev-player
find . -type f -printf '%p (%s bytes)\n' | sort
file gatekeeper.bin evidence/*
```

You should see `gatekeeper.bin`, four evidence artifacts, and six vendor-portal records. The artifacts use different file formats; some records are embedded in metadata or in a nested package.

Read the visible text records and inspect printable strings in the evidence:

```bash
for f in vendor_portal/*; do echo "===== $f ====="; cat "$f"; done
strings -a evidence/asset_01.png
strings -a evidence/asset_02.pcapng
strings -a evidence/asset_03.bin
unzip -l evidence/asset_04.pkg
unzip -p evidence/asset_04.pkg manifest.ini
```

Do not assume that filenames, directory order, or the binary's displayed `ORDER:` line tells you the flag-fragment order.

## 2. Inspect the executable

```bash
chmod +x gatekeeper.bin
file gatekeeper.bin
ldd gatekeeper.bin
readelf -h gatekeeper.bin
strings -a gatekeeper.bin | grep -E 'usage:|STATE ACCEPTED|STATE REJECTED|ORDER:|SELFTEST|candidate|request'
```

The executable is a stripped Linux x86-64 ELF. Its command-line interface supports a diagnostic request, a candidate flag, and a self-test. Some internal strings and constants are obfuscated, so printable strings alone are not the full solution.

If available, inspect the disassembly and read-only data:

```bash
objdump -d -M intel gatekeeper.bin | less
objdump -s -j .rodata gatekeeper.bin | less
```

The key deductions are:

- The accepted request is HTTP-like and has a 76-byte decoded body.
- The body contains 64 zero bytes, the marker `AGP2SEAL`, and a 32-bit little-endian nonce `0xd8c2a747`.
- Each fragment key uses modular exponentiation followed by SHA-256.
- Each blob ends with a 12-byte HMAC tag; authenticate before trusting the decrypted fragment.
- A SHA-256 commitment embedded in the ELF can be recovered by reversing the simple bytewise obfuscation. It identifies the correct order of the ten fragments. The displayed diagnostic order is a decoy.

The following script packages those deductions into a reproducible solve. It uses **only this participant directory**, Python's standard library, and the participant binary. No external Python packages are needed.

## 3. Create the standalone solver

Copy and paste this entire command block into the terminal while your current directory is `gk-work/gatekeeper-8877-v3-rev-player`:

```bash
cat > solve_from_player.py <<'PY'
#!/usr/bin/env python3
from pathlib import Path
import base64, hashlib, hmac, itertools, re, subprocess, zipfile, os, sys

# Values recovered from the participant ELF during the reversing steps described in this guide.
P = 0xf095f27ec56db949f16eb4b79fd8944e93d27b86937e2aabc52c288dd5c8e9cf
G = 5
D = 0xd17620f7d287052c21839f06408dce1d82e74cb8ed2fed2e0770c1e6e660e883
MAGIC = b'AGP2SEAL'
NONCE = 0xd8c2a747
OB_FLAGHASH = bytes([5,252,255,23,139,131,232,130,23,198,250,89,123,65,225,162,196,197,8,242,184,236,196,8,252,16,199,9,85,191,107,175])
DEOBF_KEY = bytes([0x4B,0x9E,0x2D,0x77])
PLAYER = Path('.')
BIN = PLAYER / 'gatekeeper.bin'
if not BIN.exists():
    found = list(Path('.').rglob('gatekeeper.bin'))
    if len(found) != 1: raise SystemExit('Run from extracted participant directory or its parent.')
    BIN = found[0]; PLAYER = BIN.parent

# Records can be in ordinary files or in the embedded ZIP package.
def parse(data):
    em = re.search(rb'(?:EDGE|edge|record)\s*[=:]\s*([A-Za-z0-9]+)', data)
    bm = re.search(rb'(?:BLOB|blob)\s*[=:]\s*([A-Za-z0-9+/]+={0,2})', data)
    return (em.group(1).decode(), bm.group(1).decode()) if em and bm else None
records = {}
for path in PLAYER.rglob('*'):
    if not path.is_file(): continue
    data = path.read_bytes()
    if data.startswith(b'PK\x03\x04'):
        try:
            with zipfile.ZipFile(path) as z:
                for name in z.namelist():
                    rec = parse(z.read(name))
                    if rec: records[rec[0]] = rec[1]
        except zipfile.BadZipFile: pass
    rec = parse(data)
    if rec: records[rec[0]] = rec[1]
expected = {'K9','A3','Q7','M2','R8','B4','T1','H6','C5','P0'}
if set(records) != expected:
    raise SystemExit(f'Expected 10 records; found {sorted(records)}')
print(f'[1/5] Extracted {len(records)} records from participant artifacts.')

# Recreate the diagnostic request. It has 64 zero bytes + marker + little-endian nonce.
body = bytearray(76); body[64:72] = MAGIC; body[72:76] = NONCE.to_bytes(4, 'little')
request = PLAYER / 'request_generated.txt'
request.write_text('POST /api/diagnostic HTTP/1.1\nX-Mode: review\nX-Len: 76\n\n' + bytes(body).hex() + '\n')
os.chmod(BIN, 0o755)
res = subprocess.run([str(BIN.resolve()), '--request', str(request.resolve())], capture_output=True, text=True)
print(res.stdout, end='')
if 'STATE ACCEPTED' not in res.stdout: raise SystemExit('Binary rejected the reconstructed diagnostic request.')
print('[2/5] Diagnostic state accepted.')

def key_for(edge):
    s = pow(G, D * (int(edge[1]) + 1), P)
    return hashlib.sha256(s.to_bytes(32, 'big')).digest()
def decode(edge, token):
    m = re.match(r'^[A-Za-z0-9+/]+={0,2}', token)
    if not m: raise ValueError(f'{edge}: no Base64 token')
    tok = m.group(0); tok += '=' * ((-len(tok)) % 4)
    raw = base64.b64decode(tok, validate=True)
    ct, tag = raw[:-12], raw[-12:]
    k = key_for(edge)
    if not hmac.compare_digest(tag, hmac.new(k, b'tg' + ct, hashlib.sha256).digest()[:12]):
        raise ValueError(f'{edge}: HMAC verification failed')
    stream = bytearray(); counter = 0
    while len(stream) < len(ct):
        if counter > 255: raise ValueError('keystream counter overflow')
        stream.extend(hmac.new(k, b'ks' + bytes([counter]), hashlib.sha256).digest()); counter += 1
    return bytes(a ^ b for a, b in zip(ct, stream)).decode()
fragments = {edge: decode(edge, records[edge]) for edge in expected}
print('[3/5] All ten HMAC tags verified; fragments:')
for edge in sorted(fragments): print(f'  {edge}: {fragments[edge]!r}')

# Reverse-engineered obfuscated commitment bytes from the ELF's read-only data.
target = bytes(v ^ DEOBF_KEY[i % 4] ^ ((i * 3 + 7) & 0xff) for i, v in enumerate(OB_FLAGHASH))
labels = sorted(fragments)
flag = None
for count, order in enumerate(itertools.permutations(labels), 1):
    candidate = ''.join(fragments[x] for x in order)
    if hashlib.sha256(candidate.encode()).digest() == target:
        flag = candidate
        print('[4/5] Commitment matched; order:', ' '.join(order))
        break
if flag is None: raise SystemExit('No fragment order matched the embedded commitment.')
res2 = subprocess.run([str(BIN.resolve()), '--request', str(request.resolve()), '--candidate', flag], capture_output=True, text=True)
print(res2.stdout, end='')
if 'ACCEPTED: commitment valid' not in res2.stdout: raise SystemExit('Binary did not accept reconstructed flag.')
print('[5/5] Participant binary accepted the recovered flag:')
print(flag)
request.unlink(missing_ok=True)
PY
python3 solve_from_player.py
```

The script performs all of the following from the player files:

1. Finds all ten `EDGE`/`BLOB` records, including the record inside the nested ZIP package.
2. Constructs the diagnostic request and confirms the binary accepts the state.
3. Derives each edge key using `SHA256(I2OSP(pow(5, D * (i+1), P), 32))`.
4. Verifies every HMAC tag before decrypting its fragment.
5. Reverses the ELF's bytewise obfuscation of the SHA-256 commitment.
6. Searches the 10! possible orders and keeps the order whose concatenation hashes to that commitment.
7. Submits the resulting candidate to the participant binary for final validation.

The constants in the script are not read from author-only files. They are the recovered values from the ELF's obfuscated data and key-derivation routine. The script derives the fragment order instead of hardcoding it.

## 4. Expected result

The important output should look like this (some diagnostic lines may vary by environment):

```text
[1/5] Extracted 10 records from participant artifacts.
STATE ACCEPTED
ORDER: A3 P0 M2 C5 Q7 T1 B4 H6 K9 R8
[2/5] Diagnostic state accepted.
[3/5] All ten HMAC tags verified; decrypted fragments:
...
[4/5] Commitment matched; order: K9 A3 Q7 M2 R8 B4 T1 H6 C5 P0
STATE ACCEPTED
ORDER: A3 P0 M2 C5 Q7 T1 B4 H6 K9 R8
ACCEPTED: commitment valid
[5/5] Participant binary accepted the recovered flag:
DUCTF{m0d3xP_m4K3s_7He_W0rLd_g0_r0uNd_wH3n_y0u_k3eP_7He_5t4T3_m4cH1nE_fl4t_4nd_7He_57r1ngS_h1dd3n}
```

The `ORDER:` line remains the intentionally misleading diagnostic order. The correct order is the one found by matching the SHA-256 commitment and confirmed by the binary's candidate validation.

## 5. Why the verification matters

- **Extraction is not enough:** a blob is not accepted until its HMAC tag verifies.
- **Decryption is not enough:** printable fragments do not establish the correct sequence.
- **The displayed order is not authoritative:** the commitment search establishes the sequence.
- **The final binary check is the last confirmation:** `ACCEPTED: commitment valid` means the recovered candidate matches the embedded commitment.

## Troubleshooting

### `Permission denied`

```bash
chmod +x gatekeeper.bin
```

### `libcrypto.so.3` is missing

```bash
ldd gatekeeper.bin
```

Use a compatible Linux x86-64 environment with OpenSSL 3's crypto library available.

### The solver cannot find ten records

Run it from the extracted participant directory that contains `gatekeeper.bin`, `evidence/`, and `vendor_portal/`. Confirm the ZIP was extracted completely and that no artifacts were renamed or edited.

### An HMAC check fails

Do not modify the Base64 fields. In particular, the PNG comment has trailing forensic noise after its canonical Base64 token; the script deliberately takes the canonical token and ignores that trailing noise. A tag mismatch indicates the record, label, or recovered key does not match.

### No fragment order matches the commitment

Check that all ten fragments authenticated successfully and that the recovered commitment bytes and deobfuscation rule were transcribed correctly. Do not replace the order search with the binary's printed `ORDER:` sequence.

