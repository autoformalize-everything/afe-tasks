# Rocq copy of `Bzip2.Oracle.Compress.MainSort.gt`, and its differential fuzzer

Part of the bzip2 verification trial. The Rocq tracks (`vst`, `refinedc`) prove `mainGtU`
(`blocksort.c:345-469`) against a Rocq copy of its Oracle function, `Bzip2.Oracle.Compress.MainSort.gt`
(exact; private: open private gt from Bzip2.Oracle.Compress.MainSort; (Bool, *budget) = Bool x Int; block and quadrant carry the 34 overshoot entries; i1 != i2). Write that copy and the
libFuzzer harness that checks it against the Lean Oracle, as
`projects/bzip2/trial/difffuzz/README.md` ("Adding a harness for the next Oracle function")
says, with `F = mainGtU`, `O = Bzip2.Oracle.Compress.MainSort.gt` and `M = Gt`.

The copy is what two proof tracks will be held to, so it has to be the Oracle function, not
something close: the same results on every input the C function can be given, the same integer
widths and wrap-around. Write its definitions so that a proof about the C can state them
naturally (round 0's `ac_before` in `AssignCodes.v` is the example), and name the definition
that is the Oracle function itself in the file's header. Reuse the copies of other Oracle
functions in `rocqspec/theories/` where `Bzip2.Oracle.Compress.MainSort.gt` calls them.

## Done when

- The verify command passes: `build.sh mainGtU` builds the harness (and checks the extraction),
  and the harness runs two minutes without a finding.
- The PR records step 6: which deliberate mistake you put in the copy, and how fast the
  harness caught it.
- The harness's header comment lists the preconditions it keeps, in the words a proof would
  state them.

## Files

This task may add and change only:

- `projects/bzip2/rocqspec/theories/Gt.v`
- `projects/bzip2/rocqspec/extraction/Gt.v`
- `projects/bzip2/rocqspec/ocaml/Gt.ml`
- `projects/bzip2/rocqspec/ocaml/Gt.mli`
- `projects/bzip2/trial/difffuzz/mainGtU.c`
- `projects/bzip2/trial/difffuzz/mainGtU.ml`
- `projects/bzip2/trial/difffuzz/ffi/Bzip2/DiffFuzz/mainGtU.lean`
