# Oracle: the resumable compressor, call for call

The oracle compresses in one shot (`compress`, byte-identical to libbz2 with work factor 30).
libbz2's streaming API is a resumable state machine: `BZ2_bzCompressInit(level, verbosity,
workFactor)`, then `BZ2_bzCompress` calls with `BZ_RUN`, `BZ_FLUSH` or `BZ_FINISH` and as much
input and output room as the caller gives, then `BZ2_bzCompressEnd`
(`projects/bzip2/upstream/bzlib.c:148-480`). Model it in `Bzip2.Oracle.Stream.Compress` so that
every call answers exactly as libbz2's does: the same status, input bytes consumed, output bytes
reported and live allocations afterwards.

`projects/bzip2/checks/oracle/stream/compress.lean` fixes the API (`State`, `init`, `step`,
`close`, and the driver `run`), says what `run` does, and holds libbz2's answers to a dozen call
sequences. The shared types (`Status`, `Action`, `Step`, `Alloc`) are in `Bzip2.Oracle.Stream`
(`oracle/Bzip2/Oracle/Stream.lean`); do not change it. The stream VM (task
`bzip2/oracle/stream-vm`) builds on your state API, and `bzip2/proofs/stream-invariance` proves
things about `run`.

What decides the answers (read the code; `docs/surface-area.md` §2.1 has the state table):

- Init checks its parameters (`bzlib.c:159-162`; work factor 0 means 30, `bzlib.c:164`) and
  makes four allocations (`EState`, `arr1`, `arr2`, `ftab`), freeing them if one fails.
- The modes (running, flushing, finishing, idle) and which action is a sequence or parameter
  error in which mode (`BZ2_bzCompress`, `bzlib.c:407-465`); `BZ_FINISH` and `BZ_FLUSH` fix
  `avail_in` for the calls that follow (`avail_in_expect`).
- `handle_compress` (`bzlib.c:360-401`): input goes through the run-length stage into the block
  until it holds `nblockMAX = 100000 * level - 19` (`bzlib.c:194`); a full block is closed at
  once under `BZ_RUN`, while under `BZ_FLUSH`/`BZ_FINISH` with all promised input taken the
  pending run is flushed into it first (`bzlib.c:384-393`). The stream VM's
  `check_c_stream` (`fuzz/stream_vm.c`) has the case where the two differ, and seeds
  `full-block-run` and `full-block-finish` hit it.
- Output is copied out of the compressed block as `avail_out` allows; a block is compressed
  whole when it closes.
- The work factor decides when the main sort gives up for the fallback sort
  (`blocksort.c:1039-1081`), which can change the BWT pointer of periodic blocks of 10 000 bytes
  or more. The oracle's `MainSort.sort?` and `ExactBwt.bwt` fix it at 30: add a work-factor
  parameter or variant, keeping their present signatures and behaviour for 30.

Reuse the oracle's block compressor; `compress` must stay byte-identical. The diff fuzzer will
run this compiled against libbz2, so a call must cost about the work it does.

## Done when

- `projects/bzip2/tools/check-task.sh oracle/stream/compress` passes.
- Unit tests (`tests/Bzip2/Test/StreamCompress*.lean`): randomised chunkings of a few small
  inputs with `BZ_FINISH` only give `compress`'s output; any chunking with `BZ_RUN`, `BZ_FLUSH`
  and `BZ_FINISH` gives a stream `decompressStream` decodes to the input consumed.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/oracle/Bzip2/Oracle/Stream/Compress.lean`
- `projects/bzip2/oracle/Bzip2/Oracle/Stream/Compress/*`
- `projects/bzip2/oracle/Bzip2/Oracle/Compress/MainSort.lean`
- `projects/bzip2/oracle/Bzip2/Oracle/Compress/ExactBwt.lean`
- `projects/bzip2/tests/Bzip2/Test/StreamCompress*.lean`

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
