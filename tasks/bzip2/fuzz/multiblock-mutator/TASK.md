# Fuzz: repair the CRCs of every block

`projects/bzip2/fuzz/decompress_diff.c` has a custom mutator: after libFuzzer's mutation, half
the time, `fix_crcs` rewrites the stored CRCs so that a changed block is not simply rejected as
"data" before the two decompressors' outputs can be compared. Today it repairs only the first
block's CRC and, for a one-block stream, the combined CRC after the end-of-stream magic (read
its header comment). In a stream of two or more blocks, a change to any later block, or to the
first block of a multi-block stream, still ends at a CRC error, so the fuzzer seldom compares
the output of anything past the first block.

Make `fix_crcs` repair every block of the stream:

- Each block's stored CRC (the 32 bits after its 48-bit block magic) becomes the CRC of the
  bytes that block decompresses to, as libbz2 computes it and checks it at the block's end
  (cite the lines in `decompress.c` and `bzlib.c`). Blocks start at any bit offset, not only
  at byte 4.
- The combined CRC after the end-of-stream magic becomes the combination of all the block
  CRCs, as libbz2 computes it (`bzlib.c:832-835`; the compressor's side is `compress.c:606-607`).
- Only CRC fields change; every other bit stays as it is. A stream whose structure is broken
  before some block (no block magic where one should be) is repaired up to there and left
  alone after it. Bound the work per input: the mutator runs on every second mutation, so
  measure executions per second on `corpus/seed` before and after and report both; a drop of
  more than a third needs a reason.
- How you find block boundaries is your choice (a bit scan for the block magic checked against
  libbz2's progress, repeated decompression that repairs one CRC per pass, or another way):
  say in the header comment which, and why a block magic that appears inside a block's data
  does not fool it.

Add `projects/bzip2/fuzz/test_fix_crcs.sh`, which the task's verify runs after the build: it
takes multi-block streams (`corpus/seed/made-two-blocks.bz2` and a stream of at least three
blocks that the script makes with the vendored bzip2 or libbz2, e.g. via
`tests/vectors/build-bzip2.sh`), overwrites every block CRC and the combined CRC with wrong
values, runs `fix_crcs` on them (through a test entry point in `decompress_diff.c`, compiled in
by a `-D` flag, or an environment variable the harness reads: your choice), and checks that the
result is byte-for-byte the original stream and that libbz2 decompresses it. It must also
change a byte inside the second block's data, repair, and show that libbz2 then fails, if at
all, with something other than a CRC error (`BZ_DATA_ERROR` from the CRC check). It exits
non-zero on any failure and finishes in seconds.

Update the mutator's description in `projects/bzip2/fuzz/README.md` ("Differential
decompression").

Fixing disagreements the improved fuzzer finds is not this task's job: report each kind under
followups, with its input (hex if small) and the C lines that decide it.

## Done when

- `sh projects/bzip2/fuzz/test_fix_crcs.sh` exits 0, and `fuzz/run.sh decompress 60 -runs=0`
  exits 0 (the task's verify runs both).
- Your result reports executions per second before and after, and a 10-minute run
  (`fuzz/run.sh decompress 600`): executions, coverage, and each `AFE-FUZZ` line it found.

## Files

This task may add and change only:

- `projects/bzip2/fuzz/decompress_diff.c`
- `projects/bzip2/fuzz/test_fix_crcs.sh`
- `projects/bzip2/fuzz/README.md`

## Ground rules

Read "The Lean formalization" in `projects/bzip2/README.md` and all of `projects/bzip2/STYLE.md`
first; reviewers hold the change to exactly those rules and this task. Behaviour is the vendored
bzip2's: the C sources in `projects/bzip2/upstream` (commit f5dfc96: 1.0.8 plus later fixes), documented in
`projects/bzip2/docs/surface-area.md`. Cite them as `file.c:LINE` or `file.c:FROM-TO`, and read
the lines before you cite them. Build C code out of tree.

Change only the files listed under "Files" above: add your own modules, import what you need
directly, and leave everything else alone, in particular `projects/bzip2/upstream`, `projects/bzip2/tools/`,
`projects/bzip2/checks/` and the root modules.

`projects/bzip2/tools/verify.sh` must pass; it runs named stages (`packages sources build style axioms lint test`),
and after a failure you can rerun one: `projects/bzip2/tools/verify.sh style`. Quote its `verify: ...` lines in your
result's summary.
