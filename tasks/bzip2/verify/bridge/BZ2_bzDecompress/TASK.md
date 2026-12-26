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

## Step 1: a gap in `BZ2_decompress`'s contract

`s->calculatedCombinedCRC` (byte 3188 of the `DState`) belongs to `BZ2_bzDecompress`
(`bzlib.c:833-835`, `847`). `BZ2_decompress` never writes it, but its `Spec` does not say so: `Own`
(`State.lean`) is the whole `DState`, and no clause of `Rep` mentions the field. Without it the
combined CRC cannot be proved. Fix this in `fn/BZ2_decompress/`.

The suggested way is the one `s->verbosity` already takes: a field in `Ghost`, a clause in `Core`,
and its equality in `Post`, `Ends` and `Result`, for `needInput`, `streamEnd` and `block`. Another
way is fine if `Spec` ends up giving the field after those three results. `between_initialized`
(`StateInit.lean`) must give it for the first call, where it is 0.

You may also strengthen that directory's theorems where a later step needs it. Do not weaken a
conclusion or add a hypothesis there. `BZ2_decompress` stays at L3, with its record kept true.

## Step 2: the memory between two calls

Define the relation between memory and the Oracle's `State` between calls of `BZ2_bzDecompress`,
for the stages parsing, output and idle. It has to survive:

- **a new input and output window:** the caller sets `next_in`, `avail_in`, `next_out`, `avail_out`;
- **a new `pos`:** the last call's is dead, and the next is a new object, so the clauses of `Rep`
  that mention `pos` are shown again. `BZ2_decompress`'s record describes this under followups;
- **a block partly written out:** the output loop's `Hyps` for the state it left, beside what the
  parser needs to go on at `blkhdr1` afterwards.

Show that it holds after `BZ2_bzDecompressInit` (from `between_initialized`).

## Step 3: the loop

1. One pass: the parse, the output, and the block's CRC and combined CRC (`bzlib.c:824-836`).
2. All passes, against `Decompress.loop`. The Oracle's fuel, `2 * (inEnd - start) + 4`, must be
   shown to be enough, so that its fuel-0 `.ok` never happens: a pass that begins at `blkhdr1` and
   ends a block reads at least 80 bits. `proofs/Bzip2/Proofs/StreamInvariance/` has lemmas to start
   from (`Resume.Call.arm_bits`, `Resume.Run.go_fuel`).
3. The same count keeps `s->currBlockNo` below `2^31 - 1`, which `BZ2_decompress` requires. State
   what is needed as a bound on `currBlockNo` at the start of the call and the input of the call. A
   first call with any `avail_in` must meet it.
4. The three `BZ_PARAM_ERROR` returns (`bzlib.c:812-815`).

## Step 4: `Spec.lean`, `Stack.lean` and the record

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
