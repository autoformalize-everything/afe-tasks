# Verify `init_RL` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `init_RL`
(`bzlib.c:130-135`, 6 lines, milestone M2 Small helpers) as high as you can, up to
L1.

- **Oracle function:** none: no Oracle function corresponds to this C function, so L1 is its highest level. Note: two field writes (state_in_ch = 256, state_in_len = 0, bzlib.c:130-135); the Oracle has them only inside Stream.Compress.State.flushRL and as Blocks.State defaults
- **Library callees:** none. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## Callers need a `Spec`

This function has no Oracle function, so its level stops at L1, but its callers can reach L3 only through
its `Spec`. Write `fn/init_RL/Spec.lean` with `Spec` and `entry_spec`, as `AGENTS.md` asks from L2 up. It says
exactly what memory the call leaves.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are
missing. An attempt that adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh init_RL` passes.
- `projects/bzip2/bridge/results/init_RL.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L1, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L1 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/init_RL/*`
- `projects/bzip2/bridge/results/init_RL.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
