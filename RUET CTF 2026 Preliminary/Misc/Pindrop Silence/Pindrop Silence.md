===============================================================================
RUET CTF 2026 Preliminary - Pindrop Silence Writeup
Category: Misc
Points: 300
Author: THOR
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
Silence can speak when the Secret is Default.

Also, somewhere else to a Dead End another Key is lost.

If you fall for the current trap, then you are done for.

Flag Format: RUETCTF{final_ans}

FILES PROVIDED:
--------------
- challenge.jpg (1254 x 1254 JPEG, close-up of an eye)

SOLUTION:
---------

1. INITIAL RECONNAISSANCE

   exiftool shows a JPEG comment with a GitHub link:
   https://github.com/InferiorAK/UlVFVENURntZb3VfcmVhbGx5X3RoaW5rX3lvdV9oYXZlX2ZvdW5kX2l0P30
   The repo name is Base64 for "RUETCTF{You_really_think_you_have_found_it?}".
   binwalk finds nothing appended, and steghide/stegseek find nothing either.

2. AVOID THE TRAP ("If you fall for the current trap...")

   The linked repo is full of fake flags: flag.txt, a CI flag checker, a
   deleted flag in the old "legacy" branch, a XOR puzzle, a ROT13 note, a
   force-pushed initial commit, and text aimed at AI solvers. Every flag in
   it is wrong. The repo is the "current trap" and holds nothing useful.

3. IDENTIFY THE STEGO TOOL ("Silence ... Secret is Default")

   "Silence" + "Eye" image => SilentEye. Its JPEG module hides bits in the
   mean luminance of 8x8 pixel groups, using lookup tables built from the
   MD5 of a passphrase. The default passphrase is "SilentEye".

4. PORT THE SILENTEYE JPEG DECODER (Python)

   Reimplemented SilentEye 0.4.3 from source (imagejpeg.cpp,
   groupedimage.cpp, stegotable.cpp, encodeddata.cpp):
   - Y = 0.299R + 0.587G + 0.114B, mean of each 8x8 group
   - Stego tables / index table from md5("SilentEye")
     (gotcha: the first MD5 char goes through Qt digitValue(), so a hex
     letter becomes -1 - 48. An earlier port got this wrong.)
   - 32-bit little-endian size header, then bits spaced by the
     distribution step, skipping the header area
   Trying k = 2..40 and header positions TOP/BOTTOM/SIGNATURE gives one
   valid hit: k = 5, header BOTTOM, size 64 bytes. The payload is
   qCompress data (4-byte length + zlib). It unpacks to Data format '0'
   (BYTES) plus 48 bytes of ciphertext.

5. DECRYPT WITHOUT THE LOST KEY ("another Key is lost")

   SilentEye's AES256 module uses a FIXED key built into the program:
       key = ("Silent Eye Encryption AES256" + "%/.?!:;]{[}&")[:32]
   The user's "encryption key" only sets the CBC IV:
       IV  = md5hex(user_key)[:16]
   With CBC, a wrong IV only damages the first 16-byte block. Decrypting
   with any IV gives:
       ????????????????3y35_4r3_r34lly_f45c1n471ng  (+ PKCS7 padding)

6. RECOVER BLOCK 1 FROM KNOWN STRUCTURE

   Plaintext block 1 = AES_dec(C1) XOR IV, and the IV can only contain
   lowercase hex characters, so each position allows just 16 values.
   SilentEye stores a hidden FILE as:
       '5' (Data::FILE) + filename + '<' + file contents
   The text "5flag.txt<Hum4n_" fits all 16 positions. It implies
   IV = "0aa5cdfe3f915a93", a valid MD5-hex prefix. The full message is
   therefore a file named flag.txt containing:
       Hum4n_3y35_4r3_r34lly_f45c1n471ng
   ("Human eyes are really fascinating")

7. VERIFY

   The filename, separator and readable leet phrase all fit SilentEye's
   file format exactly. The flag was confirmed correct on submission.

TOOLS USED:
-----------
- exiftool / binwalk / steghide / stegseek (recon, ruled out)
- git (repo mirror; confirmed the repo was only a decoy)
- SilentEye 0.4.3 source code (reference)
- Python: numpy, Pillow, zlib, pycryptodome (decoder + AES)

FLAG: RUETCTF{Hum4n_3y35_4r3_r34lly_f45c1n471ng}
