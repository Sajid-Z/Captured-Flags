# Random Bullshit 2 — analysis notes

## Scope

- Category: artificial intelligence
- Author: redrum
- The challenge description supplies a Google Drive artifact rather than a
  local attachment.
- Do not submit a flag using the credentials file; validate any recovered flag
  locally and report it for user confirmation.

## 2026-10-26 — initial triage

- `solve.md` requires reading `desc.txt` first and keeping this analysis file
  current after key findings.
- This is distinct from the already solved `misc/Random Bullshit` challenge.
  That challenge reconstructs a bitmap from a 3-D CSV point cloud and its flag
  must not be assumed to apply to the sequel.
- The 448 MB Google Drive artifact (`1NdKbPCrT7PsY65zuP6p0fUUJPUrYS97I`) is
  being downloaded into `files/random_bullshit_2_download` for format triage.

## 2026-10-26 — artifact and inversion

- The archive root is `smashed_flags/`. Its README specifies that the task is
  to recover an exact `DUCTF{...}` string from an activation dump produced by
  four Qwen3-4B layers.
- `challenge.pt` holds `activations` of shape `(1, 23, 2560)` and an all-valid
  attention mask. Metadata confirms the boundary is the raw output of block 3,
  no noise or clipping, and that each printable ASCII character is a single
  tokenizer token.
- Each calibration example supplies both `input_ids` and its same-boundary
  activations. Fifteen completed training shards (1,920 examples) let us form
  a class centroid for each of the 95 printable-ASCII token IDs and compare
  each target vector by cosine similarity.
- The first six target IDs decode unambiguously as `DUCTF{`. This establishes
  the local character map as `chr(token_id + 33)` for IDs 0--93 (with token
  220 used for space). The best centroid token at every remaining target
  position forms a coherent leetspeak phrase, including the closing `}`.
- Candidate recovered from the target token stream:
  `DUCTF{3174_4m4r_7h3515}`

## 2026-10-26 — outcome

- The user confirmed that `DUCTF{3174_4m4r_7h3515}` was accepted.
- The submission-style write-up is stored as `Random Bullshit 2.md` in this
  challenge root, as required by `solve.md`.
