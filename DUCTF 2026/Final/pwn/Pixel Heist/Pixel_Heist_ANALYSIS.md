# Pixel Heist analysis

## Recon

- Upload service uses `/login` followed by authenticated multipart `POST /upload`.
- Native conversion helper is `lib/libheif2jpeg.so`; the bundled build uses libheif v1.23.1.
- `heif2jpeg_convert` calls `fopen("/usr/lib/flag.txt")`, reads the flag into a stack buffer, and fills 160 or 161 4096-byte heap allocations with repeated flag contents before decoding.
- Conversion returns only a JPEG. The upload route maps worker errors/crashes to `500 {"error":"conversion failed"}`.
- A normal sample (`examples/example.heic`) uploads successfully.

## Vulnerability hypothesis

In libheif v1.23.1, `ImageItem_iden::check_decoded_image_size()` accepts the referenced decoded geometry without checking it against the declared `ispe`. A primary `iden` item can therefore report a 4096x4096 size while its referenced coded monochrome image is only 16x16. The helper trusts the reported dimensions while iterating the decoder's raw Y plane, reading well beyond its 16x16 allocation into neighboring heap memory. Its JPEG conversion exposes those bytes.

The duplicate-alpha/`auxl` advisory PoC was also tested, but the service returned conversion errors for that payload. The working leak uses the `iden` size mismatch directly; the earlier overlay hypothesis is not needed.

## Current artifacts / tests

- `work/gen_poc.py`: upstream crafted nested `iden`/`auxl` example for the related duplicate-alpha write overflow. It parses, but the remote service returns conversion failure.
- `work/gen_leak.py`: initial 4-item `iovl` / undersized-alpha attempt. It parses as 64x64 RGB with alpha on the child, but remote conversion currently fails.
- `work/libheif`: v1.23.1 source checkout used to inspect decode and overlay paths.
- `work/gen_iden_mono.py` creates the working 16x16 monochrome stream with a declared 4096x4096 primary `iden`; two independent uploads returned 4096x4096 JPEGs.
- The JPEG pixels were grouped by the source Y-plane address (`row * 64 + column`). Each of two outputs produced over 2,700 `DUCTF` occurrences, spaced in the expected repeated spray region. Their 64-byte modal readouts match exactly: `DUCTFzQhX3l_Hfh57_7h3_Pic8tSe_fiNb01Y_70le_on_th3^ITN6ry_worker}`. This is noisy because the helper converts and perturbs pixel channels; it is not a literal raw-byte dump.
- The earlier readable normalization (`P1X3l_He157_...`) was wrong; it overfit the theme. To calibrate the JPEG effects, a known 64-byte flag was sprayed and converted through the same helper with the same 64x64 monochrome HEVC geometry. Re-running the supplied candidate through that calibration path matches the remote per-position pixel means across all four allocator phases with mean squared residual `0.00017`, confirming the exact bytes far more closely than the earlier candidates.
- Confirmed flag: `DUCTF{PiX3l_Hei57_7h3_Pic7uRe_fiNa11Y_70ld_on_th3_HUN6ry_worker}` (64 bytes). The exact capitalization and substitutions matter; do not normalize it into the more readable phrase.

## Next

The 16x16 and 64x64 coded-plane variants both produced 4096x4096 JPEG leaks. A submission-style writeup was saved as `Pixel_Heist.md`. Do not submit the flag through stored credentials.
