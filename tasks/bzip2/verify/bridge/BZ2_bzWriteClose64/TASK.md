# Verify `BZ2_bzWriteClose64` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_bzWriteClose64` (`bzlib.c:1021-1086`, milestone M8 stdio
layer) to L3.

- **Oracle function:** `Bzip2.Oracle.Stdio.writeClose64`. Its header says what the model of files covers.
- **Library callees:** `BZ2_bzCompress`, `BZ2_bzCompressEnd`, each through its `Spec`. C's own functions are assumed only as
  `Bzip2/Bridge/Stdio.lean` states them, and `malloc` and `free` as `fn/BZ2_bzBuffToBuffDecompress/` does.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## What to prove

Every return, for `abandon` 0 and not: the handle null, a handle that reads, a file in error, a failure while finishing (the handle is then still
open, and `WriteRep` holds for a second close), and success, which frees everything. Each of the four counters may be null. `bzerror` may be null: cover both.

## One assumption about the stack is allowed

`generateMTFValues` turns the address of its array `yy` into an integer (`compress.c:205`). The semantics calls that
undefined when the array reaches 2^64 (`ptrtoint`, "address space exhausted"), and `alloca` does not refuse such an address. So with
`StackRoom` alone the theorem is false: `reuse_fits_counterexample` in `fn/handle_compress/PlacementGap.lean` (on the draft branch of
that task) is a memory where the default placement does it.

The project therefore allows one premise here besides `StackRoom`, as `generateMTFValues` has (`Hyps.fits`, its record): **in the
memories the call can reach, the placement puts an object of 256 bytes below 2^64.** It is an exception to "nothing else about the
stack" in `AGENTS.md`. It is not a reason for a lower level, nor for changes in a review, if:

- it speaks of the placement and of addresses only, never of what a function does or leaves;
- a lemma derives it for the default placement when the live objects lie below 2^62 (`fits_reuse` in
  `fn/handle_compress/Window.lean` is one);
- `Spec` and the record state it, so that callers can carry it.

`Setting.fits` there has this form. Where the call allocates live objects, state it for the memories with those objects too.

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
- `projects/bzip2/bridge/results/BZ2_bzWriteClose64.toml` records the level proved, every precondition of the top theorem in words, `terminates = true`, and
  what stops the next level. L4 is not expected: the theorems about whole sequences of calls are in `proofs/Bzip2/Proofs/Stdio.lean`.
- `fn/BZ2_bzWriteClose64/` has `Spec.lean`, `Stack.lean` and `Example.lean`, as `AGENTS.md` asks.

A lower level honestly recorded is accepted. A statement weakened to reach a level is not, and neither is a precondition that the
library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/*`
- `projects/bzip2/bridge/results/*`

The work belongs in `fn/BZ2_bzWriteClose64/`. Touch another function's directory only to strengthen a contract as said above, or
to repair a proof that such a change breaks. Everything else stays as it is: the C, the oracle, `proofs/`, the track's toolchain and
shared library, its scripts. Report anything outside these files under followups.
