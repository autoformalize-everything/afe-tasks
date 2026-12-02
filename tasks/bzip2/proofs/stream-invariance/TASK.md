# Proofs: streaming does not change the result

Prove that the resumable compressor and decompressor (`Bzip2.Oracle.Stream.Compress`,
`Bzip2.Oracle.Stream.Decompress`) agree with the one-shot oracle however the calls cut the input
and the output. `projects/bzip2/checks/proofs/stream-invariance.lean` states the four theorems,
under the names `Bzip2.Proofs.StreamInvariance` must give them:

- `decompress_chunks`: any run of `BZ2_bzDecompress` calls that reaches `BZ_STREAM_END` has
  reported `decompressStream`'s output and consumed its count;
- `decompress_small_agrees`: small and fast mode answer every call alike as long as neither
  reports `BZ_DATA_ERROR`. On a block whose last run is cut off, fast mode reports the error
  as soon as it writes the run's last byte (`bzlib.c:621-634`), and small mode, if that byte
  fills the buffer, only in a later call (`bzlib.c:764-780`), so a hypothesis on one run
  alone is not enough (`docs/surface-area.md` §2.2);
- `compress_roundtrip`: a compressed stream that reaches `BZ_STREAM_END`, after any calls,
  decompresses to the bytes it consumed;
- `compress_run_chunks`: with `BZ_RUN` calls, then `BZ_FINISH` with no input left to give, and
  the default work factor, the stream is `compress`'s, however input and output are cut. This
  is `compress`'s own convention (`Blocks.split` with `oneShot := false`). A single `BZ_FINISH`
  with all the input can differ when a block fills exactly (`bzlib.c:384-393`), so it is not
  in the hypothesis.

These are about the Lean models, not libbz2. They hold for libbz2 too, as far as the stream VM
has fuzzed it; the exceptions it found, stated in `docs/surface-area.md` §2.2 and
`fuzz/VM_FORMAT.md`, are why the hypotheses are what they are. If a statement is false of the
models, show the counterexample in your result's `debug` (`spec_broken`, kind `spec_mismatch`)
instead of proving a weaker one.

Expect the work to be an invariant of each state machine: what the state holds relates to how
much input is consumed and output reported, and stepping preserves it. Then `decompressStream`'s
and `compress`'s existing proofs (`Bzip2.Proofs.Decompress`, `Bzip2.Proofs.Compress`) supply
the rest.

## Done when

- `projects/bzip2/tools/check-task.sh proofs/stream-invariance` passes.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/proofs/Bzip2/Proofs/StreamInvariance.lean`
- `projects/bzip2/proofs/Bzip2/Proofs/StreamInvariance/*`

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
