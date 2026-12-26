# Verify `BZ2_bzRead` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_bzRead` (`bzlib.c:1164-1220`, milestone M8 stdio
layer) to L3.

- **Oracle function:** `Bzip2.Oracle.Stdio.read`. Its header says what the model of files covers.
- **Library callees:** `BZ2_bzDecompress`, `myfeof`, each through its `Spec`. C's own functions are assumed only as
  `Bzip2/Bridge/Stdio.lean` states them, and `malloc` and `free` as `fn/BZ2_bzBuffToBuffDecompress/` does.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## What to prove

Every return, with the bytes delivered at `buf` when the result is `BZ_OK` or `BZ_STREAM_END`. After those two, `ReadRep` holds for the next call. After an
error, what `BZ2_bzReadClose` needs still holds, and the contents of `buf` are not described. The precondition is that no decoding error came before.

The loop ends: each pass reads from the file, uses input or delivers output, or returns. Give the measure, against the Oracle's own. `bzerror` may be null: cover both.

## If a callee's `Spec` is too weak

You may strengthen the `Spec` of `BZ2_bzReadOpen`, `BZ2_bzDecompress`, `myfeof` in its own directory and keep its record true.
Never weaken a conclusion or add a hypothesis there. This is an exception to the rule in `AGENTS.md`. For any other callee,
report `spec_broken` with the exact goal that fails.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are missing. An attempt that
adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `BZ2_bzReadOpen`, `BZ2_bzDecompress`, `myfeof`, `BZ2_bzRead`.
- `projects/bzip2/bridge/results/BZ2_bzRead.toml` records the level proved, every precondition of the top theorem in words, `terminates = true`, and
  what stops the next level. L4 is not expected: the theorems about whole sequences of calls are in `proofs/Bzip2/Proofs/Stdio.lean`.
- `fn/BZ2_bzRead/` has `Spec.lean`, `Stack.lean` and `Example.lean`, as `AGENTS.md` asks.

A lower level honestly recorded is accepted. A statement weakened to reach a level is not, and neither is a precondition that the
library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/BZ2_bzRead/*`
- `projects/bzip2/bridge/results/BZ2_bzRead.toml`
- `projects/bzip2/bridge/fn/BZ2_bzReadOpen/*`
- `projects/bzip2/bridge/results/BZ2_bzReadOpen.toml`
- `projects/bzip2/bridge/fn/BZ2_bzDecompress/*`
- `projects/bzip2/bridge/results/BZ2_bzDecompress.toml`
- `projects/bzip2/bridge/fn/myfeof/*`
- `projects/bzip2/bridge/results/myfeof.toml`

Everything else stays as it is. Report anything outside these files under followups.
