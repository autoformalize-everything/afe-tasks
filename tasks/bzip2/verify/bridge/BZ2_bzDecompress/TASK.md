# Verify `BZ2_bzDecompress` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_bzDecompress`
(`bzlib.c:808-858`, milestone M7 Stream API) to L3.

- **Oracle function:** `Bzip2.Oracle.Stream.Decompress.step` (part); `stepAt` is the windowed form.
  The caller makes no call after `BZ_DATA_ERROR`, `BZ_DATA_ERROR_MAGIC` or `BZ_MEM_ERROR`: that is
  undefined in C, and the Oracle is `halted`.
- **Library callees:** `BZ2_decompress`, `unRLE_obuf_to_output_FAST`, `unRLE_obuf_to_output_SMALL`,
  each through its `Spec`. `BZ2_bz__AssertH__fail` (`bzlib.c:855`) is never reached.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md`
first, then `fn/BZ2_decompress/Spec.lean` and `RunCall.lean` (`Result`, `CallPost`).

## The parts

Three tasks have proved the pieces, in this directory: `Between.lean` (the memory between two calls), `Pass.lean` (one pass of the loop) and
`Count.lean` (the Oracle's fuel is enough, and `currBlockNo` stays small). This task puts them together. If a part is wrong or too weak,
you may strengthen it here; report `spec_broken` only for a gap outside the files below.

## Step 1: the whole call

The induction over passes, from `Pass.lean`'s theorem and `Count.lean`'s measure, against `Decompress.loop` and `stepAt`. The three `BZ_PARAM_ERROR`
returns (`bzlib.c:812-815`) are in `Proof.lean`.

## Step 2: `Spec.lean`, `Stack.lean` and the record

`Spec` and `entry_spec`, as `fn/BZ2_decompress/Spec.lean` has. After every return other than
`BZ_PARAM_ERROR`, errors included, `Spec` gives what `BZ2_bzDecompressEnd` reads (`ClosePre` in
`fn/BZ2_bzDecompressEnd/Spec.lean`): both regions, the two links, and the three workspace pointers,
each null or the allocated array. Errors come from four places: `BZ2_decompress` (`Failed`), corrupt
output (`bzlib.c:823`), a block's CRC and the combined CRC. After an error the other fields need not
match the Oracle, and `Spec` says so.

`Spec` also gives the status, the input consumed, the bytes reported in the output buffer,
`avail_out`, the Oracle's allocator state, and a frame that keeps the stream's `bzfree` and `opaque`
slots. Corrupt fast-mode output may have written more bytes than it reports, inside the buffer.

`verbosity < 2` is an allowed precondition (`CONTRACT.md` section 8). Covering the `fprintf` calls is
better if it is cheap.

## Progress

A finished step is a good `partial`: commit it, and say which step is next. An attempt that adds no
new theorem reports `failure` and commits nothing. A gap that cannot be closed inside the files
below is `spec_broken`, naming the goal.

L4 is not expected: no theorem relates one call of `step` to `Bzip2.Spec`. Say so in `blocked`.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `BZ2_decompress` and `BZ2_bzDecompress`.
- `projects/bzip2/bridge/results/BZ2_bzDecompress.toml` records the level proved, every precondition
  of the top theorem in words, `terminates = true`, and what stops the next level.

A lower level honestly recorded is accepted. A statement weakened to reach a level is not, and
neither is a precondition that `BZ2_bzBuffToBuffDecompress` cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/fn/BZ2_bzDecompress/*`
- `projects/bzip2/bridge/results/BZ2_bzDecompress.toml`
- `projects/bzip2/bridge/fn/BZ2_decompress/*`, but not `Lifted.lean`
- `projects/bzip2/bridge/results/BZ2_decompress.toml`

Everything else stays as it is. Report anything outside these files under followups.
