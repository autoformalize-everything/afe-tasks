# Verify `mainSort` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `mainSort`
(`blocksort.c:750-1011`, 262 lines, milestone M4 Main sort) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Compress.MainSort.sort?` (part). Note: Oracle takes workFactor and makes the budget itself (n * budgetPerByte wf = BZ2_blockSort's budgetInit, blocksort.c:1063-1066): requires *budget on entry to be that; returns none where C leaves *budget < 0 (ptr then partial); ftab with SETMASK bits = count/bigDone/smallDone; C also writes the overshoot into block/quadrant
- **Library callees:** `BZ2_bz__AssertH__fail`, `mainQSort3`. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## The parts are done

`fn/mainSort/State.lean`, `Radix.lean` and `Buckets.lean` prove the two halves. Join them: the theorem
against `sort?` for both outcomes (sorted, or the budget spent), `Spec.lean`, `Stack.lean`, `Example.lean` and
the record. After a spent budget `Spec` must still give what `BZ2_blockSort` needs to run `fallbackSort`:
the block's `nblock` bytes unchanged, and the arrays still writable.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are
missing. An attempt that adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh mainSort` passes.
- `projects/bzip2/bridge/results/mainSort.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/mainSort/*`
- `projects/bzip2/bridge/results/mainSort.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
