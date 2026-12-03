# Fuzz: move-to-front and RLE2, unit by unit

Write the unit harness `mtf`: `projects/bzip2/fuzz/unit/mtf_diff.c` compares libbz2's
`makeMaps_e` and `generateMTFValues` (`compress.c:106-231`) with `Bzip2.Oracle.Compress.Mtf`
(`makeMaps`, `generateMtf`).

- Both C functions are `static`: include `compress.c` from the build's copy of the sources, as
  the README says (`build.sh` puts the headers' directory on the include path).
- Set up an `EState` as `BZ2_bzCompressInit` does (`bzlib.c:177-201`), in particular with
  `s->mtfv` and `s->ptr` sharing `arr1`: `generateMTFValues` reads the sort map while it
  writes the symbols over it, and the harness must exercise that aliasing, not avoid it.
- From the input, take a block, a permutation of its positions for `s->ptr` (the function does
  not need it sorted, so any permutation is fair; say how you derive it), and `s->inUse`: the
  block's bytes, plus any others the input marks (a map may list bytes that never occur,
  `docs/DEVIATIONS.md` "Not deviations"). The oracle gets the last column the C reads
  (`block[ptr[i]-1]`, wrapping) and the same `inUse`.
- Compare `nInUse` and `unseqToSeq` (from `makeMaps`), `nMTF`, every `mtfv` symbol up to and
  including EOB, and `mtfFreq` over the whole alphabet (`nInUse + 2` entries). Cover long runs
  of the front byte, whose RUNA/RUNB digits (`compress.c:170-188`, `compress.c:212-226`) are
  the part most worth fuzzing, and block sizes up to 900000 (allow large blocks from small
  inputs, e.g. by repeating, so that libFuzzer stays fast).

Read "Unit harnesses" in `projects/bzip2/fuzz/README.md` and follow the reference harness,
`fuzz/unit/huffman_diff.c` with `fuzz/ffi/Bzip2/Ffi/Unit/Huffman.lean`: the header comment gives
the input layout and every precondition with the C lines it comes from, any input is valid
(`unit_input` reads zeros past the end), the Lean calls exchange `ByteArray`s
(`Bzip2.Ffi.Unit.Bytes`), and a disagreement prints its details and then one `unit_fail` line
in stable words with no numbers, which the fuzz runner groups by.

Fixing the disagreements the harness finds is not this task's job. A disagreement is a finding
about the oracle (or about libbz2): make sure it is not the harness's doing, then report each
kind under followups, with its input (hex if small) and the C lines that decide it, and leave
the oracle alone. A standing campaign is added to `tasks/bzip2/fuzz.toml` after this task.

## Done when

- `projects/bzip2/fuzz/run.sh mtf 60 -runs=0` exits 0 (the task's verify runs it), and
  `tools/check_fuzz.py` accepts the harness.
- A 10-minute run (`fuzz/run.sh mtf 600`) is reported in your result: executions, coverage,
  and each `AFE-FUZZ` line it found.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/fuzz/unit/mtf_diff.c`
- `projects/bzip2/fuzz/ffi/Bzip2/Ffi/Unit/Mtf.lean`
- `projects/bzip2/fuzz/corpus/mtf-seed/*` (seed inputs, if you want any)

## Ground rules

Read "The Lean formalization" in `projects/bzip2/README.md` and all of `projects/bzip2/STYLE.md`
first; reviewers hold the change to exactly those rules and this task. Behaviour is the vendored
bzip2's: the C sources in `projects/bzip2/upstream` (commit f5dfc96: 1.0.8 plus later fixes), documented in
`projects/bzip2/docs/surface-area.md`. Cite them as `file.c:LINE` or `file.c:FROM-TO`, and read
the lines before you cite them. Build C code out of tree.

Change only the files listed under "Files" above: add your own modules, import what you need
directly, and leave everything else alone, in particular `projects/bzip2/upstream`, `projects/bzip2/tools/`,
`projects/bzip2/checks/` and the root modules. Unit tests are `#guard`s in the test module named
there.

`projects/bzip2/tools/verify.sh` must pass; it runs named stages (`packages sources build style axioms lint test`),
and after a failure you can rerun one: `projects/bzip2/tools/verify.sh style`. Quote its `verify: ...` lines in your
result's summary.
