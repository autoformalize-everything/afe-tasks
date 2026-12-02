# Proofs: the oracle's compressor writes strict streams

`Bzip2.Proofs.Compress.valid` proves that what `Bzip2.Oracle.compress` writes is a valid stream
of its input for `bzip2 -d`, i.e. under `Quirks.upstream`. Prove the same under
`Quirks.strict` (task `bzip2/spec/quirks`, `docs/DEVIATIONS.md`): the compressor relies on no
leniency of the C decoder. `projects/bzip2/checks/proofs/compress-strict.lean` states
`valid_strict` and `decodes_strict` in `Bzip2.Proofs.Compress.Strict`.

What strict adds to what `valid` already proves, and where the writer guarantees it:

- every code table has Kraft sum exactly 1. `BZ2_hbMakeCodeLengths` builds a Huffman tree over
  all `alphaSize` symbols, giving unused ones weight 1 (`huffman.c:80`), and rebuilds it with
  smaller weights when a code is longer than 17 bits (`huffman.c:114-146`). Every rebuild is
  still a full binary tree. This is the core of the task: state it about the oracle's code
  length construction, with the rescaling loop, and prove it;
- at most 18002 selectors (`compress.c:456-458`);
- RLE1 count bytes at most 251 (runs end at 255 bytes, `bzlib.c:276-277`);
- zero padding (`compress.c:46-54`) and one stream with nothing after it.

Reuse the proof of `valid` (`proofs/Bzip2/Proofs/Compress/*`) and build on its lemmas. Do not
copy it. If a lemma you need is private or stated too narrowly, add a variant in your own
modules.

## Done when

- `projects/bzip2/tools/check-task.sh proofs/compress-strict` passes.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/proofs/Bzip2/Proofs/Compress/Strict.lean`
- `projects/bzip2/proofs/Bzip2/Proofs/Compress/Strict/*`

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
