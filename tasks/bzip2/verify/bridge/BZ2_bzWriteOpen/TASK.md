# Verify `BZ2_bzWriteOpen` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_bzWriteOpen` (`bzlib.c:916-959`, milestone M8 stdio
layer) to L3.

- **Oracle function:** `Bzip2.Oracle.Stdio.writeOpen`. Its header says what the model of files covers.
- **Library callees:** `BZ2_bzCompressInit`, each through its `Spec`. C's own functions are assumed only as
  `Bzip2/Bridge/Stdio.lean` states them, and `malloc` and `free` as `fn/BZ2_bzBuffToBuffDecompress/` does.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## What to prove

This task also defines what the other write functions share, in `fn/BZ2_bzWriteOpen/Handle.lean`: **`WriteRep`**, the relation between a
writing `Handle` and memory. It covers the `bzFile`'s fields, the compressor's `Rep` (`fn/BZ2_compressBlock/State.lean`) for the stream inside
it, `Holds` for the file, and that all are apart. State it so that it survives a call that changes only the caller's memory.

Every return: the parameter errors, a file already in error, `malloc` failing, `BZ2_bzCompressInit` failing (then `bzf` is freed), and success, which
gives `WriteRep`. `bzerror` may be null: cover both. `verbosity < 2` is an allowed precondition. If the contract for `malloc` covers only success, a failing one may be left out: say so in the record.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are missing. An attempt that
adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `BZ2_bzWriteOpen`.
- `projects/bzip2/bridge/results/BZ2_bzWriteOpen.toml` records the level proved, every precondition of the top theorem in words, `terminates = true`, and
  what stops the next level. L4 is not expected: the theorems about whole sequences of calls are in `proofs/Bzip2/Proofs/Stdio.lean`.
- `fn/BZ2_bzWriteOpen/` has `Spec.lean`, `Stack.lean` and `Example.lean`, as `AGENTS.md` asks.

A lower level honestly recorded is accepted. A statement weakened to reach a level is not, and neither is a precondition that the
library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/BZ2_bzWriteOpen/*`
- `projects/bzip2/bridge/results/BZ2_bzWriteOpen.toml`

Everything else stays as it is. Report anything outside these files under followups.
