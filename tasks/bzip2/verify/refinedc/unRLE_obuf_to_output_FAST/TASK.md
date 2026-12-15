# Verify `unRLE_obuf_to_output_FAST` on the `refinedc` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `unRLE_obuf_to_output_FAST`
(`bzlib.c:535-682`, 148 lines, milestone M6 Decompress block) as high as you can, up to
L3.

- **Oracle function:** `Bzip2.Oracle.Stream.Decompress.Output.run` (part). Its Rocq copy is `Bzip2Spec.OutputRun` in `projects/bzip2/rocqspec/theories/OutputRun.v`; prove against the definition its header names as the Oracle function, and put that constant in `oracle`. Note: with small = false; state_out_*/k0/tPos/nblock_used/rNToGo/rTPos/calculatedBlockCRC = Output.State, next_out/avail_out = bytes/avail, return = corrupt; on corruption the bytes written are in the caller's buffer but unreported (bzlib.c:633-634), Oracle gives no bytes; total_out not modelled
- **Library callees:** none. Their tasks come first; their results records are in
  `projects/bzip2/refinedc/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/refinedc/AGENTS.md` first.

## Done when

- `projects/bzip2/refinedc/check-task.sh unRLE_obuf_to_output_FAST` passes.
- `projects/bzip2/refinedc/results/unRLE_obuf_to_output_FAST.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L3, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L3 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/refinedc/fn/unRLE_obuf_to_output_FAST/*`
- `projects/bzip2/refinedc/results/unRLE_obuf_to_output_FAST.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
