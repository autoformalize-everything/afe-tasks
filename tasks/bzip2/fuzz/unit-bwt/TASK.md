# Fuzz: the block sort, unit by unit

Write the unit harness `bwt`: `projects/bzip2/fuzz/unit/bwt_diff.c` compares libbz2's
`BZ2_blockSort` (`blocksort.c:1031-1089`) with the oracle's sorts, called directly on a block,
with no stream around it.

- Set up an `EState` as `BZ2_bzCompressInit` does: `arr1`, `arr2` (with `BZ_N_OVERSHOOT`
  spare words) and `ftab` as `bzlib.c:177-179` allocates them, `s->block` and `s->ptr` as
  `bzlib.c:198-201` points them, `verbosity` 0, and the block in `s->block`
  (`docs/surface-area.md` §6 has the preconditions).
- The work factor comes from the input, over `BZ2_bzCompressInit`'s whole range (0 to 250,
  0 meaning 30, `bzlib.c:161-164`), and often 1 to 3: `BZ2_blockSort` clamps it to 1..100 and
  gives the main sort a budget of `nblock * ((wfact-1)/3)`, which runs out at once below 4, so
  the fallback sort takes over (`blocksort.c:1044-1080`). Blocks of 10000 bytes and more reach
  the main sort; let small inputs make large and repetitive blocks (repeated patterns, long
  runs, periodic data: what exhausts the budget), so that libFuzzer stays fast.
- Compare the whole sort map `s->ptr[0..nblock)` and `s->origPtr`: below 10000 bytes with
  `FallbackSort.sort`; from 10000 with `MainSort.sort?` for the same work factor, and with
  `FallbackSort.sort` when that gives `none` (the budget ran out). Then compare the last column
  and `origPtr` with `ExactBwt.bwt`, which the compressor uses. Report in your result how
  often each path ran.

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

- `projects/bzip2/fuzz/run.sh bwt 60 -runs=0` exits 0 (the task's verify runs it), and
  `tools/check_fuzz.py` accepts the harness.
- A 10-minute run (`fuzz/run.sh bwt 600`) is reported in your result: executions, coverage,
  how often the main sort ran out of budget, and each `AFE-FUZZ` line it found.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/fuzz/unit/bwt_diff.c`
- `projects/bzip2/fuzz/ffi/Bzip2/Ffi/Unit/Bwt.lean`
- `projects/bzip2/fuzz/corpus/bwt-seed/*` (seed inputs, if you want any)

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
