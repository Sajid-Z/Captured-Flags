===============================================================================
RUET CTF 2026 Preliminary - Model Vault Writeup
Category: Web
Points: 406
Author: DOCTOR_STRANGE
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
MODELVAULT claims to scan uploaded model checkpoints and load them through a
hardened allowlisted loader. The challenge asks us to retrieve the flag through
the upload and inference workflow.

FILES PROVIDED:
--------------
- `desc.txt`
- `files/public.zip` (contains the Flask application, loader, template, and a
  sample PyTorch checkpoint)

SOLUTION:
---------

1. MAP THE APPLICATION

   The main endpoints are `/upload` and `/infer`. An uploaded checkpoint gets
   an ID, and `/infer` loads the saved bytes and returns the result. The
   supplied `loader.py` uses Python's restricted pickle unpickler.

2. FIND THE UNSAFE ALLOWLIST

   `RestrictedUnpickler.find_class()` only checks whether the requested module
   is in `ALLOWED_MODULES`. The allowlist includes the broad `os` module, so
   any global under `os` can be resolved by the unpickler. That includes
   `os.open` and `os.read`.

   The inference handler makes the result observable: byte results are decoded
   and included in the JSON response. Therefore, reading the flag file during
   unpickling returns its contents through `/infer`.

3. BYPASS THE UPLOAD SCANNER

   Raw pickle streams are rejected, and the scanner rejects direct pickle
   globals for `os` as well as `STACK_GLOBAL`. A benign checkpoint in the
   supplied sample uses a ZIP container with `archive/data.pkl`; using that
   same container layout passes the format check.

   The scanner accepts `GLOBAL copyreg.add_extension`. During unpickling, call
   it with `('os', 'open', 13371340)` and `('os', 'read', 13371341)`. This
   registers extension codes for those OS functions without placing an `os`
   global opcode in the pickle. The codes must be unused in the worker's
   process because the extension registry persists between inference requests.

4. READ THE FLAG

   Use `EXT4` with code `13371340` to resolve `os.open`, then call it with
   `('/flag.txt', 0)` and memoize the returned file descriptor. Use `EXT4`
   with code `13371341` to resolve `os.read`, then call it with the memoized
   descriptor and length `4096`.

   Upload this pickle as `archive/data.pkl` in a ZIP checkpoint, then submit
   the returned model ID to `/infer`. The response contains the bytes read
   from `/flag.txt` as text.

5. VERIFY

   The live inference endpoint returned the flag directly. No challenge
   credentials were used and the flag was not submitted to the scoreboard.

TOOLS USED:
-----------
- Python (`zipfile`, `struct`, `requests`)
- `curl` for initial endpoint reconnaissance

FLAG: RUETCTF{Scanned_aNd_s4FE_uNtlI_3X7_OPC0deS_chAlN_AL1Owed_gad93ts}
