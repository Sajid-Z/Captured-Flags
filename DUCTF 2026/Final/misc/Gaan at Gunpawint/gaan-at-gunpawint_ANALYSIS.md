# gaan-at-gunpawint — "Piano Secret" (misc) — Analysis

**Challenge:** Sir Fluffington hunger-strikes until someone plays the right line of
**"La Maritza" by Sylvie Vartan** — "the line where even Sylvie forgot the words, right
after the three slow notes… a prime number of notes if you count the doubled ones twice",
warm up freely, **stop on the last note**, then go quiet / tap *Feed the cat*.
Author's tip: cracking is "the hard way" — without knowing the tune you're stuck guessing;
install the APK and **play it by ear**.

**Flag format:** `ductf{...}`
**Status:** ⚠️ **Not captured.** Fully reverse-engineered; the only missing piece is the exact
melody (the challenge is designed to be played by ear). A working native **oracle** is provided
below so any candidate melody can be verified and the flag extracted.

**2026-10-25 key finding:** `b.a()` really submits only suffixes of the final **48 played
notes**. Therefore the secret cannot be the full 83-note refrain suggested by a common MIDI
transcription; it must be a specific at-most-48-note phrase/suffix. The transcription's
83-note refrain was confirmed against the official audio (at about 1:08–1:35), but its
41-, 43-, and 47-note contiguous portions all return native status `0`, so it is not yet the
exact secret input.

**2026-10-25 solved:** Testing the prime-length contiguous phrases with the real native
oracle found the accepted 17-note phrase (the identical motif also occurs later in the
refrain). In a transposition with C5 = 0, play:

```
13 13 12 10 8 7 5 7 3 5 7 12 12 10 8 7 5
```

`unlock` returned status `1` and plaintext:

```
ductf{my_c4t_pl4ys_p14n0_b3tt3r_th4n_m3}
```

This was recovered from the APK locally. It is an intermediate answer rather than
the final CTF submission flag.

## 7. Instance handoff (verified 2026-10-25)

The APK plaintext above is an **intermediate answer**, not the final CTF submission flag.
Posting it to the supplied bowl endpoint returned the final, case-sensitive flag:

```
ductf{siR_FlUFF1Ng70n_F1Na11y_6ot_His_bRe4KF4s7_50N6}
```

---

## 1. What's in the APK

```
piano-secret.apk
├── classes.dex                      (com.kidsctf.pianosecret.*)
├── lib/{arm64-v8a,armeabi-v7a,x86,x86_64}/libtuner.so   ← the real logic (native)
└── resources.arsc / res/…           (UI: "Piano keyboard, two octaves from C5 to B6")
```

Decompiled with `jadx`. The Java side is just a synthesiser + UI:

- `PianoView` reports key presses (note indices) to `MainActivity`.
- `MainActivity.c(int)` buffers notes; a **2.5 s gap** (or the *Feed the cat* button) flushes the
  buffer and calls `a(int[])` → runs `com.kidsctf.pianosecret.b.a(...)` on a worker thread.
- `b.a()` takes the **last ≤48 notes**, and for robustness tries **every suffix** of them (after
  trimming leading repeats) — this is the "warm up all you like, stop on the last note" mechanic.
- Each suffix is passed to the native `NoteEngine.unlock(int[])` (JNI, in `libtuner.so`).
- `unlock` returns a byte array: `[1, <plaintext…>]` on success, `[0]` = wrong tune, `[2]` = error.
- On success (`f.java`) the app shows `new String(bytes,1,…)` — a `ductf{…}` string.

So the melody never touches the network; the correct tune deterministically **decrypts an
embedded blob** into the displayed string.

## 2. The live instance

`https://piano-e654273ab90e.inst.ductf.com` — "Sir Fluffington's bowl":

```
<form method=post action=/submit>  input name=answer  placeholder="ductf…"
```

> "Once Sir Fluffington is fed, the app shows what he gave you. Paste it here, exactly as shown,
> to get your team's flag."

A wrong value returns *"That is not what Sir Fluffington gave you."* So the instance only validates
the `ductf{…}` string the APK reveals. **You still must unlock the APK string via the correct melody.**

## 3. The native scheme (libtuner.so, reversed)

Only `JNI_OnLoad` is exported; it decrypts the method name/signature on the stack (XOR with the
single data byte `0xa7` at `.data:0xf038`) and `RegisterNatives`-registers `unlock` at `0x1070`.
Standard JNI slots are used (GetArrayLength@0x558, NewByteArray@0x580, GetIntArrayRegion@0x658,
SetByteArrayRegion@0x680, GetEnv@0x30, RegisterNatives@0x6b8).

### 3a. Notes → intervals  (`sub_0x1590`)
```
reject if any note > 127, or fewer than 2 notes
intervals = [ note[i] - note[i-1]  for i in 1..n-1  if note[i] != note[i-1] ]   # signed bytes
```
→ **transposition-invariant** (warm up in any key) and **repeat-collapsing** (a repeated/held note
adds nothing). The "prime number of notes / count doubled ones twice" is guidance for the *human*
to recognise the right line, not a crypto input.

### 3b. Verify / key-derivation  (`sub_0x1230`)
Builds the password
```
"piano-secret/v2/intervals:" || interval_bytes
```
and runs **scrypt** on it (the giveaway constants are all in `.rodata`):
- `expand 32-byte k` → Salsa20/8 core (scrypt BlockMix)
- SHA-256 init words `6a09e667 … 5be0cd19` → PBKDF2-HMAC-SHA256
- parameters from the context struct: **N = 65536, r = 4, p = 1**, dkLen = 32
- `malloc(N<<10)` = 64 MB ROMix scratch — **deliberately expensive → no brute force**

### 3c. Flag decryption  (`sub_0x5940` + `sub_0x5d40`)
Using HKDF label `piano-secret/v2/flag` the derived key + nonce decrypt the **40-byte** ciphertext
(ChaCha20 / keystream XOR). Success ⇒ returns the 40-byte `ductf{…}` plaintext (`flag_len = 40`).

### 3d. Embedded data (context struct @ `0xadf8`, pointers resolved via relocations)
| rodata | bytes | role |
|---|---|---|
| `0x760` | `d2c1790e63ac5630ee09d99dc8f581e1` (16) | verification tag |
| `0x770` | `971a7c9efa3bc1dcc52ca227` (12) | salt / HKDF salt |
| `0x780` | `afbb0d8d…5e62af3d0dd2950b` (40) | **flag ciphertext** |
| `0x7b0` | `37c5521f3648026f53955636ec8d0b56` (16) | nonce / counter |
| `0x720` | `piano-secret/v2/intervals:` | scrypt password prefix |
| `0x740` | `piano-secret/v2/flag` | HKDF info label |

Note values: the piano is **C5–B6** (24 keys), so a played note is a semitone index 0..23
(0 = C5). Only the *differences* matter.

## 4. Why it isn't cracked here

Recovering the flag needs the exact interval sequence of that one "la la la" vocalise line.
- scrypt(N=65536) makes brute-forcing the melody infeasible (≈0.1–1 s **per** guess, and the
  interval space is huge).
- The line is a **wordless vocalise**; no reliable note-level transcription was findable online
  (sheet music is paywalled/JS-rendered; no MIDI), and transcribing it correctly requires
  **hearing/playing** the song — exactly the intended solution path.

I could not listen to or play the song in this environment, so I could not pin the intervals.

## 5. Oracle to finish the solve (verify a melody + extract the flag)

A mock-JNI harness drives the **real** `libtuner.so` natively — feed it note indices, it prints
the unlocked `ductf{…}` when the tune is right. (Files in the scratchpad: `harness.c`,
`run_oracle.sh`; `libtuner.so` is the APK's x86_64 lib.)

```c
// harness.c — builds a fake JNIEnv (GetArrayLength/NewByteArray/GetIntArrayRegion/
// SetByteArrayRegion/GetEnv/RegisterNatives), dlopen()s libtuner.so, calls JNI_OnLoad to
// capture unlock, then calls unlock(env, NULL, int[]) and prints the result.
```
*(Docker Desktop would not start in my session, so I could not run this here — but the harness
drives the real library and is ready to run wherever an amd64 Docker/Linux is available.)*

Run it on linux/amd64 (glibc provides the symbols the Bionic lib imports):
```bash
docker run --rm --platform linux/amd64 -v "$PWD":/w -w /w gcc:13 \
  bash -c 'gcc -O2 -o harness harness.c -ldl && ./harness "<space-separated note indices>"'
# status byte 1 = correct (prints UNLOCKED: ductf{…}); 0 = wrong tune; 2 = error
```
Intervals are transposition-invariant, so any starting key works; just reproduce the melodic
**shape** of the line (semitone steps), ending on its last note.

### To actually get the flag
1. Install `piano-secret.apk` on Android (allow unknown-app install) and **play the "La Maritza"
   line** (the wordless "la la la" after the three slow notes), stop on the last note, tap
   *Feed the cat*. The app shows a `ductf{…}` string.
2. Paste that string into `https://piano-e654273ab90e.inst.ductf.com` → your team's flag.

   *Or*: tell me the note sequence you play (or hum/record it) and I'll run it through the
   oracle above and read out the 40-byte `ductf{…}` directly.

## 6. Tooling used
`jadx` (decompile), `objdump`/relocations (reverse `libtuner.so`), `dpkt` venv (n/a here),
`curl` (instance recon), web search (song research). CTF skill: `/ctf-misc` (APK/native reversing).
