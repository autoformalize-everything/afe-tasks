# Verify `sendMTFValues` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `sendMTFValues`
(`compress.c:238-598`, 361 lines, milestone M5 Compress block) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Compress.Huffman.choose` (part). Note: choose (mtfv, alphaSize = nInUse+2) gives s->len, s->code, s->selector (compress.c:273-492); the bits it writes (compress.c:497-597) are Compress.Stream.writeMap/writeSelectors/writeLengths/writeSymbols over those tables, which the proof adds; C reads s->mtfFreq, the Oracle recounts it from mtfv
- **Library callees:** `BZ2_bz__AssertH__fail`, `BZ2_hbAssignCodes`, `BZ2_hbMakeCodeLengths`, `bsW`. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## The parts are done

`fn/sendMTFValues/State.lean`, `Choose.lean`, `Codes.lean` and `Write.lean` prove the sections. Join them: one
theorem for the whole call, `Spec.lean`, `Stack.lean`, `Example.lean` and the record. `Spec` gives the bytes in
`zbits` and the bit buffer exactly, as `Block.closeBlock` needs them, and says which fields changed.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are
missing. An attempt that adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh sendMTFValues` passes.
- `projects/bzip2/bridge/results/sendMTFValues.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/sendMTFValues/*`
- `projects/bzip2/bridge/results/sendMTFValues.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
