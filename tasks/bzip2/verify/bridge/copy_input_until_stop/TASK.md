# Verify `copy_input_until_stop` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `copy_input_until_stop`
(`bzlib.c:288-329`, 42 lines, milestone M7 Stream API) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Stream.Compress.State.copyInput` (part). Note: input as ByteArray + pos (next_in/avail_in); returns the count taken, C the Bool progress_in (count > 0) and advances next_in/avail_in; total_in not modelled
- **Library callees:** `add_pair_to_block`. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are
missing. An attempt that adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh copy_input_until_stop` passes.
- `projects/bzip2/bridge/results/copy_input_until_stop.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/copy_input_until_stop/*`
- `projects/bzip2/bridge/results/copy_input_until_stop.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
