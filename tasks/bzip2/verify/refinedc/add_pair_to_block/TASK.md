# Verify `add_pair_to_block` on the `refinedc` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `add_pair_to_block`
(`bzlib.c:215-247`, 33 lines, milestone M2 Small helpers) as high as you can, up to
L3.

- **Oracle function:** `Bzip2.Oracle.Compress.Blocks.addPairToBlock` (exact). Its Rocq copy is `Bzip2Spec.AddPairToBlock` in `projects/bzip2/rocqspec/theories/AddPairToBlock.v`; prove against the definition its header names as the Oracle function, and put that constant in `oracle`. Note: EState block/nblock/blockCRC/inUse/state_in_ch/state_in_len = Blocks.State; requires state_in_ch < 256 (Oracle's none case is the callers' test, bzlib.c:254, 277) and 1 <= state_in_len <= 255 (len 0 writes inUse[-4], bzlib.c:238)
- **Library callees:** none. Their tasks come first; their results records are in
  `projects/bzip2/refinedc/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/refinedc/AGENTS.md` first.

## Done when

- `projects/bzip2/refinedc/check-task.sh add_pair_to_block` passes.
- `projects/bzip2/refinedc/results/add_pair_to_block.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L3, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L3 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/refinedc/fn/add_pair_to_block/*`
- `projects/bzip2/refinedc/results/add_pair_to_block.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
