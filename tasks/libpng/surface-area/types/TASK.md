# Document libpng's public types and macros

Part of the inventory of libpng's external surface, the starting point for specifying and
verifying it. Five tasks write it, one file each, under `projects/libpng/docs/surface-area/`.

- **Source:** `projects/libpng/upstream/`: libpng v1.6.59 (commit `cd952f4`), unmodified. Do not
  edit it. The inventory of names is `projects/libpng/docs/surface-area.json` (generated from the
  default CMake build: `projects/libpng/docs/README.md`); the PNG standard is
  `projects/libpng/standard/png-3.md`.
- **Write:** `projects/libpng/docs/surface-area/types.md`. Change nothing else.
- **Check:** `python3 projects/libpng/tools/check_surface_doc.py types --only-docs` must pass. It
  checks that every name of this part appears in backticks, nothing more; review checks
  correctness.
  `tools/check_citations.py` (run from `projects/libpng`) must pass too: it checks every
  `file.c:LINE` and `png-3.md §N` in `docs/`, and every later task runs it.

## What this part covers

Every public type and macro: `png.h`, `pngconf.h` and `pnglibconf.h`.

1. **Types:** `png_struct` and `png_info` as the API sees them (opaque; what each `png_get_*` /
   `png_set_*` pair exposes), `png_image` and `png_control` (every field: who sets it, who reads
   it, what it means), `png_color`, `png_color_16`, `png_color_8`, `png_sPLT_*`, `png_text`,
   `png_time`, `png_unknown_chunk`, `png_row_info`, every callback typedef (`png_rw_ptr`,
   `png_error_ptr`, `png_progressive_*_ptr`, `png_user_transform_ptr`, `png_malloc_ptr` ...) and
   the scalar typedefs (`png_uint_32`, `png_fixed_point`, `png_byte` ...).
2. **Macros**, in families: colour types (`PNG_COLOR_TYPE_*`, `PNG_COLOR_MASK_*`), interlace,
   filter and compression codes, the `PNG_INFO_*` valid bits, the transform flags
   (`PNG_TRANSFORM_*`), the simplified API's formats (`PNG_FORMAT_*`, `PNG_IMAGE_*`), the error
   actions (`PNG_CRC_*`), gamma and colour-space constants, the `PNG_*_SUPPORTED` configuration
   macros of `pnglibconf.h` (what each one removes; which the default build sets), the
   `PNG_LIBPNG_VER*` version macros, and the function-like macros (`PNG_ROWBYTES`,
   `png_jmpbuf`, `PNG_IMAGE_SIZE` ...) with their exact expansion and where it can overflow.

A family may be documented together under a backticked prefix (`PNG_COLOR_TYPE_*`), as long as
every member's value and meaning appear (a table is fine).

Also: `pngpriv.h`'s private `png_struct` and `png_info` field by field, as far as the reader uses
them (`mode`, `flags`, `transformations`, the row and zlib state): the Lean mirror of the reader
reproduces that state, so name each field, its type, and which functions set and read it.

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

- `docs/surface-area/types.md` covers everything listed above, and the check passes.

## Files

This task may add and change only:

- `projects/libpng/docs/surface-area/types.md`
