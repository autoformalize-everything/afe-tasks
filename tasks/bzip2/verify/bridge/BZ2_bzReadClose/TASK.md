# Verify `BZ2_bzReadClose` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_bzReadClose` (`bzlib.c:1146-1160`, milestone M8 stdio
layer) to L3.

- **Oracle function:** `Bzip2.Oracle.Stdio.readClose`. Its header says what the model of files covers.
- **Library callees:** `BZ2_bzDecompressEnd`, each through its `Spec`. C's own functions are assumed only as
  `Bzip2/Bridge/Stdio.lean` states them, and `malloc` and `free` as `fn/BZ2_bzBuffToBuffDecompress/` does.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## What to prove

After any read, a failed one included, everything is freed. Also the null handle and a handle that writes. `bzerror` may be null: cover both.

## If another function's `Spec` is too weak

You may strengthen the `Spec` of any function this one calls, directly or not, in its own directory, and the shared
definitions there. This is an exception to the rule in `AGENTS.md`. Add conclusions or weaken hypotheses; never weaken a
conclusion or add a hypothesis. Repair every proof that the change breaks, in whichever directory it is, and keep the records true.
Do not report `spec_broken` for a gap that you can close this way.

The task's check covers this function, every function whose directory differs from `origin/master`, and every function that
imports one of those. It prints the list first.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are missing. An attempt that
adds none reports `failure` and commits nothing.

## Done when

- The task's check passes (`projects/bzip2/bridge/check-task.sh` for each function it lists).
- `projects/bzip2/bridge/results/BZ2_bzReadClose.toml` records the level proved, every precondition of the top theorem in words, `terminates = true`, and
  what stops the next level. L4 is not expected: the theorems about whole sequences of calls are in `proofs/Bzip2/Proofs/Stdio.lean`.
- `fn/BZ2_bzReadClose/` has `Spec.lean`, `Stack.lean` and `Example.lean`, as `AGENTS.md` asks.

A lower level honestly recorded is accepted. A statement weakened to reach a level is not, and neither is a precondition that the
library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/*`
- `projects/bzip2/bridge/results/*`

The work belongs in `fn/BZ2_bzReadClose/`. Touch another function's directory only to strengthen a contract as said above, or
to repair a proof that such a change breaks. Everything else stays as it is: the C, the oracle, `proofs/`, the track's toolchain and
shared library, its scripts. Report anything outside these files under followups.
