# Verify `BZ2_bzopen` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_bzopen` (`bzlib.c:1463-1468`, milestone M8 stdio
layer) to L3.

- **Oracle function:** `Bzip2.Oracle.Stdio.bzopen`. Its header says what the model of files covers.
- **Library callees:** `bzopen_or_bzdopen`, each through its `Spec`. C's own functions are assumed only as
  `Bzip2/Bridge/Stdio.lean` states them, and `malloc` and `free` as `fn/BZ2_bzBuffToBuffDecompress/` does.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## What to prove

The one call, for every path and mode.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are missing. An attempt that
adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `BZ2_bzopen`.
- `projects/bzip2/bridge/results/BZ2_bzopen.toml` records the level proved, every precondition of the top theorem in words, `terminates = true`, and
  what stops the next level. L4 is not expected: the theorems about whole sequences of calls are in `proofs/Bzip2/Proofs/Stdio.lean`.
- `fn/BZ2_bzopen/` has `Spec.lean`, `Stack.lean` and `Example.lean`, as `AGENTS.md` asks.

A lower level honestly recorded is accepted. A statement weakened to reach a level is not, and neither is a precondition that the
library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/BZ2_bzopen/*`
- `projects/bzip2/bridge/results/BZ2_bzopen.toml`

Everything else stays as it is. Report anything outside these files under followups.
