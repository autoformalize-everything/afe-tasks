# Verify `BZ2_hbCreateDecodeTables` on the `refinedc` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_hbCreateDecodeTables`
(`huffman.c:170-200`, 31 lines, milestone M1 Huffman) as high as you can, up to
L3.

- **Oracle function:** `Bzip2.Oracle.Decompress.Huffman.createDecodeTables` (exact). Its Rocq copy is `Bzip2Spec.CreateDecodeTables` in `projects/bzip2/rocqspec/theories/CreateDecodeTables.v`; prove against the definition its header names as the Oracle function, and put that constant in `oracle`. Note: limit/base/perm out-params = the Tables fields (minLen is the argument); perm entries past the symbols of length minLen..maxLen are left as they were in C, 0 in the Oracle; requires length[i] <= 21 (huffman.c:186)
- **Library callees:** none. Their tasks come first; their results records are in
  `projects/bzip2/refinedc/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/refinedc/AGENTS.md` first.

## Done when

- `projects/bzip2/refinedc/check-task.sh BZ2_hbCreateDecodeTables` passes.
- `projects/bzip2/refinedc/results/BZ2_hbCreateDecodeTables.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L3, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L3 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/refinedc/fn/BZ2_hbCreateDecodeTables/*`
- `projects/bzip2/refinedc/results/BZ2_hbCreateDecodeTables.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
