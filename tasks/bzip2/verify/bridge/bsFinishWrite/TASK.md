# Verify `bsFinishWrite` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `bsFinishWrite`
(`compress.c:45-54`, 10 lines, milestone M2 Small helpers) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.BitIO.BitWriter.finish` (part). Note: C appends the padded bytes to zbits (compress.c:46-53) and leaves bsLive <= 0; Oracle returns all the bytes: zbits[0..numZ) afterwards = finish of the abstracted writer
- **Library callees:** none. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## Done when

- `projects/bzip2/bridge/check-task.sh bsFinishWrite` passes.
- `projects/bzip2/bridge/results/bsFinishWrite.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/bsFinishWrite/*`
- `projects/bzip2/bridge/results/bsFinishWrite.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
