# Verify `BZ2_bzclose` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_bzclose` (`bzlib.c:1517-1535`, milestone M8 stdio
layer) to L3.

- **Oracle function:** `Bzip2.Oracle.Stdio.bzclose`. Its header says what the model of files covers.
- **Library callees:** `BZ2_bzWriteClose`, `BZ2_bzReadClose`, each through its `Spec`. C's own functions are assumed only as
  `Bzip2/Bridge/Stdio.lean` states them, and `malloc` and `free` as `fn/BZ2_bzBuffToBuffDecompress/` does.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## What to prove

From any handle the other functions leave, failed ones included: everything is freed, the file is closed once unless it is `stdin` or `stdout`, and
nothing is read through the handle after it is freed. When the first `BZ2_bzWriteClose` fails, the second, with `abandon` 1, frees it.

## If a callee's `Spec` is too weak

You may strengthen the `Spec` of `BZ2_bzWriteClose`, `BZ2_bzWriteClose64`, `BZ2_bzReadClose` in its own directory and keep its record true.
Never weaken a conclusion or add a hypothesis there. This is an exception to the rule in `AGENTS.md`. For any other callee,
report `spec_broken` with the exact goal that fails.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are missing. An attempt that
adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `BZ2_bzWriteClose`, `BZ2_bzWriteClose64`, `BZ2_bzReadClose`, `BZ2_bzclose`.
- `projects/bzip2/bridge/results/BZ2_bzclose.toml` records the level proved, every precondition of the top theorem in words, `terminates = true`, and
  what stops the next level. L4 is not expected: the theorems about whole sequences of calls are in `proofs/Bzip2/Proofs/Stdio.lean`.
- `fn/BZ2_bzclose/` has `Spec.lean`, `Stack.lean` and `Example.lean`, as `AGENTS.md` asks.

A lower level honestly recorded is accepted. A statement weakened to reach a level is not, and neither is a precondition that the
library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/BZ2_bzclose/*`
- `projects/bzip2/bridge/results/BZ2_bzclose.toml`
- `projects/bzip2/bridge/fn/BZ2_bzWriteClose/*`
- `projects/bzip2/bridge/results/BZ2_bzWriteClose.toml`
- `projects/bzip2/bridge/fn/BZ2_bzWriteClose64/*`
- `projects/bzip2/bridge/results/BZ2_bzWriteClose64.toml`
- `projects/bzip2/bridge/fn/BZ2_bzReadClose/*`
- `projects/bzip2/bridge/results/BZ2_bzReadClose.toml`

Everything else stays as it is. Report anything outside these files under followups.
