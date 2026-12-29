# Proofs: one decompression call with room enough reads every valid stream

`BZ2_bzBuffToBuffDecompress` makes one `BZ2_bzDecompress` call with all the input. `decompress_chunks` says what that call gives if
it ends in `BZ_STREAM_END`. Nothing says yet that it does end so. Prove it, about the Oracle.

## What to prove

In a new `proofs/Bzip2/Proofs/Stdio/OneCall.lean`, imported by `proofs/Bzip2/Proofs/Stdio.lean`:

    theorem one_call_decodes (small : Bool) (input out : ByteArray) (used room : Nat)
        (h : decompressStream input = .ok (out, used)) (hroom : out.size ≤ room) : ...

The conclusion: in `Decompress.run small input [(input.size, room)]`, the second step (the one call after Init) has the status
`.streamEnd` and `produced = out`. State it for that list, or for the `stepAt` it unfolds to
(`run_eq` in `bridge/fn/BZ2_bzBuffToBuffDecompress/OracleSpec.lean` shows how; the proofs cannot import the bridge). It must hold for

- both modes, `small` true and false;
- `room` equal to `out.size`, not only larger: this is how the function is often called;
- an empty `out`, with `room = 0`;
- any bytes after the stream in `input`.

## What is there (read, not tried)

- `Stdio.Progress.live_start`: a stream that `decompressStream` reads is `Live` for the decompressor that Init makes.
- `Stdio.Progress.stepAt_live`: a call on a `Live` decompressor ends in `.streamEnd`, or in `.ok` with its room full or with input
  left that it was not offered. Here all the input is offered, so only the full room is left, and `room > out.size` follows by counting.
- `room = out.size` needs one more fact: a call that fills its room exactly with the last byte of the stream does not stop there. An output pass that
  leaves the block unfinished has bytes still to write (`Output.finished_iff` and `Output.run_spec` in `StreamInvariance/Output.lean`: `rem` is
  not `([], false)`, and the block is not corrupt), and they belong to `out`. `fut_out` and `loop_live` in `Stdio/Progress.lean`
  are where this shows; strengthen them, or prove a variant next to them.
- `decompress_chunks`: the bytes, once the status is known.

If the statement is false for `room = out.size` in either mode, that is the result: report `spec_broken` with the input, and commit the theorem for
`out.size < room`.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/proofs/Bzip2/Proofs/Stdio.lean`
- `projects/bzip2/proofs/Bzip2/Proofs/Stdio/*`

The statements of the theorems now in `Stdio.lean` stay as they are.

## Rules

Read "The Lean formalization" in `projects/bzip2/README.md` and all of `projects/bzip2/STYLE.md` first. The C in
`projects/bzip2/upstream/` decides every detail; cite it as `file.c:LINE` after reading the lines.
Partial work is welcome if it adds a proved theorem. An attempt that adds none reports `failure` and commits nothing.
