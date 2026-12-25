# Verify `unRLE_obuf_to_output_SMALL` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `unRLE_obuf_to_output_SMALL`
(`bzlib.c:705-804`, 100 lines, milestone M6 Decompress block) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Stream.Decompress.Output.run` (part). Note: with small = true; C walks ll16/ll4 with BZ2_indexIntoF (BZ_GET_SMALL), the Oracle the tt links: the abstraction maps (ll16, ll4, cftab) to tt
- **Library callees:** `BZ2_indexIntoF`. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## Done when

- `projects/bzip2/bridge/check-task.sh unRLE_obuf_to_output_SMALL` passes.
- `projects/bzip2/bridge/results/unRLE_obuf_to_output_SMALL.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/unRLE_obuf_to_output_SMALL/*`
- `projects/bzip2/bridge/results/unRLE_obuf_to_output_SMALL.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
