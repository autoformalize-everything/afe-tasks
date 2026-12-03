# Fuzz: the CRC, unit by unit

Write the unit harness `crc`: `projects/bzip2/fuzz/unit/crc_diff.c` compares libbz2's CRC code
with `Bzip2.Oracle.Crc`, called directly, with no block or stream around it.

- The table: `BZ2_crc32Table` (`crctable.c:31-99`) equals `Crc.table`, entry by entry. It is
  a constant, so check it once, in `LLVMFuzzerInitialize`.
- Updating: from a starting value the input chooses (not only `BZ_INITIALISE_CRC`'s), the C
  macros `BZ_UPDATE_CRC` over the input's bytes and then `BZ_FINALISE_CRC`
  (`bzlib_private.h:157-172`) give what `Crc.update` and `Crc.finalise` give, for any slice
  (`Crc.update`'s `start` and `stop`).
- Combining: the combined CRC step of the compressor (`compress.c:606-607`) equals
  `Crc.combine`, from any two values.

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

- `projects/bzip2/fuzz/run.sh crc 60 -runs=0` exits 0 (the task's verify runs it), and
  `tools/check_fuzz.py` accepts the harness.
- A 10-minute run (`fuzz/run.sh crc 600`) is reported in your result: executions, coverage,
  and each `AFE-FUZZ` line it found.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/fuzz/unit/crc_diff.c`
- `projects/bzip2/fuzz/ffi/Bzip2/Ffi/Unit/Crc.lean`
- `projects/bzip2/fuzz/corpus/crc-seed/*` (seed inputs, if you want any)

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
