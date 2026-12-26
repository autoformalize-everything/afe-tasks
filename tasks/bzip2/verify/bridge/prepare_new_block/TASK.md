# Verify `prepare_new_block` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `prepare_new_block`
(`bzlib.c:116-126`, 11 lines, milestone M2 Small helpers) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Stream.Compress.State.prepareNewBlock` (part). Note: Oracle also sets outputting := false, which is the caller's s->state = BZ_S_INPUT (bzlib.c:376): the proof must assume or ignore s->state; nblock/blockCRC/inUse = rl.next, numZ = 0 = zbits empty, blockNo + 1
- **Library callees:** none. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## Done when

- `projects/bzip2/bridge/check-task.sh prepare_new_block` passes.
- `projects/bzip2/bridge/results/prepare_new_block.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/prepare_new_block/*`
- `projects/bzip2/bridge/results/prepare_new_block.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
