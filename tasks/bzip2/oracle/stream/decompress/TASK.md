# Oracle: the resumable decompressor, call for call

The oracle decompresses in one shot (`decompressStream`). libbz2's streaming API is a resumable
state machine: `BZ2_bzDecompressInit`, then any number of `BZ2_bzDecompress` calls, each with as
much input (`avail_in`) and output room (`avail_out`) as the caller gives it, then
`BZ2_bzDecompressEnd` (`projects/bzip2/upstream/bzlib.c`, `decompress.c`). Model it in
`Bzip2.Oracle.Stream.Decompress` so that every call answers exactly as libbz2's does: the same
status, the same number of input bytes consumed, the same output bytes reported and the same
number of live allocations afterwards, for `small` 0 and 1.

`projects/bzip2/checks/oracle/stream/decompress.lean` fixes the API (`State`, `init`, `step`,
`close`, and the driver `run`), says what `run` does, and holds libbz2's answers to a dozen call
sequences. The shared types (`Status`, `Step`, `Alloc`) are in `Bzip2.Oracle.Stream`
(`oracle/Bzip2/Oracle/Stream.lean`); do not change it. The stream VM (task
`bzip2/oracle/stream-vm`) builds on your state API, and `bzip2/proofs/stream-invariance` proves
things about `run`; keep both in mind.

What decides the answers (read the code; `docs/surface-area.md` §2.2 has the state table):

- Input is read a byte at a time and only when the decoder needs more bits (`GET_BITS`,
  `decompress.c:43-65`): what a call consumes depends on where the decoder suspends.
- With `avail_out` 0 a call still parses up to the end of the first block.
- Allocations: `DState` at Init; the block arrays once the header's level is read
  (`decompress.c:211-220`): `tt` in fast mode, `ll16` then `ll4` in small mode, both
  allocated before either is checked; `BZ2_bzDecompressEnd` frees what is there. `Alloc` models
  the caller's allocator, including one failing allocation.
- After `BZ_STREAM_END`, `BZ_SEQUENCE_ERROR` (`bzlib.c:818`).
- On corrupt data fast mode does not report the output of the call that fails
  (`bzlib.c:633-634`, `664-679`); small mode does. See the note in `docs/surface-area.md`
  §2.2 and the corrupt-data examples in the check.
- After `BZ_DATA_ERROR`, `BZ_DATA_ERROR_MAGIC` or `BZ_MEM_ERROR` (`Status.stopsDecompress`; not
  `Status.isError`, which also holds for the recoverable `BZ_SEQUENCE_ERROR` and
  `BZ_PARAM_ERROR`) libbz2 is undefined
  (`docs/upstream-bugs/stream-vm-call-after-error.md`); `run` makes no further call, and what
  `step` does on such a state is up to you.

Reuse the oracle's parts (bit reader, Huffman tables, block decoding, CRC) where they fit; leave
the one-shot API as it is. A call must cost about the work it does: no decoding again from the
start of the stream, so that decompressing a 900 kB block a byte at a time stays linear. The
diff fuzzer will run this compiled against libbz2.

## Done when

- `projects/bzip2/tools/check-task.sh oracle/stream/decompress` passes.
- Unit tests (`tests/Bzip2/Test/StreamDecompress*.lean`) include randomised chunkings of a few
  small streams, both modes: every run that reaches `BZ_STREAM_END` reports
  `decompressStream`'s output and consumed count.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/oracle/Bzip2/Oracle/Stream/Decompress.lean`
- `projects/bzip2/oracle/Bzip2/Oracle/Stream/Decompress/*`
- `projects/bzip2/tests/Bzip2/Test/StreamDecompress*.lean`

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
