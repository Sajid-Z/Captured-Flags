===============================================================================
DUCTF 2026 - Gaan at Gunpawint Writeup
Category: Misc
Points: 500
Author: mithunvoe
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
Sir Fluffington only accepts a particular wordless line from Sylvie Vartan's
"La Maritza", played on the supplied Android piano application. The app displays
an intermediate `ductf{...}` value, which must be pasted into the supplied bowl
website to obtain the final flag.

FILES PROVIDED:
--------------
- misc_gaan-at-gunpawint.zip
  - piano-secret.apk
- https://piano-e654273ab90e.inst.ductf.com

SOLUTION:
---------

1. INSPECT THE APK

   The APK contains a simple two-octave piano UI and `libtuner.so`. Decompiling
   the Java code shows that a pause of 2.5 seconds, or the *Feed the cat* button,
   sends the played notes to `NoteEngine.unlock`.

   The Java wrapper keeps only suffixes of the final 48 notes. This matters: the
   full "la la" refrain is longer, so the accepted input must be one short
   melodic phrase rather than the whole refrain.

2. RECONSTRUCT THE CHECK

   `libtuner.so` removes adjacent duplicate notes and converts the remainder to
   signed semitone intervals. The check is therefore transposition-invariant.
   It derives a key with scrypt and decrypts its embedded response only when the
   interval sequence is exact.

   A public MIDI transcription of the song supplies the wordless refrain. Testing
   its prime-length contiguous phrases with a small JNI harness for the real
   native `unlock` function identifies this accepted 17-note motif (C5 = 0):

   ```text
   13 13 12 10 8 7 5 7 3 5 7 12 12 10 8 7 5
   ```

   The same motif occurs twice in the refrain. Adjacent doubled notes may be
   played normally because the native checker collapses them.

3. UNLOCK THE APK AND COMPLETE THE HANDOFF

   Playing that motif in the app and tapping *Feed the cat* returns this
   intermediate value:

   ```text
   ductf{my_c4t_pl4ys_p14n0_b3tt3r_th4n_m3}
   ```

   It is not the final event flag. Submitting it exactly to the supplied bowl
   website returns the final, case-sensitive flag below.

TOOLS USED:
-----------
- `jadx` and `readelf`/`objdump` for APK and native-library inspection
- A local JNI harness for `libtuner.so`
- Python for MIDI parsing and candidate generation
- `curl` for the final bowl handoff

FLAG:
-----
ductf{siR_FlUFF1Ng70n_F1Na11y_6ot_His_bRe4KF4s7_50N6}
