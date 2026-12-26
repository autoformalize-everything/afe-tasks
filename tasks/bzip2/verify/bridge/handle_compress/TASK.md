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

## If a callee's `Spec` is too weak

You may strengthen the `Spec` of `copy_input_until_stop`, `copy_output_until_stop`, `flush_RL`,
`prepare_new_block`, `BZ2_compressBlock` in its own directory and keep its record true. Never
weaken a conclusion or add a hypothesis there. This is an exception to the rule in `AGENTS.md`. For any other
callee, report `spec_broken` with the exact goal that fails.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are
missing. An attempt that adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh handle_compress` passes.
- `projects/bzip2/bridge/results/handle_compress.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/handle_compress/*`
- `projects/bzip2/bridge/results/handle_compress.toml`
- `projects/bzip2/bridge/fn/copy_input_until_stop/*`
- `projects/bzip2/bridge/results/copy_input_until_stop.toml`
- `projects/bzip2/bridge/fn/copy_output_until_stop/*`
- `projects/bzip2/bridge/results/copy_output_until_stop.toml`
- `projects/bzip2/bridge/fn/flush_RL/*`
- `projects/bzip2/bridge/results/flush_RL.toml`
- `projects/bzip2/bridge/fn/prepare_new_block/*`
- `projects/bzip2/bridge/results/prepare_new_block.toml`
- `projects/bzip2/bridge/fn/BZ2_compressBlock/*`
- `projects/bzip2/bridge/results/BZ2_compressBlock.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and the directories of functions not listed. No `Lifted.lean` changes. Report anything outside these files under followups.
