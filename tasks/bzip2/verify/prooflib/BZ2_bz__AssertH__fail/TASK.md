# Verify `BZ2_bz__AssertH__fail` on the `prooflib` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_bz__AssertH__fail`
(`bzlib.c:41-85`, 45 lines, milestone M7 Stream API) as high as you can, up to
L1.

- **Oracle function:** none: no Oracle function corresponds to this C function, so L1 is its highest level. Note: assert-fail path (fprintf, exit(3)); the Oracle takes AssertH conditions as preconditions
- **Library callees:** `BZ2_bzlibVersion`. Their tasks come first; their results records are in
  `projects/bzip2/prooflib/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/prooflib/AGENTS.md` first.

## Done when

- `projects/bzip2/prooflib/check-task.sh BZ2_bz__AssertH__fail` passes.
- `projects/bzip2/prooflib/results/BZ2_bz__AssertH__fail.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L1, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L1 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/prooflib/fn/BZ2_bz__AssertH__fail/*`
- `projects/bzip2/prooflib/results/BZ2_bz__AssertH__fail.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
