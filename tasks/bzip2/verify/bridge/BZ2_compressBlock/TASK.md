# Verify `BZ2_compressBlock` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_compressBlock`
(`compress.c:602-667`, 66 lines, milestone M5 Compress block) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Stream.Compress.Block.closeBlock` (part). Note: EState -> arguments (blockSize100k, workFactor, blockNo, combinedCRC, bsBuff/bsLive as BitWriter, block/nblock/blockCRC/inUse as rl); Closed.zbits = zbits[0..numZ), Closed.bits = bsBuff/bsLive after; requires numZ = 0 on entry; the outputting flag is the caller's (State.compressBlock, bzlib.c:387)
- **Library callees:** `BZ2_blockSort`, `BZ2_bsInitWrite`, `bsFinishWrite`, `bsPutUChar`, `bsPutUInt32`, `bsW`, `generateMTFValues`, `sendMTFValues`. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## The state

Use `Rep`, `Inv` and the room theorem of `fn/BZ2_compressBlock/State.lean` (its header explains them). You may
strengthen its theorems. `Spec` is stated with them, for both values of `is_last_block`, for an empty
block, and for the first block.

## If a callee's `Spec` is too weak

You may strengthen the `Spec` of `BZ2_blockSort`, `generateMTFValues`, `sendMTFValues` in its own
directory and keep its record true. Never
weaken a conclusion or add a hypothesis there. This is an exception to the rule in `AGENTS.md`. For any other
callee, report `spec_broken` with the exact goal that fails.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are
missing. An attempt that adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh BZ2_compressBlock` passes.
- `projects/bzip2/bridge/results/BZ2_compressBlock.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/BZ2_compressBlock/*`
- `projects/bzip2/bridge/results/BZ2_compressBlock.toml`
- `projects/bzip2/bridge/fn/BZ2_blockSort/*`
- `projects/bzip2/bridge/results/BZ2_blockSort.toml`
- `projects/bzip2/bridge/fn/generateMTFValues/*`
- `projects/bzip2/bridge/results/generateMTFValues.toml`
- `projects/bzip2/bridge/fn/sendMTFValues/*`
- `projects/bzip2/bridge/results/sendMTFValues.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and the directories of functions not listed. No `Lifted.lean` changes. Report anything outside these files under followups.
