# Verify `BZ2_bzCompressInit` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_bzCompressInit`
(`bzlib.c:148-211`, 64 lines, milestone M7 Stream API) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Stream.Compress.init` (part). Note: verbosity ignored; strm == NULL and BZ_CONFIG_ERROR not modelled (precondition strm != NULL); allocations counted in Alloc (bzalloc NULL -> default_bzalloc); Option State = strm->state
- **Library callees:** `bz_config_ok`, `init_RL`, `prepare_new_block`, `default_bzalloc`, `default_bzfree`. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## Models to follow

`fn/BZ2_bzDecompressInit/` proves the decompressor's counterpart: reuse its treatment of the allocator
(`Allocation.Call`, `Room`, `Matches`) and of null callbacks. Every allocation may fail; what was allocated is
then freed (`bzlib.c:181-187`). After success, `Spec` gives `Rep` (`fn/BZ2_compressBlock/State.lean`) for the
Oracle's first state, and what `BZ2_bzCompressEnd` needs.

## Progress

A `partial` must add a proved theorem that the next attempt can build on: say which are proved and which are
missing. An attempt that adds none reports `failure` and commits nothing.

## Done when

- `projects/bzip2/bridge/check-task.sh BZ2_bzCompressInit` passes.
- `projects/bzip2/bridge/results/BZ2_bzCompressInit.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/BZ2_bzCompressInit/*`
- `projects/bzip2/bridge/results/BZ2_bzCompressInit.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
