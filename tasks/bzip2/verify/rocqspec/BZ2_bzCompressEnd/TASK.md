# Rocq copy of `Bzip2.Oracle.Stream.Compress.close`, and its differential fuzzer

Part of the bzip2 verification trial. The Rocq tracks (`vst`, `refinedc`) prove `BZ2_bzCompressEnd`
(`bzlib.c:468-484`) against a Rocq copy of its Oracle function, `Bzip2.Oracle.Stream.Compress.close`
(part; Oracle gives only the Alloc after the four frees; C also returns BZ_OK and clears strm->state; PARAM_ERROR paths (bzlib.c:471-474) not in close). Write that copy and the
libFuzzer harness that checks it against the Lean Oracle, as
`projects/bzip2/trial/difffuzz/README.md` ("Adding a harness for the next Oracle function")
says, with `F = BZ2_bzCompressEnd`, `O = Bzip2.Oracle.Stream.Compress.close` and `M = CompressClose`.

The copy is what two proof tracks will be held to, so it has to be the Oracle function, not
something close: the same results on every input the C function can be given, the same integer
widths and wrap-around. Write its definitions so that a proof about the C can state them
naturally (round 0's `ac_before` in `AssignCodes.v` is the example), and name the definition
that is the Oracle function itself in the file's header. Reuse the copies of other Oracle
functions in `rocqspec/theories/` where `Bzip2.Oracle.Stream.Compress.close` calls them.

## Done when

- The verify command passes: `build.sh BZ2_bzCompressEnd` builds the harness (and checks the extraction),
  and the harness runs two minutes without a finding.
- The PR records step 6: which deliberate mistake you put in the copy, and how fast the
  harness caught it.
- The harness's header comment lists the preconditions it keeps, in the words a proof would
  state them.

## Files

This task may add and change only:

- `projects/bzip2/rocqspec/theories/CompressClose.v`
- `projects/bzip2/rocqspec/extraction/CompressClose.v`
- `projects/bzip2/rocqspec/ocaml/CompressClose.ml`
- `projects/bzip2/rocqspec/ocaml/CompressClose.mli`
- `projects/bzip2/trial/difffuzz/BZ2_bzCompressEnd.c`
- `projects/bzip2/trial/difffuzz/BZ2_bzCompressEnd.ml`
- `projects/bzip2/trial/difffuzz/ffi/Bzip2/DiffFuzz/BZ2_bzCompressEnd.lean`
