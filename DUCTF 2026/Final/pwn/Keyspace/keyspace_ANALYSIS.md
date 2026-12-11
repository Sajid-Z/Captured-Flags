# Keyspace Challenge Analysis

## Target
- Redis 8.10.2 at 20.127.24.33:1344
- `redis_git_dirty:1` — custom patched build
- No auth, no DEBUG, CONFIG SET dir/dbfilename protected
- Lua: os=restricted (only `clock`), io/debug unavailable, load/loadstring available
- Modules: redisearch, redistimeseries, redisbloom, vectorset, rejson

## Custom AR* Commands (non-standard, added by patch)
Data structure: flat array of slots storing (user_key, value) pairs interleaved.
- slot 0: user_key (string)
- slot 1: value (string)
- slot 2: user_key2
- slot 3: value2 ...

### Commands discovered:
- `ARINSERT key user_idx value` → appends (user_idx_str, value) to flat array, returns next-insert-index
- `ARGET key slot` → returns value at raw slot N (single value)
- `ARGETRANGE key start end` → returns slots [start..end], OOB reads return empty strings
- `ARSET key slot val [val2...]` → sets slots starting at slot, returns old value
- `ARLEN key` → total slot count
- `ARINFO key` → count, len, next-insert-index, slices, directory-size, super-dir-entries, slice-size
- `ARDEL key user_idx` → delete element by user_key
- `ARDELRANGE key start end` → delete range
- `ARSCAN key cursor count` → returns (cursor, [(user_key, val_slot_idx, value)...])
- `ARLASTITEMS key n` → last N raw slots
- `ARMGET key slot [slot2...]` → multi-get raw slots
- `ARMSET key slot val [slot val ...]` → multi-set
- `ARRING key idx size value [values...]` → ring buffer insertion (returns count)
- `AROP key start end op value` → "ERR unknown operation" (valid syntax, ops TBD)
- `ARSEEK key idx` → returns int (seek to idx?)
- `ARNEXT key ? ?` → needs 4+ args (TBD)
- `ARGREP key ? ?` → needs 3+ args (TBD)
- `ARCOUNT key` → TBD

## Key Observations
1. ARGETRANGE OOB read: reading beyond array end returns empty strings
2. ARSET extends array length: ARSET at slot 100 sets len=101 even if count=4
3. ARRING with positive size works (returns non-trivial values)
4. Negative user_idx in ARINSERT stored as literal string ("--", "-1") due to redis-cli parsing
5. AROP syntax: key start end op value; known invalid ops return "unknown operation"

## TODO
- [ ] Figure out ARRING memory semantics and ring OOB
- [ ] Find valid AROP operations
- [ ] Test ARDELRANGE negative/OOB ranges
- [ ] Explore ARGREP/ARSCAN for data leaks
- [ ] Look for heap corruption via ARRING
