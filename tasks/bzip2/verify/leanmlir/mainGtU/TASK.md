# Verify `mainGtU` on the `leanmlir` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `mainGtU`
(`blocksort.c:345-469`, 125 lines, milestone M4 Main sort) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Compress.MainSort.gt` (exact). Note: private: open private gt from Bzip2.Oracle.Compress.MainSort; (Bool, *budget) = Bool x Int; block and quadrant carry the 34 overshoot entries; i1 != i2. In the results record, write the oracle as `Bzip2.Oracle.Compress.MainSort.gt`: since afe-oss #155, check-task matches a private constant by its user-facing name (the previous attempt, afe-oss #154, has the proof)
- **Library callees:** none. Their tasks come first; their results records are in
  `projects/bzip2/leanmlir/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/leanmlir/AGENTS.md` first.

## Done when

- `projects/bzip2/leanmlir/check-task.sh mainGtU` passes.
- `projects/bzip2/leanmlir/results/mainGtU.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/leanmlir/fn/mainGtU/*`
- `projects/bzip2/leanmlir/results/mainGtU.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
