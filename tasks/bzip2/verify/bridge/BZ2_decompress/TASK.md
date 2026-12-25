# Verify `BZ2_decompress` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_decompress`
(`decompress.c:106-647`, 542 lines, milestone M6 Decompress block) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Stream.Decompress.Parser.run` (part). Note: DState + save_* = Machine.State, next_in/avail_in = inp/pos/inEnd, bzalloc = alloc; BZ_OK with state BZ_X_OUTPUT = Ret.block (output-stage fields); small mode fills ll16/ll4 (decompress.c:408-487, 530-561), the Oracle tt in both modes; exact only between calls that end in needInput/block/streamEnd
- **Library callees:** `BZ2_bz__AssertH__fail`, `BZ2_hbCreateDecodeTables`, `BZ2_indexIntoF`, `makeMaps_d`. Their tasks come first; their results records are in
  `projects/bzip2/bridge/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md` first.

## What is left to do here

The parts are proved by the tasks under `tasks/bzip2/bridge-decompress/`, in this function's directory:
`State.lean` (the relation to the Oracle's state, the entry and the exit), `Header.lean`, `Tables.lean`,
`Symbols.lean` (one theorem per label), `Output.lean` (the end of a block) and `SmallWalk.lean` (small
mode's links give the Oracle's bytes). This task puts them together:

1. every label's theorem into one about `Parser.go`, by induction on its fuel, and from it one about
   `Parser.run`: show that its fuel is enough, so that its `needInput` always means the input ran out;
2. the same for the lifted function, from its entry, with a fuel bound in terms of the input left and
   `nblockMAX`, so `terminates = true`;
3. `Spec.lean` with `Spec` and `entry_spec`, as `fn/unRLE_obuf_to_output_FAST/Spec.lean` has, so that
   `BZ2_bzDecompress` can use it for a first call and for a resumed one;
4. the results record: level, `uses`, preconditions. `Stack.lean`, from earlier attempts on this
   task's PR, has the stack bound.

**After an error.** For `dataError`, `dataErrorMagic` and `memError`, `Post` gives the return code
and `Failed` (`State.lean`): the regions of the `DState` and the stream, the back pointer, the three
workspace pointers (null or the allocated array), and a label's code in `s->state`, so never
`BZ_X_OUTPUT`. `output_run` gives it too, and `Failed.save` carries it over the common exit. `Spec`
must pass these facts on, with the frame, because `BZ2_bzBuffToBuffDecompress` calls
`BZ2_bzDecompressEnd` after an error. `Spec` does not relate the other fields to the Oracle's state
after an error, and says so: the caller may then only clean up, not decompress further. That is not
a gap in the parts.

A gap in one of the parts is reported as `spec_broken`, naming the part and the goal. An attempt that
adds no new theorem reports `failure` and commits nothing: no commit that only rewords the record.

## Done when

- `projects/bzip2/bridge/check-task.sh BZ2_decompress` passes.
- `projects/bzip2/bridge/results/BZ2_decompress.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/BZ2_decompress/*`
- `projects/bzip2/bridge/results/BZ2_decompress.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
