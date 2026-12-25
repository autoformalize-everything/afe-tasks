# Verify `makeMaps_d` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `makeMaps_d`
(`decompress.c:26-36`, 11 lines, milestone M2 Small helpers) as high as you can, up to
L1.

- **Oracle function:** none: no Oracle function corresponds to this C function, so L1 is its highest level. Note: no function of its own: seqToUnseq[0..nInUse) is built as usedBytes while the map bits are read (Stream.Decompress.Parser arm .mapping2; Decompress.Header.parse), merged into BZ2_decompress's counterpart (decompress.c:282)
- **Library callees:** none. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## Done when

- `projects/bzip2/bridge/check-task.sh makeMaps_d` passes.
- `projects/bzip2/bridge/results/makeMaps_d.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L1, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L1 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/makeMaps_d/*`
- `projects/bzip2/bridge/results/makeMaps_d.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
