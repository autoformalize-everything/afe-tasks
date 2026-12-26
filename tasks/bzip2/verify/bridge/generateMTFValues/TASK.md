# Verify `generateMTFValues` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `generateMTFValues`
(`compress.c:119-231`, 113 lines, milestone M5 Compress block) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Compress.Mtf.generateMtf` (part). Note: Oracle takes the BWT last column; C reads block[ptr[i]-1] itself (compress.c:166); syms/freq/nInUse = s->mtfv[0..nMTF)/s->mtfFreq/s->nInUse; mtfv overwrites ptr in arr1 behind the reads
- **Library callees:** `makeMaps_e`. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## For the next function

`sendMTFValues` relies on `mtfFreq` being the counts of `mtfv`, on `1 <= nMTF <= nblock + 1`, and on every symbol
being below `nInUse + 2`. `Spec` must give all three.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are
missing. An attempt that adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh generateMTFValues` passes.
- `projects/bzip2/bridge/results/generateMTFValues.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/generateMTFValues/*`
- `projects/bzip2/bridge/results/generateMTFValues.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
