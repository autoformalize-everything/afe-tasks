# Verify `BZ2_bzCompressEnd` on the `refinedc` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_bzCompressEnd`
(`bzlib.c:468-484`, 17 lines, milestone M7 Stream API) as high as you can, up to
L3.

- **Oracle function:** `Bzip2.Oracle.Stream.Compress.close` (part). Its Rocq copy is `Bzip2Spec.CompressClose` in `projects/bzip2/rocqspec/theories/CompressClose.v`; prove against the definition its header names as the Oracle function, and put that constant in `oracle`. Note: Oracle gives only the Alloc after the four frees; C also returns BZ_OK and clears strm->state; PARAM_ERROR paths (bzlib.c:471-474) not in close
- **Library callees:** none. Their tasks come first; their results records are in
  `projects/bzip2/refinedc/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/refinedc/AGENTS.md` first.

## Done when

- `projects/bzip2/refinedc/check-task.sh BZ2_bzCompressEnd` passes.
- `projects/bzip2/refinedc/results/BZ2_bzCompressEnd.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L3, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L3 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/refinedc/fn/BZ2_bzCompressEnd/*`
- `projects/bzip2/refinedc/results/BZ2_bzCompressEnd.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
