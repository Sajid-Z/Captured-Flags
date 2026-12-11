# SiegeBean — Official CTF Writeup

## Challenge 1: SiegeBean Catalog (Easy)

### Vulnerability Analysis
The search endpoint `/api/beans/search?q=` accepts user input and directly formats it into a raw SQLite SQL query inside `app/routes/beans.py`:

```python
raw_query = f"SELECT id, name, variety, roast, notes, stock_kg FROM beans WHERE name LIKE '%{q}%'"
```

Because user input is not parameterized, input containing single quotes (`'`) breaks out of the SQL string literal.

### Intended Solve Path
1. An attacker sends a quote `'` and observes a database syntax error in the response, confirming SQL injection in SQLite.
2. The `SELECT` query returns 6 columns: `id, name, variety, roast, notes, stock_kg`.
3. The attacker checks `sqlite_master` or infers tables. In white-box, the attacker inspects `database.py` and spots the `secret_vault` table with columns `(id, item_name, secret_data, clearance_level, description)`.
4. The attacker constructs a `UNION SELECT` payload matching 6 columns:
   ```sql
   ' UNION SELECT 1, item_name, secret_data, clearance_level, description, 0 FROM secret_vault --
   ```
5. Requesting `/api/beans/search?q=' UNION SELECT 1, item_name, secret_data, clearance_level, description, 0 FROM secret_vault --` returns the easy flag:
   ```
   ductf{5q1_1nj3ct10n_m4y_h31p_y0u_8u7_n07_41w4y5}
   ```

### Automated Exploit
Run:
```bash
python solve_easy.py http://localhost:8000
```

---

## Challenge 2: Master Bean Vault (Medium)

### Vulnerability Analysis
In `app/crypto_utils.py`, the application issues JWT tokens using RSA (`RS256`), but verifies tokens by inspecting the header algorithm:

```python
alg = header.get("alg")
if alg == "RS256":
    _rsa_public_key.verify(sig, signing_input, ...)
elif alg == "HS256":
    expected_sig = hmac.new(
        PUBLIC_KEY_PEM.encode("utf-8"),
        signing_input,
        hashlib.sha256
    ).digest()
    if not hmac.compare_digest(sig, expected_sig):
        raise ValueError("HMAC signature verification failed.")
```

This is the classic **JWT Algorithm Confusion** vulnerability (CVE-2015-9235 pattern):
* `RS256` is an asymmetric signature algorithm: the server signs with a private key and verifies with the public key.
* `HS256` is a symmetric MAC algorithm: the same key is used to both create and verify the signature.
* When the server allows `HS256`, it mistakenly uses `PUBLIC_KEY_PEM` as the symmetric secret key.
* Because `PUBLIC_KEY_PEM` is publicly available (served at `/api/auth/public-key.pem`), an attacker can sign their own valid tokens using HMAC-SHA256 with the public key string as the HMAC secret!

### Intended Solve Path
1. Log in via `POST /api/auth/login` to obtain a standard guest token.
2. Decode the token (via [jwt.io](https://jwt.io) or CyberChef):
   - Header: `{"alg": "RS256", "typ": "JWT"}`
   - Payload: `{"user": "guest", "role": "guest", "vault_access": "guest", ...}`
3. Attempting `GET /api/vault/admin` with this token returns HTTP 403:
   `"The Master Administrative Vault strictly requires role: 'admin'."`
4. Download the server's public key from `GET /api/auth/public-key.pem`.
5. Craft a new token with:
   - Header: `{"alg": "HS256", "typ": "JWT"}`
   - Payload: `{"user": "admin", "role": "admin", "vault_access": "admin"}`
6. Sign the token with HMAC-SHA256 using the exact string of `public_key.pem` as the secret key.
7. Send a request to `GET /api/vault/admin` with header:
   `Authorization: Bearer <forged_token>`
8. The server accepts the forged token and returns the flag:
   ```
   ductf{jwt_8r34k3r_f3315_11k3_4_w1n_fr}
   ```

### Automated Exploit
Run:
```bash
python solve_medium.py http://localhost:8000
```
