# Document libpng's shared core

Part of the inventory of libpng's external surface, the starting point for specifying and
verifying it. Five tasks write it, one file each, under `projects/libpng/docs/surface-area/`.

- **Source:** `projects/libpng/upstream/`: libpng v1.6.59 (commit `cd952f4`), unmodified. Do not
  edit it. The inventory of names is `projects/libpng/docs/surface-area.json` (generated from the
  default CMake build: `projects/libpng/docs/README.md`); the PNG standard is
  `projects/libpng/standard/png-3.md`.
- **Write:** `projects/libpng/docs/surface-area/core.md`. Change nothing else.
- **Check:** `python3 projects/libpng/tools/check_surface_doc.py core --only-docs` must pass. It
  checks that every name of this part appears in backticks, nothing more; review checks
  correctness.
  `tools/check_citations.py` (run from `projects/libpng`) must pass too: it checks every
  `file.c:LINE` and `png-3.md §N` in `docs/`, and every later task runs it.

## What this part covers

Everything defined outside the reader and the writer: `png.c` (version checks, CRC, colour
space and gamma helpers, `png_info` lifetime), `pngget.c` (the `png_get_*` accessors),
`pngset.c` (the `png_set_*` setters), `pngmem.c` (allocation), `pngerror.c` (errors, warnings,
`setjmp`/`longjmp`) and `pngtrans.c` (the transforms shared by both directions): every public
function and every exported internal those files define.

Also, in prose, with citations:

1. Lifetimes: `png_create_read_struct(_2)`, `png_create_info_struct`, `png_destroy_*`; what
   `png_struct` and `png_info` own, and who frees what (`png_free_data`, `PNG_FREE_*`,
   `png_data_freer`).
2. Errors: `png_error` and friends, the jmp_buf (`png_set_longjmp_fn`, `png_jmpbuf`), the user's
   error and warning functions, benign errors (`png_set_benign_errors`), and what state a
   `png_struct` is in after a longjmp (what may still be called).
3. Memory: the user's allocator (`png_create_*_struct_2`, `png_set_mem_fn`), what libpng
   allocates and when, and the limits on it.
4. `png_get_*` / `png_set_*`: one table per chunk's data: the accessor pair, the `PNG_INFO_*`
   valid bit, and what each setter checks.
5. CRC: `png_crc_*`, `png_set_crc_action`, and what each action does on a bad CRC in a critical
   and in an ancillary chunk.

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

- `docs/surface-area/core.md` covers everything listed above, and the check passes.

## Files

This task may add and change only:

- `projects/libpng/docs/surface-area/core.md`
