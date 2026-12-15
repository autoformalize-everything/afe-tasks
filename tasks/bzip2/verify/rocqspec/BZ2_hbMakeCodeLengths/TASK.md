# Rocq copy of `Bzip2.Oracle.Compress.Huffman.makeCodeLengths`, and its differential fuzzer

Part of the bzip2 verification trial. The Rocq tracks (`vst`, `refinedc`) prove `BZ2_hbMakeCodeLengths`
(`huffman.c:63-148`) against a Rocq copy of its Oracle function, `Bzip2.Oracle.Compress.Huffman.makeCodeLengths`
(exact; len out-param = result; requires 0 < alphaSize <= 258 and freq[i] < 2^23 (Int32 weight << 8, huffman.c:79-80); AssertH 2001/2002 (huffman.c:98, 112) as preconditions). Write that copy and the
libFuzzer harness that checks it against the Lean Oracle, as
`projects/bzip2/trial/difffuzz/README.md` ("Adding a harness for the next Oracle function")
says, with `F = BZ2_hbMakeCodeLengths`, `O = Bzip2.Oracle.Compress.Huffman.makeCodeLengths` and `M = MakeCodeLengths`.

The copy is what two proof tracks will be held to, so it has to be the Oracle function, not
something close: the same results on every input the C function can be given, the same integer
widths and wrap-around. Write its definitions so that a proof about the C can state them
naturally (round 0's `ac_before` in `AssignCodes.v` is the example), and name the definition
that is the Oracle function itself in the file's header. Reuse the copies of other Oracle
functions in `rocqspec/theories/` where `Bzip2.Oracle.Compress.Huffman.makeCodeLengths` calls them.

## Done when

- The verify command passes: `build.sh BZ2_hbMakeCodeLengths` builds the harness (and checks the extraction),
  and the harness runs two minutes without a finding.
- The PR records step 6: which deliberate mistake you put in the copy, and how fast the
  harness caught it.
- The harness's header comment lists the preconditions it keeps, in the words a proof would
  state them.

## Files

This task may add and change only:

- `projects/bzip2/rocqspec/theories/MakeCodeLengths.v`
- `projects/bzip2/rocqspec/extraction/MakeCodeLengths.v`
- `projects/bzip2/rocqspec/ocaml/MakeCodeLengths.ml`
- `projects/bzip2/rocqspec/ocaml/MakeCodeLengths.mli`
- `projects/bzip2/trial/difffuzz/BZ2_hbMakeCodeLengths.c`
- `projects/bzip2/trial/difffuzz/BZ2_hbMakeCodeLengths.ml`
- `projects/bzip2/trial/difffuzz/ffi/Bzip2/DiffFuzz/BZ2_hbMakeCodeLengths.lean`
