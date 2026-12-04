# Document libpng's reading API

Part of the inventory of libpng's external surface, the starting point for specifying and
verifying it. Five tasks write it, one file each, under `projects/libpng/docs/surface-area/`.

- **Source:** `projects/libpng/upstream/`: libpng v1.6.59 (commit `cd952f4`), unmodified. Do not
  edit it. The inventory of names is `projects/libpng/docs/surface-area.json` (generated from the
  default CMake build: `projects/libpng/docs/README.md`); the PNG standard is
  `projects/libpng/standard/png-3.md`.
- **Write:** `projects/libpng/docs/surface-area/read.md`. Change nothing else.
- **Check:** `python3 projects/libpng/tools/check_surface_doc.py read --only-docs` must pass. It
  checks that every name of this part appears in backticks, nothing more; review checks
  correctness.
  `tools/check_citations.py` (run from `projects/libpng`) must pass too: it checks every
  `file.c:LINE` and `png-3.md §N` in `docs/`, and every later task runs it.

## What this part covers

Everything defined in the reader: `pngread.c` (the sequential reader and the simplified API's
read side), `pngpread.c` (the progressive reader, `png_process_data`), `pngrtran.c` (the read
transforms), `pngrutil.c` (chunk handlers, filters, interlacing) and `pngrio.c` (the read
callbacks): every public function and every exported internal those files define.

Also, in prose, with citations:

1. The three ways to read and how they differ: the sequential reader (`png_read_info`,
   `png_read_row`, `png_read_image`, `png_read_end`), the progressive reader
   (`png_process_data` and its callbacks) and the simplified API (`png_image_begin_read_*`,
   `png_image_finish_read`). On which inputs they behave differently (input that ends early,
   chunks after `IDAT`, a bad CRC), and why.
2. The reader as a state machine: the `mode` bits (`PNG_HAVE_IHDR`, `PNG_HAVE_PLTE`,
   `PNG_HAVE_IDAT`, `PNG_AFTER_IDAT`, `PNG_HAVE_IEND` ...), which call or chunk is legal in which
   state, and what happens to one that is not.
3. One section per chunk libpng handles (`png_handle_*`): what it checks, against which rule of
   the standard (cite `png-3.md §N`), what it stores where, and what it does with a chunk that
   fails a check (error, benign error, ignore). Unknown chunks: `png_handle_unknown`, the keep
   settings, and what "critical" means for them.
4. Row decoding: how `IDAT` reaches zlib, the row buffer, `png_read_filter_row` and the five
   filters, Adam7 (`png_combine_row`, `png_do_read_interlace`), and the transforms in the order
   `png_do_read_transformations` applies them.
5. Limits: `user_width_max`, `user_height_max`, `user_chunk_cache_max`,
   `user_chunk_malloc_max`, `PNG_UINT_31_MAX`, and every other bound the reader enforces.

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

- `docs/surface-area/read.md` covers everything listed above, and the check passes.

## Files

This task may add and change only:

- `projects/libpng/docs/surface-area/read.md`
