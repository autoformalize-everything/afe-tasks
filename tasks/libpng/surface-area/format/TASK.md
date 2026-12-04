# Document the PNG datastream as libpng reads it

Part of the inventory of libpng's external surface, the starting point for specifying and
verifying it. Five tasks write it, one file each, under `projects/libpng/docs/surface-area/`.

- **Source:** `projects/libpng/upstream/`: libpng v1.6.59 (commit `cd952f4`), unmodified. Do not
  edit it. The inventory of names is `projects/libpng/docs/surface-area.json` (generated from the
  default CMake build: `projects/libpng/docs/README.md`); the PNG standard is
  `projects/libpng/standard/png-3.md`.
- **Write:** `projects/libpng/docs/surface-area/format.md`. Change nothing else.
- **Check:** `python3 projects/libpng/tools/check_surface_doc.py format --only-docs` must pass. It
  only checks the file exists and nothing else changed; review checks correctness.
  `tools/check_citations.py` (run from `projects/libpng`) must pass too: it checks every
  `file.c:LINE` and `png-3.md §N` in `docs/`, and every later task runs it.

## What this part covers

The PNG format as libpng's reader implements it, set against the standard. This part names no
API; it is the bridge from `standard/png-3.md` to the C code, for the tasks that write the spec,
the decoder and the quirks.

1. The signature, chunk layout (length, type, data, CRC) and chunk naming rules
   (`png-3.md §5`): what the standard requires, and exactly what libpng checks and when
   (`png_read_sig`, `png_read_chunk_header`, `png_check_chunk_name`, `png_check_chunk_length`).
2. Chunk ordering (`png-3.md §5.6`): for each chunk type, the standard's rule and libpng's check,
   in a table; mark every place they differ.
3. `IHDR`, `PLTE`, `IDAT`, `IEND`, `tRNS`: every field, its allowed values by the standard
   (§11.2), the combinations of colour type and bit depth, and what libpng accepts.
4. The image data: zlib stream across `IDAT`s, scanline layout, the filter types (`png-3.md §7.3`,
   §9) and Adam7 (§8), as libpng decodes them; what libpng does with too little or too much image
   data, with trailing zlib data and with a zlib stream that ends early.
5. Ancillary chunks: one paragraph each for those libpng reads (including `cICP`, `cLLI`,
   `mDCV`), with libpng's checks; APNG's `acTL`/`fcTL`/`fdAT`, which libpng 1.6.59 leaves to
   unknown-chunk handling (`pngrutil.c:2971-2982`).
6. **Departures:** every place where libpng accepts what the standard forbids, rejects what it
   allows, or decodes differently, as a numbered list with both citations (`png-3.md §N` and
   `file.c:LINE`) and the reader(s) it applies to. This list seeds the spec's `Quirks`; be
   exhaustive here, and mark the uncertain ones.

## How to write it

Ground every non-obvious claim in the source with a citation, `pngrutil.c:908` or
`pngrutil.c:906-980`, after reading those lines. Where `upstream/libpng-manual.txt` or `png.h`'s
comments disagree with the code, the code wins: note the discrepancy. Say which build
configuration a behaviour depends on (the `PNG_*_SUPPORTED` macros of `pnglibconf.h`; the
default build is the one to describe, but say what turns a function off). Mark anything you are
unsure of as uncertain rather than guessing.

This document is what the later tasks (the spec, the decoder, libpng's Lean mirror and the
fuzzers) read instead of the C code, so precision matters more than prose: exact types, exact
limits, exact error strings, and the state each call requires and leaves.

## Done when

- `docs/surface-area/format.md` covers everything listed above, and the check passes.

## Files

This task may add and change only:

- `projects/libpng/docs/surface-area/format.md`
