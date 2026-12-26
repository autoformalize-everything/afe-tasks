# Verify `BZ2_bzBuffToBuffCompress` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_bzBuffToBuffCompress`
(`bzlib.c:1250-1298`, 49 lines, milestone M7 Stream API) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Stream.Compress.run` (part). Note: the call sequence is run level wf source [(.finish, sourceLen, *destLen)] (Init, one BZ_FINISH, End); C maps BZ_FINISH_OK to BZ_OUTBUFF_FULL and sets *destLen; argument checks and malloc never failing (failAt = none) are preconditions; Bzip2.Oracle.compress differs (oneShot, workFactor 30, no output limit; Blocks.lean:37-47)
- **Library callees:** `BZ2_bzCompress`, `BZ2_bzCompressEnd`, `BZ2_bzCompressInit`. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## The allocator

`fn/BZ2_bzBuffToBuffDecompress/` states one contract for `malloc` and `free` and derives what its callees
ask for. Reuse it here. Allocations succeed: that is an accepted precondition.

## L4

`Bzip2.Proofs.StreamInvariance.compress_roundtrip` says that a finished stream decodes, by the Oracle's
`decompressStream`, to the input. With the step from `decompressStream` to `Bzip2.Spec.Format.readStream`
(`proofs/Bzip2/Proofs/Decompress/Stream.lean`; see how `BZ2_bzBuffToBuffDecompress` did it), that gives: when the C
returns `BZ_OK`, the specification reads the bytes at `dest` back to `source`. Prove it if the two chain; if
not, stop at L3 and name the missing lemma in `blocked`. Do not add to `proofs/`.

## If a callee's `Spec` is too weak

You may strengthen the `Spec` of `BZ2_bzCompressInit`, `BZ2_bzCompress` in its own directory and
keep its record true. Never
weaken a conclusion or add a hypothesis there. This is an exception to the rule in `AGENTS.md`. For any other
callee, report `spec_broken` with the exact goal that fails.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are
missing. An attempt that adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh BZ2_bzBuffToBuffCompress` passes.
- `projects/bzip2/bridge/results/BZ2_bzBuffToBuffCompress.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/BZ2_bzBuffToBuffCompress/*`
- `projects/bzip2/bridge/results/BZ2_bzBuffToBuffCompress.toml`
- `projects/bzip2/bridge/fn/BZ2_bzCompressInit/*`
- `projects/bzip2/bridge/results/BZ2_bzCompressInit.toml`
- `projects/bzip2/bridge/fn/BZ2_bzCompress/*`
- `projects/bzip2/bridge/results/BZ2_bzCompress.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and the directories of functions not listed. No `Lifted.lean` changes. Report anything outside these files under followups.
