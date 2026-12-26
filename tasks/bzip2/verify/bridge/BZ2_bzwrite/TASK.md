# Verify `BZ2_bzwrite` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_bzwrite` (`bzlib.c:1495-1505`, milestone M8 stdio
layer) to L3.

- **Oracle function:** `Bzip2.Oracle.Stdio.bzwrite`. Its header says what the model of files covers.
- **Library callees:** `BZ2_bzWrite`, each through its `Spec`. C's own functions are assumed only as
  `Bzip2/Bridge/Stdio.lean` states them, and `malloc` and `free` as `fn/BZ2_bzBuffToBuffDecompress/` does.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## What to prove

Both returns: `len`, or -1. `WriteRep` holds after each.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are missing. An attempt that
adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `BZ2_bzwrite`.
- `projects/bzip2/bridge/results/BZ2_bzwrite.toml` records the level proved, every precondition of the top theorem in words, `terminates = true`, and
  what stops the next level. L4 is not expected: the theorems about whole sequences of calls are in `proofs/Bzip2/Proofs/Stdio.lean`.
- `fn/BZ2_bzwrite/` has `Spec.lean`, `Stack.lean` and `Example.lean`, as `AGENTS.md` asks.

A lower level honestly recorded is accepted. A statement weakened to reach a level is not, and neither is a precondition that the
library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/BZ2_bzwrite/*`
- `projects/bzip2/bridge/results/BZ2_bzwrite.toml`

Everything else stays as it is. Report anything outside these files under followups.
