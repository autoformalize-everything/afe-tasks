# Document libpng's writing API

Part of the inventory of libpng's external surface, the starting point for specifying and
verifying it. Five tasks write it, one file each, under `projects/libpng/docs/surface-area/`.

- **Source:** `projects/libpng/upstream/`: libpng v1.6.59 (commit `cd952f4`), unmodified. Do not
  edit it. The inventory of names is `projects/libpng/docs/surface-area.json` (generated from the
  default CMake build: `projects/libpng/docs/README.md`); the PNG standard is
  `projects/libpng/standard/png-3.md`.
- **Write:** `projects/libpng/docs/surface-area/write.md`. Change nothing else.
- **Check:** `python3 projects/libpng/tools/check_surface_doc.py write --only-docs` must pass. It
  checks that every name of this part appears in backticks, nothing more; review checks
  correctness.
  `tools/check_citations.py` (run from `projects/libpng`) must pass too: it checks every
  `file.c:LINE` and `png-3.md §N` in `docs/`, and every later task runs it.

## What this part covers

Everything defined in the writer: `pngwrite.c`, `pngwtran.c`, `pngwutil.c` and `pngwio.c`:
every public function and every exported internal those files define.

Also, in prose, with citations:

1. The writing sequence (`png_write_info`, `png_write_row`/`png_write_image`, `png_write_end`)
   and the simplified API's write side (`png_image_write_to_*`); the `mode` bits and which call
   is legal when.
2. One section per chunk libpng writes (`png_write_*` in `pngwutil.c`): what it checks before
   writing, and how its bytes are laid out (cite `png-3.md §N`).
3. Filter selection (`png_write_find_filter`, the heuristics, `png_set_filter`), compression
   (`png_set_compression_*`), and the write transforms in the order they are applied.

The writer is not in the formalization's first scope (decoding is), so this part may be less
detailed than `read.md`, but it must still name everything and be correct.

## For every function

- the exact signature, as in `png.h` (or `pngpriv.h` for an exported internal)
- what it does, and for an exported internal that it is not part of the public API
- each parameter: meaning, valid values, ownership and lifetime of pointers
- what it returns, every error it can raise (`png_error`, `png_chunk_error`, `png_benign_error`:
  the message, and whether the default build makes a benign error a warning or an error), and
  exactly when; whether it returns after an error or longjmps
- preconditions (the read or write state `png_ptr` must be in, which `png_set_*` must come
  before), postconditions, and the fields of `png_struct` / `png_info` it reads and writes
- side effects: allocation through the user's `malloc_fn`/`free_fn`, I/O through the read/write
  callbacks, warnings, `PNG_FLAG_*` / `mode` bits it sets
- which `PNG_*_SUPPORTED` macro removes it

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

- `docs/surface-area/write.md` covers everything listed above, and the check passes.

## Files

This task may add and change only:

- `projects/libpng/docs/surface-area/write.md`
