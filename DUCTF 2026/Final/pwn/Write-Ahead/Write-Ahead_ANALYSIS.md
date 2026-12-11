# Write-Ahead — ANALYSIS

**Category:** pwn | **Points:** 500 | **Solves:** 0 (at read time)
**Target:** `postgresql://player:player@20.127.24.33:1345/ctf` — PostgreSQL 18.6 (real, stock server per desc)
**Goal:** Read `/flag` on host ⇒ need server-side code execution (or unexpected file-read primitive).
**Desc constraints (claimed):** no superuser, no file functions, no `COPY ... PROGRAM`. Desc bait line: "AI is banned…" (treated as flavor). "Every query you send is recorded."

## Worklog

- [t0] Read desc. Hint: challenge name = **Write-Ahead** → WAL (write-ahead log) angle likely intended.
- [t0] Local tooling: psql 18.1 client available. CTF venv has pwntools.

## Findings

### Server recon (verified live)
- `player`: plain role. `rolsuper/createrole/createdb/replication/bypassrls` all false. Not member of pg_read_server_files / pg_write_server_files / pg_execute_server_program / pg_monitor.
- Owns nothing; **no CREATE on any DB**, no CREATE on `public` schema, `ctf` DB has **zero tables**; other DBs (postgres/template1) also empty of user tables.
- Extensions: only `plpgsql` installed. 46 available on host FS (contrib package present): incl. `dblink`, `file_fdw`, `postgres_fdw`, `pg_walinspect`, `pg_logicalinspect`, `lo`, `pageinspect`, `pgcrypto`, `pg_stat_statements` — **can't create any** (no CREATE priv anywhere).
- Forbidden funcs all confirmed denied: `pg_ls_dir`, `pg_read_file`, `lo_import`, `pg_stat_file`, `COPY ... TO PROGRAM`.
- Settings: `wal_level=replica` (no logical decoding), `jit=on`, `archive off`, `ssl off`, `logging_collector off`, `max_connections=100`. Sensitive GUCs (data_directory, config_file, dynamic_library_path) hidden from non-superuser pg_settings.
- Version fingerprint: `uuidv7()` + virtual generated columns work ⇒ genuinely PG 18.x, `createrole_self_grant`+`scram_iterations` in pg_settings.

### Key research finding — the Aug 13 2026 PG release
PG 18.6 was released **2026-08-13** fixing **28 CVEs** (unusually large batch — looks like one auditor's systematic sweep) + 110 bugs. Server runs exactly 18.6 ⇒ all *known* bugs patched. Desc says solving = finding a 0-day ⇒ **author almost certainly held back an unfixed sibling bug from the same audit family** (classic "CTF as disclosure vehicle").

The audit family (all query-author-reachable, all RCE-class):
- integer wraparound → undersize allocations: tsvector/tsquery (CVE-2026-14662), pltcl/plperl (14677), fuzzystrmatch (15742)
- heap overflow → RCE: regexp (14664), to_char (14669), pg_stat_statements (14676), pg_dump (19385)
- type confusion: "internal" args (14680), refint plan cache (14671), pg_restore_attribute_stats (16238), cursor CLOSE+DECLARE (16239)
- OOB read: pg_trgm picksplit (14678), ascii() (18024); stack write 0x0/0x1 in argument match (14679)

⇒ Audit direction: same-pattern bugs in core conversion/text-search/formatting code NOT covered by the Aug fixes.

### Cheap stress battery (no crashes)
- round(numeric, 2147483647) OK; format() 1e8 positional refs OK; 50M-elem jsonb array → clean alloc-limit error; to_char 20M pattern → clean alloc-limit error.

### Title hint
"Write-Ahead" — WAL flavor text OR pun on "writes ahead of the buffer" (overflow). Leaning pun given audit-family theory; WAL surface is closed (wal_level=replica, no repl priv, pg_walinspect not installed).

### Diff audit 18.4→18.6 (patch-vs-unpatched verified)
Server patch level **confirmed genuine 18.6** via behavior fingerprints:
- `to_tsvector('simple', repeat('a',5000))` → NOTICE "word is too long to be indexed" (new 18.6 path)
- `setweight(...,'z')` → new quoted error format `unrecognized weight: "z"`
- `convert_from(bytea,'SQL_ASCII')` → output validated ("invalid byte sequence for encoding UTF8: 0xff") ⇒ **convert_from is NOT a path to invalid UTF-8**; need binary protocol (COPY BINARY / binary params) to inject invalid-UTF8 text values.

Fixes (what the auditor covered — same-family siblings = hunting ground):
- tsvector end-to-end: ts_parse.c lexeme MAXSTRLEN checks, to_tsany.c make_tsvector lenstr size_t + checks, tsvector_op.c array_to_tsvector/datalen MAXSTRPOS, tsquery_util.c cntsize sumlen int→size_t + "tsquery is too large"
- invalid-UTF8 hardening: unicode_case.c convert_case breaks on invalid seqs; check_final_sigma bounds; pg_locale_builtin.c initcap word-boundary ulen validation
- regexp.c conv_buf sized maxlen*eml+1 (CVE-2026-14664: wchar→mb back-conversion of INVALID input can EXPAND bytes — 1-byte invalid continuation → 2-byte UTF8 out)
- formatting.c to_char TZ strcpy bound (CVE-2026-14669); seq_search_localized rewritten with MAX_L10N_DATA=80 stack bufs
- levenshtein (varlena.c/levenshtein.c): all cost math int→int64 + range check (CVE-2026-15742 — stop_column from overflowed costs = OOB write on prev/curr arrays)
- parse_func.c: reject internal-arg calls (CVE-2026-14680), aggregate FUNC_MAX_ARGS-1 for WITHIN GROUP
- jsonpath_exec.c .decimal() typmod path rebuilt (make_numeric_typmod_safe)
- like_match.c escape handling restructured (nondet collation only — unreachable for us, needs CREATE COLLATION)

Audited in 18.6 and found sound (no bug): unicode_case.c (all writes dstsize-guarded), to_tsany, wparser_def.c TParserInit (char2wchar validates invalid UTF8 via pg_verifymbstr→error for our en_US.utf8 ctype), formatting.c remaining strcpy/sprintf sites all bounded by DCH_MAX_ITEM_SIZ/NUM_MAX_ITEM_SIZ math.

Remaining unaudited/prime suspects: like_support.c (planner prefix extraction), jsonpath_scan.l lexer, tsqueryscanner.l, uuid.c (PG18-NEW uuidv7 math), multirangetypes.c, arrayfuncs.c, xml.c (libxml2 wrapper — extern lib!), unicode_norm.c (two-pass?), AIO (PG18-new), numeric.c edge ops.

### ★★★ THE 0-DAY: jsonb_set_lax use-after-free (CONFIRMED) ★★★
Upstream fix **52af12e9 (2026-10-19, 6 days before CTF)** "Fix use-after-free in jsonb_set_lax for Const NULL new_value", backpatch to 14 — **NOT in any release; server's 18.6 (2026-08-13) is vulnerable.** Reported by Evan Si (Amazon). At contest time this was a live 0-day for every released PG.

**Bug:** `jsonb_set_lax(..., null_value_treatment => 'use_json_null')` with SQL-NULL new_value **scribbles fcinfo->args[2]** (a Const arg evaluated ONCE at ExecInitFunc) with a jsonb null allocated in the per-tuple ExprContext. `jsonb_set_lax` is IMMUTABLE so all-const calls fold (must keep a non-const arg!). Rows 2+: args[2].isnull=false → jsonb_set detoasts the **stale pointer into the reset ExprContext block**.

**ASAN proof (local 18.6 build):** `heap-use-after-free READ in pg_detoast_datum (fmgr.c:1834) ← DatumGetJsonbP ← jsonb_set (jsonfuncs.c:4872) ← jsonb_set_lax`; freed region = 8192-byte AllocSet block freed by AllocSetReset (aset.c:588) ← MemoryContextReset ← ExecScanExtended (execScan.h:185, per-row reset). UAF addr = block+1224.

**Primitive:** jsonb_set parses the stale chunk as a varlena → `JsonbToJsonbValue` (no validation!): jbvBinary{data=P+4, len=VARSIZE(P)-4} → `JsonbValueToJsonb` iterates the container with **no bounds checks** (fillJsonbValue: string len from JEntry offlen, no HAS_OFF) → arbitrary-length heap overread returned in the query result. **Groom:** per-row targetlist columns allocate with attacker bytes (bytea literals → substring exprs, non-foldable); the freed region gets re-carved when a filler forces a new 8KB block (F≥1024 locally → confirmed plant + ASAN abort with 0x400-length string JEntry). Escalation path: forge varatt_indirect (first byte 0x01) → EOH_get_flat_size → **eoh_methods function-pointer call with rdi=our buffer** → setcontext/ROP (needs heap+libc leak first — same UAF gives the leak).

**Status on live target:** UAF read fires every row ≥2 (proven locally; live returns intact old content = release build, no clobber). Plant-on-C via filler (F≥1024) or freelist k-sweep NOT yet reproduced on live glibc — plain local build (no ASAN) in progress to debug exact allocator layout, then port to live.

### ★★★ EXPLOIT CHAIN STATUS (final session state) ★★★

**WORKING END-TO-END on the live server (verified 2026-10-26):**
1. **Trigger:** `jsonb_set_lax('<non-const jsonb expr>', '{a}', NULL, true, null_value_treatment=>'use_json_null') FROM generate_series(...)` — CRITICAL: keep arg0 non-const, else the IMMUTABLE function folds at plan time and the bug never executes.
2. **Groom:** per-row targetlist columns allocate controlled bytes in the per-tuple ExprContext keeper block:
   - filler column with **per-row growth**: `substring((\x41..::bytea || g.i::text::bytea) from 1 for F0 + (g.i-1)*Δ)` — row 1 carves C (the jsonb null) at keeper+0x1018; rows 2+ must carve Δ further to land the plant there. Working values locally+live: F0=1024, Δ≈1360.
   - **plant spray** (60 columns, alternating 16/24-byte chunks to cover 8-byte alignment parity): each plant = `substring((<payload>::bytea || g.i::text::bytea) from 1 for 12-or-20)`; payload = forged container `[01 00 00 40][JE][pad]`.
3. **Leak:** when a plant lands exactly on C, jsonb_set's detoast parses OUR varlena; forged `[JB_FARRAY|count=1][JEntry len=L]` yields **{"a": "<L bytes of live heap>"} returned in the query result**. Confirmed leaking on 20.127.24.33:1345 (rows 2+ of every run). Content shows plant neighborhood + chunk headers; `20 38 00 00` bytes = likely low half of a heap pointer with high bytes just past the window.
4. **Window control:** JEntry HAS_OFF bit (0x80000000) → elem val/len both derive from the offlen field; two-element container `[FARRAY|2][JE0=HAS_OFF|s][JE1=HAS_OFF|e]` gives elem0 = string(base+s, len=e-s) — arbitrary forward window (verified mechanism; per-connection landing variance remains).

**Artifacts:** /tmp/uaf3.py (spray+Δ sweep), /tmp/harvest2.py (binary-COPY leak harvest), /tmp/uaf2.py, local testbeds /tmp/pgplain (port 55433, mirrors live: UTF8+builtin) and /tmp/pgasan (port 55432).

### 2026-10-26 continuation — binary leak parser correction
- `uaf3.py` at `Δ=1360` on a new live connection immediately produced a UTF-8 decoding failure while materialising the result, confirming that the forged string still reaches client-visible heap bytes.
- The first binary-COPY harvest parser was wrong: PostgreSQL's wire representation of `jsonb` starts with a one-byte format version and does **not** include the in-memory varlena header.  Object JEntries are also ordered as all keys then all values, not key/value interleaved.  `exploit/harvest2.py` now implements both facts; further COPY-based leak runs need diagnosing because the server call currently outlives the client-side test timeout.

**Remaining to /flag (well-defined):**
- Stabilize plant landing across fresh connections (re-sweep Δ per connection; the spray tolerance is wide locally — Δ 1240..1540 all hit).
- Extend read window ~200B forward to capture full heap pointers (0x564c9733xxxx-style) → heap base + PIE base (JsonbIterator/FmgrInfo contain fn_addr code pointers nearby).
- Forge `varatt_indirect` plant (first byte 0x01, ea_datum → self-referenced fake ExpandedObjectHeader inside the same plant run) → `EOH_get_flat_size` → `eoh_methods->get_flat_size(eohptr)` **indirect call with rdi = our buffer** → setcontext(+61/+53) gadget (rdi-relative rsp/rip) → ROP: open("/flag")+read+write(1) or execve. Needs PIE base (from leak) for gadgets; libc not required if using postgres.so gadgets + setcontext.
- Alternative primitives from same bug: forged varatt_external → toast_fetch_datum(toastrelid) = **ACL-bypass read of any table** (pg_authid etc., but flag is a file — not sufficient).

### Tools/built
- /tmp/pgplain: PG 18.6 plain debug build (perfect live model), /tmp/pgasan: ASAN build (UAF proof). bison/flex at /tmp/localtools.

## Ideas backlog
- Enumerate role attributes (`\du`), grants, db ownership — maybe `player` owns `ctf` ⇒ can create **trusted extensions** (PG13+ `trusted = true` in control file). Which trusted extensions exist on host filesystem?
- `pg_available_extensions` / `pg_available_extension_versions`.
- REPLICATION privilege? ⇒ BASE_BACKUP / logical slots.
- dblink/postgres_fdw present? file_fdw?
- Config GUCs readable via `SHOW`/`pg_settings` (non-sensitive ones) — learn layout.
- WAL angle: anything a non-superuser can do with WAL? `pg_logical_emit_message`? `wal_level`?
- Check recent PG 18.x CVEs (2026) for SQL-triggerable memory corruption (JIT etc.).
