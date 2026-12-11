===============================================================================
DUCTF 2026 - Random Bullshit 2 Writeup
Category: Artificial Intelligence
Points: 500
Author: redrum
===============================================================================

CHALLENGE DESCRIPTION:
----------------------
The challenge supplied a Google Drive archive. Its `README.md` names the task
"Smashed Flags": recover an exact `DUCTF{...}` string from the output of the
first four layers of a Qwen3-4B model.

FILES PROVIDED:
--------------
- `files/random_bullshit_2_download` (ZIP archive)
  - `smashed_flags/challenge.pt`
  - `smashed_flags/pairs/train_0000.pt` through `train_0015.pt`
  - `smashed_flags/pairs/validation_0000.pt` and `validation_0001.pt`
  - `smashed_flags/tokenizer/ascii_char_tokenizer.json`

SOLUTION:
---------

1. INSPECT THE ACTIVATION DUMP

   `metadata.json` reveals that `challenge.pt` contains the raw output after
   Qwen block 3, with no clipping or noise. The target activation tensor has
   shape `(1, 23, 2560)`. Every printable ASCII character is tokenized as one
   token, so recovering each activation's token ID recovers the flag directly.

2. LEARN A TOKEN DECODER FROM THE CALIBRATION PAIRS

   Each training pair contains the original `input_ids` and the matching
   post-block-3 activations. For each token ID, average all activation vectors
   labelled with that ID. Normalize the resulting class centroids and the
   target activations, then choose the highest cosine-similarity centroid at
   every target position.

   The following complete solver reads the archive and prints the recovered
   flag. It uses all 16 training shards; on the two held-out validation shards,
   this classifier achieved 9,900 / 10,736 (92.21%) correct character tokens.

   ```python
   from pathlib import Path
   import io
   import json
   import zipfile

   import torch


   archive = Path("files/random_bullshit_2_download")

   with zipfile.ZipFile(archive) as z:
       char_to_id = json.loads(
           z.read("smashed_flags/tokenizer/ascii_char_tokenizer.json")
       )["char_to_id"]
       id_to_char = {token_id: char for char, token_id in char_to_id.items()}

       target = torch.load(
           io.BytesIO(z.read("smashed_flags/challenge.pt")),
           map_location="cpu",
           weights_only=False,
       )["activations"][0].float()

       sums, counts = {}, {}
       for shard in range(16):
           pairs = torch.load(
               io.BytesIO(z.read(f"smashed_flags/pairs/train_{shard:04d}.pt")),
               map_location="cpu",
               weights_only=False,
           )
           for pair in pairs:
               ids = pair["input_ids"].long()
               activations = pair["activations"].float()
               for token_id in ids.unique().tolist():
                   total = activations[ids == token_id].sum(dim=0)
                   sums[token_id] = sums.get(token_id, 0) + total
                   counts[token_id] = counts.get(token_id, 0) + int(
                       (ids == token_id).sum()
                   )

   token_ids = sorted(sums)
   centroids = torch.stack([sums[token_id] / counts[token_id]
                            for token_id in token_ids])
   centroids = torch.nn.functional.normalize(centroids, dim=1)
   target = torch.nn.functional.normalize(target, dim=1)

   scores = target @ centroids.T
   decoded_ids = torch.tensor(token_ids)[scores.argmax(dim=1)].tolist()
   print("".join(id_to_char[token_id] for token_id in decoded_ids))
   ```

3. VERIFY

   The solver returns the 23 token IDs:

   ```
   [35, 52, 34, 51, 37, 90, 18, 16, 22, 19, 62, 19,
    76, 19, 81, 62, 22, 71, 18, 20, 16, 20, 92]
   ```

   The supplied tokenizer maps those IDs to the exact accepted flag below.
   The archive passed `unzip -t`, and the SHA-256 of its `challenge.pt` matches
   the value in `manifest.json`.

TOOLS USED:
-----------
- Python 3.13
- PyTorch 2.13.0
- `zipfile` and `json` from the Python standard library
- Cosine-similarity nearest-centroid classification

FLAG: DUCTF{3174_4m4r_7h3515}
