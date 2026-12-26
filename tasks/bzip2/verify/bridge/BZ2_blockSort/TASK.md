# Verify `BZ2_blockSort` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_blockSort`
(`blocksort.c:1031-1089`, 59 lines, milestone M4 Main sort) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Compress.ExactBwt.bwt` (part). Note: Oracle returns (last column, origPtr), not ptr: prove block[(ptr[i]+nblock-1) % nblock] = (bwt block wf).1[i] and s->origPtr = .2, with wf = s->workFactor; requires nblock > 0 (AssertH 1003)
- **Library callees:** `BZ2_bz__AssertH__fail`, `fallbackSort`, `mainSort`. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## If a callee's `Spec` is too weak

You may strengthen the `Spec` of `mainSort`, `fallbackSort` in its own directory and keep its record true. Never
weaken a conclusion or add a hypothesis there. This is an exception to the rule in `AGENTS.md`. For any other
callee, report `spec_broken` with the exact goal that fails.

## Where this stands

The contracts of the fallback sort were too weak, which put this task on hold.
`bzip2/bridge-compress/fallback-sort` and the two tasks before it fixed that: `fallbackSort`'s `Spec` now
gives the Oracle's order and the block put back. Continue from this task's pull request, which has the
path through the main sort (`main_path`, `run_search`).

- `Gap.lean` there shows that the old `Spec` was too weak. It no longer holds: delete it.
- What is left is the two paths through `fallbackSort` (`blocksort.c:1044-1045`, `1075-1080`), then the
  theorem for the whole function.
- L2 also needs that when `Bwt.rootSize w = w.size` the rotations of `w` are distinct, so that the
  Oracle's pointer is the C's. No theorem of `proofs/` says so. Prove it in `fn/BZ2_blockSort/`, and put
  the move to `proofs/` under followups.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are
missing. An attempt that adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh BZ2_blockSort` passes.
- `projects/bzip2/bridge/results/BZ2_blockSort.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/BZ2_blockSort/*`
- `projects/bzip2/bridge/results/BZ2_blockSort.toml`
- `projects/bzip2/bridge/fn/mainSort/*`
- `projects/bzip2/bridge/results/mainSort.toml`
- `projects/bzip2/bridge/fn/fallbackSort/*`
- `projects/bzip2/bridge/results/fallbackSort.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and the directories of functions not listed. No `Lifted.lean` changes. Report anything outside these files under followups.
