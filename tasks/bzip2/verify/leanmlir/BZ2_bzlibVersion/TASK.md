# Verify `BZ2_bzlibVersion` on the `leanmlir` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_bzlibVersion`
(`bzlib.c:1369-1372`, 4 lines, milestone M2 Small helpers) as high as you can, up to
L1.

- **Oracle function:** none: no Oracle function corresponds to this C function, so L1 is its highest level. Note: returns the BZ_VERSION string; not modelled
- **Library callees:** none. Their tasks come first; their results records are in
  `projects/bzip2/leanmlir/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/leanmlir/AGENTS.md` first.

## Done when

- `projects/bzip2/leanmlir/check-task.sh BZ2_bzlibVersion` passes.
- `projects/bzip2/leanmlir/results/BZ2_bzlibVersion.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L1, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L1 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/leanmlir/fn/BZ2_bzlibVersion/*`
- `projects/bzip2/leanmlir/results/BZ2_bzlibVersion.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
