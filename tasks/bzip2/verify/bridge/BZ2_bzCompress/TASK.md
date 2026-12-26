# Verify `BZ2_bzCompress` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_bzCompress`
(`bzlib.c:407-464`, 58 lines, milestone M7 Stream API) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Stream.Compress.step` (part). Note: requires strm and strm->state valid (bzlib.c:410-414; run models stateless streams); action int = Action (.invalid otherwise); result Step = status, consumed, produced, live allocations
- **Library callees:** `handle_compress`, `isempty_RL`. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## All calls

Cover every action and mode, the sequence and parameter errors included. `Spec` gives `Rep` for the Oracle's next
state after every call, so that calls can follow each other, and what `BZ2_bzCompressEnd` reads.

## If a callee's `Spec` is too weak

You may strengthen the `Spec` of `handle_compress` in its own directory and keep its record true. Never
weaken a conclusion or add a hypothesis there. This is an exception to the rule in `AGENTS.md`. For any other
callee, report `spec_broken` with the exact goal that fails.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are
missing. An attempt that adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh BZ2_bzCompress` passes.
- `projects/bzip2/bridge/results/BZ2_bzCompress.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/BZ2_bzCompress/*`
- `projects/bzip2/bridge/results/BZ2_bzCompress.toml`
- `projects/bzip2/bridge/fn/handle_compress/*`
- `projects/bzip2/bridge/results/handle_compress.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and the directories of functions not listed. No `Lifted.lean` changes. Report anything outside these files under followups.
