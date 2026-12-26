# Fuzz: the stdio layer against its Oracle

A unit harness (`projects/bzip2/fuzz/README.md`, "Unit harnesses"), `stdio`, that runs the same program of calls on
libbz2's stdio layer and on `Bzip2.Oracle.Stdio`, and aborts on any difference.

- **The program** comes from the input: a mode, the file's bytes, the failures, and a list of calls with their sizes. Cover
  both interfaces (`BZ2_bzRead` and `BZ2_bzread`, and so on), closing at any point, and `BZ2_bzReadGetUnused`.
- **The C side's `FILE` is the model's**: include `bzlib.c` from `build/upstream/` with `fread`, `fwrite`, `fgetc`, `ungetc`,
  `ferror`, `fflush`, `fopen`, `fdopen` and `fclose` replaced by the harness's own deterministic versions, driven by the same
  script. That tests the library's logic.
- **The model of stdio itself** is tested apart, in the same harness: some inputs run against the real C library through
  `fopencookie`, unbuffered, with the failures injected in the cookie's functions.
- **Compare** after every call: the return value, `*bzerror`, `BZ2_bzerror`'s number, the bytes delivered, and at the end
  the bytes written and the allocations still live. Do not make calls that the model's header puts outside it.
- Print one `AFE-FUZZ: stdio: ...` line in stable words before aborting.

## Done when

- The verify command passes, and five minutes with `-fork=4 -ignore_crashes=1` find nothing.
- The PR says how fast three planted mistakes are caught: one in the C's error handling, one in the Oracle's `read`, and one
  in the model of `fread`.

A real disagreement is a followup with its input, not something to hide in the harness. Say if the cause is in the Oracle.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/fuzz/unit/stdio_diff.c`
- `projects/bzip2/fuzz/ffi/Bzip2/Ffi/Unit/Stdio.lean`
- `projects/bzip2/fuzz/corpus/stdio-seed/*`

## Rules

Read "The Lean formalization" in `projects/bzip2/README.md` and all of `projects/bzip2/STYLE.md` first. The C in
`projects/bzip2/upstream/` decides every detail; cite it as `file.c:LINE` after reading the lines.
