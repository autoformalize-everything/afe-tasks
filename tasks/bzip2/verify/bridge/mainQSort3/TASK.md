# Verify `mainQSort3` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `mainQSort3`
(`blocksort.c:620-717`, 98 lines, milestone M4 Main sort) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Compress.MainSort.quickSort` (exact). Note: private: open private quickSort from Bzip2.Oracle.Compress.MainSort; ptr in place and *budget = result; mnextsize/mnextswap ordering = where-clauses sizeOf/swapNext; AssertH 1001 (blocksort.c:646) as a precondition
- **Library callees:** `BZ2_bz__AssertH__fail`, `mainSimpleSort`, `mmed3`. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## If a callee's `Spec` is too weak

You may strengthen the `Spec` of `mainSimpleSort`, `mmed3` in its own directory and keep its record true. Never
weaken a conclusion or add a hypothesis there. This is an exception to the rule in `AGENTS.md`. For any other
callee, report `spec_broken` with the exact goal that fails.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are
missing. An attempt that adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh mainQSort3` passes.
- `projects/bzip2/bridge/results/mainQSort3.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/mainQSort3/*`
- `projects/bzip2/bridge/results/mainQSort3.toml`
- `projects/bzip2/bridge/fn/mainSimpleSort/*`
- `projects/bzip2/bridge/results/mainSimpleSort.toml`
- `projects/bzip2/bridge/fn/mmed3/*`
- `projects/bzip2/bridge/results/mmed3.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and the directories of functions not listed. No `Lifted.lean` changes. Report anything outside these files under followups.
