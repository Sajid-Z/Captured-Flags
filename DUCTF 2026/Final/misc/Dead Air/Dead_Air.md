===============================================================================
DUCTF 2026 - Dead Air Writeup
Category: Misc
Points: 500
Author: Tauseef
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
An old receiver still catches something between the stations. Some
transmissions leave more behind than static.

Flag format: DUCTF{...}

FILES PROVIDED:
---------------
- dead-air.zip (containing dead-air.apk)

SOLUTION:
---------

1. INSPECT THE APK

   Unzip the archive and APK:

   ```sh
   unzip dead-air.zip
   unzip dead-air.apk -d extracted
   file extracted/assets/reels/*.dat
   ```

   The three files under
   assets/reels/ have .dat extensions, but `file` identifies each as a
   stereo, 16-bit PCM WAV at 22050 Hz. The app's MainActivity labels them
   Station ident, Maintenance log, and Weather at the boundary. Its
   engineer's note says: "Two witnesses. The same storm. Their disagreement
   is what matters."

2. COMPARE THE TWO CHANNELS

   The left and right channels of the first two reels match exactly. The
   third reel, b019.dat, has a nonzero difference. Extract that difference
   to reveal audio hidden by the ordinary weather broadcast:

   ```python
   import wave
   import numpy as np

   with wave.open("extracted/assets/reels/b019.dat", "rb") as src:
       rate = src.getframerate()
       stereo = np.frombuffer(src.readframes(src.getnframes()), dtype="<i2")
       stereo = stereo.reshape(-1, 2).astype(np.int32)

   difference = stereo[:, 0] - stereo[:, 1]
   audio = np.int16(difference * (30000 / max(abs(difference))))
   with wave.open("difference.wav", "wb") as dst:
       dst.setnchannels(1)
       dst.setsampwidth(2)
       dst.setframerate(rate)
       dst.writeframes(audio.tobytes())
   ```

3. DECODE THE SPOKEN INSTRUCTIONS

   Listening to the amplified difference reveals a missing transmission.
   It instructs us to write, in lowercase, the words "two", "ears", "one",
   and "secret", separated by underscores. It then says to finish with
   eight characters drawn above the hiss and wrap the result in the usual
   competition flag format. This gives the beginning:

   `two_ears_one_secret_`

4. READ THE SPECTROGRAM

   Plot the difference channel between about 7 and 10 kHz:

   ```python
   from scipy.signal import spectrogram
   import matplotlib.pyplot as plt

   freq, time, power = spectrogram(audio, fs=rate, nperseg=2048,
                                   noverlap=1920)
   plt.pcolormesh(time, freq, 10 * np.log10(power + 1e-12),
                  shading="auto", cmap="inferno")
   plt.xlim(2, 11)
   plt.ylim(7000, 9800)
   plt.savefig("difference_spectrogram.png", dpi=200)
   ```

   Seven rows of
   tones, spaced roughly 360 Hz apart, draw eight characters during the
   first 11 seconds. They read `FD034D77`. The sixth character is `D`,
   rather than `0`. Apply the spoken lowercase instruction to obtain
   `fd034d77`.

5. ASSEMBLE AND VERIFY

   Combining the spoken words and spectrogram text gives the confirmed
   flag. The words "two" and "one" must remain spelled out; replacing
   them with digits produces an incorrect flag.

TOOLS USED:
-----------
- unzip / file / jadx
- Python with NumPy and the standard wave module
- Spectrogram visualization
- Whisper speech transcription (cross-check)

FLAG: DUCTF{two_ears_one_secret_fd034d77}
