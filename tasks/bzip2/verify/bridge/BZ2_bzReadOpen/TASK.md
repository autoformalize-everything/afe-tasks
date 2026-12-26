# Verify `BZ2_bzReadOpen` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_bzReadOpen` (`bzlib.c:1090-1142`, milestone M8 stdio
layer) to L3.

- **Oracle function:** `Bzip2.Oracle.Stdio.readOpen`. Its header says what the model of files covers.
- **Library callees:** `BZ2_bzDecompressInit`, each through its `Spec`. C's own functions are assumed only as
  `Bzip2/Bridge/Stdio.lean` states them, and `malloc` and `free` as `fn/BZ2_bzBuffToBuffDecompress/` does.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## What to prove

This task also defines what the other read functions share, in `fn/BZ2_bzReadOpen/Handle.lean`: **`ReadRep`**, the relation between a
reading `Handle` and memory. It covers the `bzFile`'s fields, the relation between calls of `BZ2_bzDecompress` that its `Spec` uses, the unread
input in `buf`, and `Holds` for the file. After a decoding error only what `BZ2_bzReadClose` needs is known: give that a relation of its own.

Every return, as for the write side, and the copy of `unused` (0 to 5000 bytes). With `nUnused` 0 the bytes at `unused` need not be defined:
`bzopen_or_bzdopen` passes an array it never wrote. `bzerror` may be null: cover both. `verbosity < 2` is an allowed precondition.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are missing. An attempt that
adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `BZ2_bzReadOpen`.
- `projects/bzip2/bridge/results/BZ2_bzReadOpen.toml` records the level proved, every precondition of the top theorem in words, `terminates = true`, and
  what stops the next level. L4 is not expected: the theorems about whole sequences of calls are in `proofs/Bzip2/Proofs/Stdio.lean`.
- `fn/BZ2_bzReadOpen/` has `Spec.lean`, `Stack.lean` and `Example.lean`, as `AGENTS.md` asks.

A lower level honestly recorded is accepted. A statement weakened to reach a level is not, and neither is a precondition that the
library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/BZ2_bzReadOpen/*`
- `projects/bzip2/bridge/results/BZ2_bzReadOpen.toml`

Everything else stays as it is. Report anything outside these files under followups.
