# Verify `handle_compress` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `handle_compress`
(`bzlib.c:360-403`, 44 lines, milestone M7 Stream API) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Stream.Compress.State.handleCompress` (part). Note: strm avail_in bytes/avail_out = input/availOut; returns (progress, consumed, bytes copied, state) where C updates strm; total_in/out not modelled
- **Library callees:** `BZ2_compressBlock`, `copy_input_until_stop`, `copy_output_until_stop`, `flush_RL`, `isempty_RL`, `prepare_new_block`. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## The state and the loop

State the theorem with `Rep` from `fn/BZ2_compressBlock/State.lean`. The function loops until input or output
runs out: give the measure that shows it ends, and match the Oracle's own fuel. Input and output windows
are the caller's, apart from each other and from the compressor's memory.

## Where the last attempts got to

The draft pull request has the whole proof, through `handle_compress_spec`, under two hypotheses: `SortDead` and `Setting.fits`. The
last attempts then recorded L0. Take up the proof again:

- **`SortDead` goes.** `BZ2_blockSort`'s `Post` now says that the objects it adds are dead (task `bzip2/bridge-compress/sort-dead`).
  Derive what `SortDead` said from it, and drop the hypothesis from every theorem.
- **`Setting.fits` stays**, as the next section says. Record the level that the theorems then have.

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

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are
missing. An attempt that adds none reports `failure` and commits nothing.

## Done when

- The task's check passes (`projects/bzip2/bridge/check-task.sh` for each function it lists).
- `projects/bzip2/bridge/results/handle_compress.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/*`
- `projects/bzip2/bridge/results/*`

The work belongs in `fn/handle_compress/`. Touch another function's directory only to strengthen a contract as said above, or
to repair a proof that such a change breaks. Everything else stays as it is: the C, the oracle, `proofs/`, the track's toolchain and
shared library, its scripts. Report anything outside these files under followups.
