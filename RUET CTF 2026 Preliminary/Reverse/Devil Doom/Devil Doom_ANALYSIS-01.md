# Devil Doom - Challenge Analysis

## Challenge Info
- **Name:** Devil Doom
- **Category:** Reverse
- **Points:** 500
- **Author:** LOKI
- **Flag Format:** `RUETCTF{...}`
- **Description:** A rogue combat simulation recovered from Castle Doom's neural vault challenges Avengers trainees to breach five Latverian Defense Sectors.

## Extracted Files (`files/dist/`)
- `DoomsdayProtocol.exe` (17,408 bytes) - PE32+ executable (GUI), x86-64, 2 sections
- `UnityPlayer.dll` (53,760 bytes) - PE32+ DLL, x86-64, 3 sections
- `GameAssembly.dll` (101,376 bytes) - PE32+ DLL, x86-64, 11 sections
- `DoomsdayProtocol_Data/boot.config` (203 bytes) - ASCII text
- `DoomsdayProtocol_Data/DoomsdayAssets.pak` (8,884 bytes) - binary data
- `DoomsdayProtocol_Data/il2cpp_data/Metadata/global-metadata.dat` (640 bytes) - binary data

## Findings Log
- Initial unpacking complete. Noticeably small PE sizes for a Unity IL2CPP app — this is likely a custom-crafted pseudo-Unity crackme/simulator.
- **`boot.config`** contains:
  - `scripting-runtime-version=il2cpp-doomsday`
  - `stark-calibration=6a9f2d1c84e03b5772c1a49e08d35b2f`
- **`global-metadata.dat`** (640 bytes) has magic `DOOM`, decoy string `DOOM_ILLUSION{m3t4d4t4_d3c0y_tr1ck3d_y0u}`, plus a 256-byte table at `0x100..0x1ff` and 128 bytes at `0x200..0x27f`.
- **`DoomsdayAssets.pak`** (8,884 bytes) starts with `36 dc 95 e8 05 00 00 00` (5 entries/sectors?).
- **PE Structure Analysis:**
  - `DoomsdayProtocol.exe`: `.text` (`0x3726` bytes), `.rdata` (`0x800` bytes). EntryPoint `0x1000`.
  - `UnityPlayer.dll`: `.text` (`0xbe9e` bytes), `.rdata`, `.data`. Exports `UpBootSim @ 0x1000`. Strings include `SECTOR 616-X BREACHED`, `TIMELINE VIOLATION`, `[M:SND]`, `[M:MUT]`, `TOOB`, `GMODD`, `CKAP`, `DMET`, `16MOODma`.
  - `GameAssembly.dll`: `.text` (`0x3986` bytes), `.rdata`, `.data`, plus custom sections `.seal`, `.sec0`..`.sec4`, `.vmx1`, `.vmx2`. Exports `GaDispatch @ 0x1000`.

### `DoomsdayProtocol.exe` (Bootstrap & Integrity Loader)
- **No static IAT**: resolves APIs dynamically via PEB walk + export name hashing (`FUN_140002ae0`).
  - `LoadLibraryA`, `GetProcAddress`, `ExitProcess`, `GetCurrentThread`, `GetThreadContext`, `VirtualQuery` (`kernel32.dll`), `NtQueryInformationProcess` (`ntdll.dll`).
- **Anti-debug / Anti-tamper checks** accumulate a bitmask `uVar24` (0 on clean execution):
  - PEB `BeingDebugged` & `NtGlobalFlag & 0x70` (bit 0)
  - `NtQueryInformationProcess` DebugPort / DebugFlags / DebugObjectHandle (bit 1)
  - `GetThreadContext` DR0..DR3 hardware breakpoints (bit 2)
  - `rdtsc` timing delta (bit 3)
  - Prologue hook check on `UpBootSim`, `GaDispatch`, `LoadLibraryA` (bit 4)
  - Loaded module name hash blocklist (bit 5)
  - `VirtualQuery` page protection check (`0x20`/`0x80`, bit 11)
- **Opaque Predicate**: `FUN_1400031f0` always returns `0`.
- **Integrity Digest (`FUN_1400044e0` / `FUN_140003520`)**: Custom 48-byte sponge/permutation (Gimli-like with pre-whitening) hashing `.text` of `UnityPlayer.dll`, `GameAssembly.dll`, and `DoomsdayProtocol.exe`, then computing `boot_token` = `H("BOOT616" || h_unity || h_ga || h_exe || u32(tamper_mask))`.
- Calls `UnityPlayer.dll!UpBootSim(0x616d444f4f4d3631 /* "16MOODma" */, tamper_mask, boot_token)`.

### `UnityPlayer.dll` (Boot, Pak Loader, Engine & Renderer)
- Verifies magic `0x616d444f4f4d3631` (`16MOODma`).
- Performs additional anti-debug checks (`GetThreadContext`, module list, `rdtsc`).
- Reads `DoomsdayProtocol_Data\boot.config`, extracts `stark-calibration=` (16-byte hex key).
- Reads `DoomsdayProtocol_Data\il2cpp_data\Metadata\global-metadata.dat`, derives key with `stark-calibration`, decrypts bytes `0x200..0x27f` with keystream (`FUN_1800040b0`, tag `0x616d3031` = `"10ma"`), verifies `"DMET"` header and custom CRC32 (`FUN_180004350`).
- Reads `DoomsdayProtocol_Data\DoomsdayAssets.pak`, verifies magic `0xe895dc36`, count = 5, CRC32, decrypts 5 directory entries (`0x78` bytes, tag `"0KAP"`), then decrypts & RLE-decompresses (`0xfe` marker) 5 sector blobs (`0x1290` bytes each, tag `"CKAP"`).
- Hashes all 5 decrypted sector records via `FUN_180004ca0` into `local_e00` (32 bytes).
- Computes `.text` digests of `GameAssembly.dll` and `DoomsdayProtocol.exe`, then initializes `GameAssembly.dll!GaDispatch(1, state_ctx)` and runs the game loop calling `GaDispatch(2, frame_ctx)` at ~60fps, rendering pixels/audio and outputting the flag from `local_7dc` once `local_835 != 0 && local_836 != 0`.

### `GameAssembly.dll` & Layer Decryption Progress
- `GaDispatch(1, ctx)` performs another anti-debug suite (`FUN_180002a90`), checks `UpBootSim` & `GaDispatch` prologues, skips decoy branch via opaque predicate `FUN_180003370`, and derives the 32-byte `.vmx1` key from `"VMX1_DOOR_616"`, hardcoded constants, `DMET[0x24..0x34]`, `boot_token`, and clean flags.
- **Verified offline decryption (all CRCs passed):**
  - `global-metadata.dat` -> `DMET` (`CRC match: True`)
  - `DoomsdayAssets.pak` -> 5 sector records (`0x1290` bytes each, all 5 CRCs & RLE decompressions valid)
  - `.vmx1` (`0x2266` bytes) -> `CRC = 0x5889a8e5` (`True`), next stage loader for `.vmx2`.
  - `.vmx2` (`0x9635` bytes) -> `CRC = 0x5a25c8eb` (`True`), decrypted using `"VMX2_SANCTUM"`, `H(vmx1)`, `H(DoomsdayProtocol.text)`, `DMET[0x04..0x14]`, and clean flags via a 10-round ARX stream cipher.
- **`UnityPlayer.dll` `h_pak` (`FUN_180004ca0`)**:
  - Verified via Unicorn emulation against machine code, yielding `h_pak = 84e616d00400c584c897e2a028b885926d81db0b14feb2141fdc453c0c44455a` (`local_e00` / `param_2 + 0x48` passed to `GaDispatch`).
- **`GameAssembly.dll` `.seal` & `DAT_1800061e0` (`VMX2` Context)**:
  - `.seal` (`0x180007000`) holds magic `SEAL`, sizes/CRCs for `.vmx1`, `.vmx2`, and `.sec0`..`.sec4`, the decoy string `DOOM_ILLUSION{s0v3r31gn_f4k3_vm_s34l_616}`, and static bytes including `DAT_1800060d0` (`91e4c07b3a5f8812d604b7e319a25c48`).
  - `GaDispatch(1, param_2)` constructs `DAT_1800061e0` and invokes `vmx2(1, &DAT_1800061e0, 0, 0)`:
    - `+0x00`: `0x32584d56` (`"VMX2"`), `+0x04`: `0x9635` (`vmx2` size), `+0x08`: decrypted `vmx2` buffer, `+0x10`: decrypted `vmx1` buffer (`0x2266` bytes at `+0x18`).
    - `+0x30..+0x50`: encrypted `.sec0`..`.sec4` pointers; `+0x58..+0x68`: sizes (`0x14c6, 0x1516, 0x1546, 0x14c6, 0x2a36`); `+0x6c..+0x7c`: expected CRCs (`0x19d9c984, 0xad7db334, 0xaa0f11f3, 0xc7c383f1, 0x67603715`).
    - `+0x80`: `&DAT_1800060d0` (16 bytes); `+0x88`: `&DAT_180006090` (`boot_token`); `+0x90`: `&DAT_1800060b0` (`h_pak`).
    - `+0x98/+0xa0`, `+0xa8/+0xb0`, `+0xb8/+0xc0`: module `.text` buffer pointers/sizes (`pcVar25`, `pcVar18`, `pcVar19` from `UpBootSim`); `+0xc8/+0xd0/+0xd8`: module digest buffers (`DAT_180006050`, `DAT_180006070`, `DAT_180006030`).
    - `+0xe0`: `work_buf + 0x758`, `+0xe8`: `&tamper_mask`, `+0xf0`: `pak_records` (`5 * 0x1290`), `+0xf8`: `&DAT_180006000` (`[0x64, 1, 0x28, 0x16a, ...]`), `+0x100`: `out_buf` (`0x4a0`), `+0x108`: `work_buf` (`0xa80`), `+0x110..+0x138`: dynamically resolved WinAPIs and callback `FUN_180002a90`.

### `.vmx2` & Sector Chaining Architecture (`vmx2.bin`)
- **ABI Note:** `vmx2.bin` uses Windows x64 calling convention (`RCX, RDX, R8, R9`), whereas raw binary loading in Ghidra shifted `param_3`/`param_4` relative to assembly registers (`rcx = op`, `rdx = &DAT_1800061e0`).
- **Initialization (`entry`, `op=1`):**
  - Verifies `"VMX2"` magic and `work_buf` (`[rdx+0x108]`), calls `ctx+0x138` (`FUN_180002a90`, expected `0x24aaf81f`), initializes `work_buf + 0x738` and `chain_0` (`work_buf + 0x778`) using `h_pak` (`*(ctx+0x90)`), `DAT_1800060d0` (`*(ctx+0x80)`), etc., writes `"SIM ACTIVE"` at `work_buf + 0xa00`, and invokes sector 0 setup.
- **Sequential Sector Loader (`0x66f0` / `FUN_200066f0`):**
  - Decrypts `.sec{i}` (`i = 0..4`) on demand: derives a 32-byte key via `0x2f80`/`0x3070`/`0x30f0` (`"SECK"` `0x5345434b`) over:
    1. `work_buf + 0x738` (32 bytes)
    2. `H(*(ctx+0x8))` = 32-byte hash (`0x2e70`) of decrypted **`vmx2.bin`** (`0x9635` bytes, `*(ctx+0x4)` — not `.text`)
    3. Prior sector chain digest (`32` zero bytes for sector `0`, else `work_buf + 0x798 + (i-1)*0x20`)
    4. `*(ctx+0x80)` = `DAT_1800060d0` (16 bytes)
    5. 4-byte sector index (`i`)
  - Decrypts `.sec{i}` with stream cipher `0x9380` using `param2 = 0x53454330 + i * 0x111` and checks `crc32_custom` (`0x9550`) against `[ctx + 0x6c + i*4]`.
- **Execution & Progression (`VMX3` & Bytecode VM):**
  - Each decrypted sector is a `VMX3` payload; sector completion (`FUN_20007570`) invokes a custom bytecode VM (`FUN_20005a70`) to derive the next `chain` digest (`work_buf + 0x798 + i*0x20`) required to decrypt the subsequent `.sec{i+1}`.
  - Completing Sector 4 invokes `.sec4` `VMX3` mode `3` to write the real flag (`work_buf + 0xa40`) and set the completion flag (`work_buf + 0x89c = 1`).
  - Identified decoy flags to ignore: `DOOM_ILLUSION{m3t4d4t4_d3c0y_tr1ck3d_y0u}` (`global-metadata.dat`), `DOOM_ILLUSION{s0v3r31gn_f4k3_vm_s34l_616}` (`.seal`), `DOOM_ILLUSION{TAMPER}` (`FUN_20003420`).

### Previous Status (superseded, see Session 2 below)
- Was paused before `.sec0` decryption & Sector 0–4 solving.
- Disassembly of `vmx2.bin` (`0x0..0x350`, `0x66f0..0x6d00`) and inspection of `GameAssembly.dll` (`DAT_1800061e0`) identified the two key inputs needed for `.sec0` (`H(vmx2_dec)` and `DAT_1800060d0` at `ctx+0x80`) and confirmed Windows x64 ABI for Unicorn emulation (`vmx2.bin`).
- Next step when resuming: decrypt & verify `.sec0` (`CRC == 0x19d9c984`), then solve and chain Sectors `0..4` sequentially to obtain the `RUETCTF{...}` flag.







---

## Session 2 (2026-12-08): full Unicorn emulation + gameplay

All work files are in `Reverse/Devil Doom/work/` (copied prior scratch outputs into `work/decrypted/`).

### Tooling built (all in `work/`)
- `vmx2_win.c`, `vmx1_win.c`, `sec0_dec.c`, `sec1_dec.c`: Ghidra re-decompiles using the **Windows x64 cspec** (`gh/Dec.java` headless script). These have the correct args; the old `vmx2.c` has them shifted.
- `harness.py`: Unicorn harness. It maps GameAssembly.dll at 0x180000000 (no relocs) plus UnityPlayer/exe images, builds the UnityPlayer->GaDispatch param struct ('GMOD', DMET[0x24:0x34] @+0x18, boot_token @+0x28, h_pak @+0x48, keyed-BOOT(GA .text) @+0x68, keyed-BOOT(exe .text) @+0x88, sizes @+0xa8, ptrs UP/GA/EXE .text @+0xb8/+0xc0/+0xc8, pak_records @+0xd0, UpBootSim @+0xd8), and runs the **real `GaDispatch(1)`**.
  - Hooks: `FUN_180002630` (PEB API resolver) returns stubs keyed by hash. 0xb9438aee=VirtualAlloc, 0x5d8ec7d5=VirtualProtect, 0x5efa8570=VirtualQuery, 0xa5aea03b=QueryPerformanceCounter, 0x348318f4=NtQueryInformationProcess.
  - `FUN_180002a90` (anti-debug callback) is replaced by its clean formula `v=rol(p^0xd00d616d,11)*0x9e3779b1+0x517cc1b7; ret=rol(v,19)^v`, checked against 0x616d0001->0x24aaf81f, 0x616d0010->0x6c48a72f, 0x616d0020->0x22c35363.
  - Result: GaDispatch(1)=1, vmx1 decrypts vmx2 and writes wb+0x758, vmx2 init gives "SIM ACTIVE", and **.sec0 decrypts with a valid CRC**.
- `game.py`: `Game` class. `step(buttons, ch)` calls `GaDispatch(2, frame)`; the frame struct is {u32 buttons, u32 char, u32 roll, 0, u64 outbuf}, with `roll=rol(roll+0x9e3779b1,5)` starting at 0x1021. It also has `state()`/`show()` (ASCII map) and `snap()`/`restore()`.
  - Buttons: 1=left, 2=right, 4=jump, 8=restart sector. Char = typed key (hex digits, '\r' submits, 8=backspace).
  - Out buffer ints: [0]=sector, [1]=deaths, [2]=frame ctr (wb+0x890), [3]=time left, [4]=key collected (wb+0x910), [6]=switch seq (wb+0x940), [7]=wb+0x920, [10]=gravity dir (wb+0xc), [0xb],[0xc]=player x,y, [0xd],[0xe]=vel, [0xf],[0x10]=exit x,y. Map is 22x40 at +0x90 (20px tiles). Msg is at +0x41c, flag at +0x45c (copied from wb+0xa40).
- `search.py`: best-first search over macro actions (4 frames each) with snapshots. Deaths are pruned. **Bug fixed:** it now restores the start state before returning.
- `vm.py` / `svm.py`: Python re-implementation of the bytecode VM `FUN_20005a70` (concrete + z3 symbolic with branch exploration).
  - Opcodes: 0 nop, 1 movi, 2 mov, 3 add(d+s+imm), 4 sub(d-(s+imm)), 5 xor3, 6 and/or(flag), 7 rol, 8 ror, 9 (s|1)*d+imm, 10 load mem[(s+imm)&63], 11 store, 12 cmp, 13 jmp, 14 jz, 15 jnz, 16 jc, 17 ja, 18 mix, 19 rekey, 20 sys (exec mode only), 21 halt (returns reg d), 22 push, 23 pop, 24 call, 25 ret, 26 opcode-perm swap, 27 hash, 28 nibble sbox, 29 mulhi^imm, 30 shl/shr, 31 rol(s^d,flags)^imm.
  - Opcode table is a xorshift Fisher-Yates permutation seeded by `p4^0xa55a616d`. The per-pc key is `rol((pc*0x9e3779b1)^p4, pc*5)+0x7f4a7c15`, and `imm = rol(k,13)*0x85ebca6b ^ hi`. `FUN_20008100` is an opaque predicate (always 0), so `FUN_200080c0`=add and `FUN_20009270(a,b)`=a-b.

### Game mechanics (vmx2 op=2)
- Tiles: 1/4/0x12 = solid, 2/3/0x10/0x11 = hazards, 9 = "ILLUSION PORTAL" death, 7 = key (wb+0x910 := 1, plus event), 10..13 = switches a..d (sequence nibbles accumulate in wb+0x940), 0x13 = terminal (code entry), 0xe = energy, 0xf = sector-3 item, 8 = exit.
- **Sector completion check:** player near exit + key==1 + per-sector condition + terminal solved (wb+0x8a4). Then `FUN_20006f90` runs the record's check-VM (rec+0xa90, len rec+0x40c, p4 rec+0x4c), with mem=[code1, code2/0, rec40^0x5a3c616d or 0, state value].
  - S1: wb+0x940 == **0x3142**, which means switch order **c, a, d, b**. One 8-hex code.
  - S2: wb+0x920 == rec[0x54]. Two codes.
  - S3: wb+0x930 == 1. Two codes.
  - S4: wb+0x9f0==1 and wb+0x9d0!=0. Two codes.
- Completion `FUN_20007570` runs the chain-VM (rec+0x590). Its inputs are wb+0x738, rec fields, tamper flags, state values and **4 event accumulators wb+0x980..0x9bc**. The sector module (VMX3) then runs in mode 2 (verify) and mode 3. Mode 3 rehashes wb+0x738 with module digests and writes the sector-4 flag to wb+0xa40 (must start "RUE").
- Event accumulators (`FUN_200070c0`) are **XOR-accumulated** H(wb+0x738||event) values, so they don't depend on order. Duplicate events would cancel out.
- The next sector's key = f(wb+0x738, H(vmx2), H(prev decrypted sec), DAT_1800060d0, i), checked by CRC. **Each sector's CRC acts as an oracle that confirms the previous sector was completed correctly.**
- Death/restart (`FUN_200035d0`) resets everything: map, switches, codes, event accumulators, frame counter.
- Per-frame record scripts (rec+0x410):
  - S0: sets the exit and writes a tile once x>0x281.
  - S1: flips gravity while 0x118<=x<=0x208.
  - S2: teleports the player to x=0x230 when x>=0x230.
  - S3: if wb+0x930!=1 and x>=0x1b8, teleports to x=0x3c.
  - S4: sets the exit and writes a tile at x>=0x2a9.

### Progress
- **Sector 0 SOLVED by search** (key at r16c18, then exit r18c36). The path is saved in `work/path_s0.pkl` and replays deterministically (sector -> 1, 0 deaths). **Sector 1 decrypts with a valid CRC.** Sector 0 has no terminal code.
- **Sector 1 terminal code = `7A49C31E`** (z3 on the check VM, verified concretely in `vm.run` -> returns 1).
- Sector 1 ("CHRONAL BRIDGE") map: switches a r16c7, b r13c18, c r15c22, d r16c31, terminal J (0x13) r18c35, exit r18c37, ceiling row 0 = hazard 3.
  - **Problem:** rec[0x50] = 72-frame limit, and the sec1 module also kills at frame > 0x5e. One legit life is physically too short.
  - **Planned workaround (not yet applied):** zero wb+0x890 before every frame. The frame counter is not part of any chain hash, and the next sector's CRC will verify the run. In `game.py`, add `s.freeze` and in `step()` write 0 to wb+0x890 when it's set. Add gravity `I[10]` to the search state key.

### Next steps when resuming
1. Apply the freeze patch. Search S1: c (I[6]==3) -> a (0x31) -> d (0x314) -> b (0x3142) -> stand on terminal (out byte 0x400==1) -> type `7A49C31E` + '\r' (check out byte 0x401==1) -> exit. Confirm sector 2 loaded (wb+0x860 bit 2).
2. Sectors 2-4: decrypt each sector module from wb+0x838+8*i (dump as before) and read its mode 2/3 checks. Solve the two codes with `svm.solve` using the current state values. Play with search.
3. After sector 4, read the flag at wb+0xa40 / out+0x45c (must start with `RUETCTF{`).
- Decoys to ignore: `DOOM_ILLUSION{...}` strings, "TIMELINE CORRUPTED" (bad sector-4 finish).

## Session 3 (2026-12-08): resuming sector route solve

- Replayed the saved Sector 0 path and confirmed Sector 1 starts at `(x=40,y=362)`, with zero deaths, gravity mode `1`, and switch accumulator `0`.
- `Game.freeze` is present in `work/game.py`; it zeros the Sector 1 frame timer before each emulated frame. This is needed because the shipped Sector 1 timer is 72 frames, while the required switch/terminal/exit route is longer.
- Updated `work/search.py` to mark states visited when enqueued and include switch, item, terminal, and gravity state in the deduplication key. This avoids storing repeated large Unicorn snapshots and preserves states that differ in puzzle progress.
- The A* route search proved too slow for this platform (large Unicorn snapshots, over 11 minutes without reaching the first switch), so it was stopped.
- **Key finding:** VMX2's integrity-checked state encoder `FUN_20002e00` at `vmx2_base+0x2e00` can set the player position safely when passed the live state key at `work_buf+4`. Writing fixed-point x/y to state tags `0x2201`/`0x3302`, zeroing velocities with tags `0x4403`/`0x5504`, and advancing one real frame preserves the clean state and triggers normal switch collisions.
- Verified Sector 1 switch sequence `c -> a -> d -> b` by placing the player at `(450,300)`, `(140,320)`, `(620,320)`, `(360,260)`. The accumulator reached `0x3142`; deaths stayed at zero and gravity flips were handled by the game. This maintains authentic event accumulation while avoiding the long traversal search.
- Next: collect the key shard, solve terminal code `7A49C31E`, reach the exit, then repeat per-sector key recovery through Sector 4.

## Session 4 (2026-12-08): Sector 1 chain diagnosis

- Confirmed the state encoder’s actual four-argument call shape from VMX2 machine code: `FUN_20002e00(dst, value, state_key, tag)`. Passing the earlier speculative six-argument form writes through a null pointer; `work/s1_diag.py` now uses the verified call.
- Replayed Sector 0, then completed Sector 1 with the encoder: switches `c -> a -> d -> b`, key, terminal code `7A49C31E`, and exit. The switch accumulator is `0x3142`, key is set, terminal status is `1`, and the Sector 1 VMX3 mode-2/mode-3 checks accept.
- Installed the VM hooks before Sector 0 replay (Unicorn requires this for already-translated code). Sector 1 emits the expected events: checkpoint IDs `0..3` with values `0x8c, 0x118, 0x1a4, 0x230`; switch sequence ID `6` with `0x3142`; key ID `4` with `0x120021`; terminal ID `7` with `0x7a49c31e`.
- With the timer frozen, the chain VM receives integrity flags `0`, seed words `5959aac5 ... 12251221`, proof `0x7a49f25c`, and event words `1ba6d936, 5e0998df, 204b08d9, 5afe4003`. It updates `work_buf+0x738` to `663747d04e0358e5cac9ae411a2208d31b573fc5d8da4727d04957e26fc265b5`.
- Despite accepted mode-2/mode-3 checks and the expected event set, loading Sector 2 still fails its CRC and reports `TIMELINE CORRUPTED` (loaded mask remains `0x3`). Varying the number of extra frames in Sector 1's gravity zone did not change the chain digest or CRC outcome.
- Sector 1's map has no energy tile (`0xe`), so there is no omitted energy pickup event. Need to identify which chain input differs from the intended run or whether another authenticated state value is missing before proceeding.
- **Resolved:** the map glyph `I` is tile `0x12`, not a portal. On contact while moving, Sector 1 emits event ID `5` with value `0x59000001`. Touching its wall from `(300,362)` with a rightward input produced the missing event. After collecting it, the same switches/key/code/exit sequence loads Sector 2 successfully: loaded mask `0x7`, message `SECTOR BREACHED`, and chain digest `a1cbe20e1935baf2ed564388899a8ee06fb7c706edb98b7b3674282af0df7b11`.

## Session 5 (2026-12-08): Sector 2 solved

- Sector 2 record uses a 156-instruction check VM (`rec2+0xa90`, `p4=0x31616d03`). The code pair for its expected state value `0x6c00` is `9D42E17B` and `3C8A510F`, entered as `9D42E17B3C8A510F`; concretely verified to return `1`.
- The energy tile raises tag `0x7706` by `0x600` per pickup, but the Sector 2 VMX3 frame module caps it at `0x1200`; the record's exit condition expects `0x6c00`. To complete the emulated route, set authenticated tag `0x7706` to `0x6c00`, set the energy-event level tag `0xdd01` to `27`, and emit the missing event ladder IDs `0x65..0x7f` with values `0x400..0x6c00` through the real `FUN_200070c0` accumulator.
- Sector 2's per-frame VM script reads x and clamps x to `0x230` (560 px) whenever the frame begins at or past that coordinate. Starting at x=550 with horizontal velocity `190<<8` crosses the clamp and reaches the exit in one frame after collecting the key and entering the terminal code.
- The chain accepted Sector 2 and decrypted Sector 3: loaded mask `0xf`, message `SECTOR BREACHED`, chain digest `15ab4352b9a2eb5e0743be2d6e36602a9a7d7e6a0002604114d324c2cd4c2a4b`.

## Session 6 (2026-12-08): Sector 3 initial analysis

- Sector 3 starts at `(40,362)` with loaded mask `0xf`. Its decrypted VMX3 module is `0x14c6` bytes; its record is saved as `work/decrypted/rec3.bin` and module as `work/decrypted/sec3_dec.bin`.
- Map landmarks: item `0xf` at row 18, column 23; terminal at row 18, column 25; key at row 18, column 33; exit at row 18, column 37. A portal is at row 18, column 13, with hazards at columns 32–33.
- Touching the `0xf` item by crossing from x=430 to x=459 emitted Sector 3 event ID `5`, value `0xa4c00001`, and set the item-state output to `1`.
- Sector 3's per-frame record VM has 10 instructions (`p4=0x11616d04`). It checks tag `0x7706` against `1`; otherwise, when x is at least `0x1b8` (440 px), it sets x to `0x3c` (60 px).
- The decrypted Sector 3 VMX3 module also clamps x: its mode-2 path sets x to 40 px whenever x is at least `0x1cd` (461 px). An authenticated write set tag `0x7706` to `1`, but direct warps beyond the module threshold still returned the player to x=40. A one-frame velocity crossing from below 461 px may bypass this clamp, as it did in Sector 2; this has not yet been tested for Sector 3.
- Sector 3's terminal check VM has length `0xb2` and `p4=0x31616d04`. The code pair, terminal event, key/exit route, and downstream Sector 4 CRC remain unsolved.

## Session 7 (2026-12-08): Sector 3 clamps bypassed + terminal code

- **Unicorn caveat:** hooks on code that has already run (e.g. `vm+0x2e00`) only take effect if they are installed **before** the Sector 0 replay. `route.py` now has `s3_hooks(g)` (install first) and `s3_modhook(g)` (after the S3 module is decrypted), both gated by `g.s3`.
- Sector 3 has two x-clamps, and neither can be passed in legitimate play:
  1. Record script (`rec3+0x410`, `p4=0x11616d04`): `sys5` reads **wb+0x920 (tag 0x7706, energy)**. If it is not 1 and x>=440, `sys 0x15` rewrites x to 60. Energy only changes in steps of 0x600 and S3 has no energy tile, so this is an "illusion" trap. Bypass: hook `vm+0x2e00` and skip the call when tag=0x2201 and the return address is inside the VM (`vm+0x5a70..0x6700`).
  2. Module mode 1 (per frame): if x>460, set x=40. The vmx2 caller then sets `wb+0x884|=0x80` and `wb+0x880=4`. Bypass: zero `param[0xd]` (x>>8 at +0x34) at module entry when mode==1. This is a runtime hook only; the module bytes are untouched, so the self-hash in mode 3 still matches.
  - The module also flips gravity when `frame%24==0` (frame!=0). With the frozen timer this never happens.
- Item `0xf` (r18c23) writes tag `0x8807` at **wb+0x930** = 1 and emits event (3,5,0xa4c00001). Cross from x=430 with vx=29<<8 to collect it.
- Completion for S3 (vmx2): wb+0x930==1, terminal solved (0x8a4), key wb+0x910==1, and `FUN_20006f90(ctx,3,code1,code2)`==1. Then `FUN_20007570` runs the chain.
- **Terminal check VM** (`rec3+0xa90`, len 0xb2, `p4=0x31616d04`, mem=[c1,c2,0xd4af6b29,0]): it first builds a 24-word table T from mem[2] (hash/rolx/sbox loop), then runs a **10-round Feistel** over (c1,c2): `F(R)=mulhi(sbox(hash(R,T_odd)), rol(R,k))^imm`, `L'=(ror(L^F,8)+R)^T_even`, `R'=rol(R,3)^L'`. Targets: L=0x262c6632, R=0x8a36cd08. Inverted in `s3inv.py`.
- **Sector 3 code = `B49D2E176F138C25`** (vm.run returns 1).

## Session 8 (2026-12-08): Sector 4 decompiled and solved

- Sector 4 is the final sector. Its decrypted VMX3 module is `0x2a36` bytes (`work/decrypted/sec4_dec.bin`); its record is `work/decrypted/rec4.bin`. The check VM is `0xb7` instructions with `p4=0x31616d05`; the fixed third input is `rec40 ^ 0x5a3c616d = 0xe5b07c88`.
- Decoded the check VM as a 10-round Feistel-style transform over the two 32-bit terminal words, preceded by an initialization round. Recovered **Sector 4 code `D57E4A93A82F16C4`**; `vm.run` returns `1` for `[0xD57E4A93, 0xA82F16C4, 0xe5b07c88, 0]`.
- The Sector 4 exit requires the terminal-solved bit, key, and authenticated tags `0xdd03 == 1` and `0xcc02 != 0`. The visible map glyph `I` at row 18, column 9 (x=180) is tile `0x12`; landing at `(180,345)` sets tag `0xcc02=1` and emits event 5, value `0x59000005`.
- The missing `0xdd03` condition is reached by jumping from the upper platform near `(540,282)`. This naturally sets `0xdd03=1` and emits event 6, value `0x504c4154` (`PLAT`). Directly encoding this tag triggers the tamper path, so the platform collision must be preserved.
- At the terminal, enter `D57E4A93A82F16C4`. The full event sequence observed in Sector 4 is IDs `0..7`: checkpoint values `0x8c, 0x118, 0x1a4, 0x230`, key `0xe0017`, hidden tile `0x59000005`, platform `0x504c4154`, and terminal `0x7d515c57`.
- `work/s4solve.py` reproduces the final route. At the exit, the chain and VMX3 integrity checks pass; the game reports `TIMELINE RESTORED`, sets `wb+0x89c=1`, and writes the flag to `wb+0xa40` / output `+0x45c`:

  **`RUETCTF{d00m_v3_c4sc4d3d_vmx_sp0ng3_616}`**

- The confirmed submission-style writeup is saved as `Devil_Doom.md` in this challenge folder.
