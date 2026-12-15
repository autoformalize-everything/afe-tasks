# Verify `bsW` on the `refinedc` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `bsW`
(`compress.c:71-78`, 8 lines, milestone M2 Small helpers) as high as you can, up to
L3.

- **Oracle function:** `Bzip2.Oracle.BitIO.BitWriter.writeBits` (part). Its Rocq copy is `Bzip2Spec.WriteBits` in `projects/bzip2/rocqspec/theories/WriteBits.v`; prove against the definition its header names as the Oracle function, and put that constant in `oracle`. Note: C keeps up to 31 bits in bsBuff and moves whole bytes to zbits first (bsNEEDW, compress.c:58-67); Oracle pushes bytes at once: abstract EState to the bits zbits[0..numZ) ++ top bsLive bits of bsBuff; requires n <= 24 and v < 2^n (C ORs v unmasked, compress.c:76)
- **Library callees:** none. Their tasks come first; their results records are in
  `projects/bzip2/refinedc/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/refinedc/AGENTS.md` first.

## Done when

- `projects/bzip2/refinedc/check-task.sh bsW` passes.
- `projects/bzip2/refinedc/results/bsW.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L3, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L3 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/refinedc/fn/bsW/*`
- `projects/bzip2/refinedc/results/bsW.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
