# Verify `BZ2_hbMakeCodeLengths` on the `refinedc` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_hbMakeCodeLengths`
(`huffman.c:63-148`, 86 lines, milestone M1 Huffman) as high as you can, up to
L3.

- **Oracle function:** `Bzip2.Oracle.Compress.Huffman.makeCodeLengths` (exact). Its Rocq copy is `Bzip2Spec.MakeCodeLengths` in `projects/bzip2/rocqspec/theories/MakeCodeLengths.v`; prove against the definition its header names as the Oracle function, and put that constant in `oracle`. Note: len out-param = result; requires 0 < alphaSize <= 258 and freq[i] < 2^23 (Int32 weight << 8, huffman.c:79-80); AssertH 2001/2002 (huffman.c:98, 112) as preconditions
- **Library callees:** `BZ2_bz__AssertH__fail`. Their tasks come first; their results records are in
  `projects/bzip2/refinedc/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/refinedc/AGENTS.md` first.

## Done when

- `projects/bzip2/refinedc/check-task.sh BZ2_hbMakeCodeLengths` passes.
- `projects/bzip2/refinedc/results/BZ2_hbMakeCodeLengths.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L3, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L3 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/refinedc/fn/BZ2_hbMakeCodeLengths/*`
- `projects/bzip2/refinedc/results/BZ2_hbMakeCodeLengths.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
