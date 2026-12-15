# Rocq copy of `Bzip2.Oracle.BitIO.BitWriter.writeBits`, and its differential fuzzer

Part of the bzip2 verification trial. The Rocq tracks (`vst`, `refinedc`) prove `bsW`
(`compress.c:71-78`) against a Rocq copy of its Oracle function, `Bzip2.Oracle.BitIO.BitWriter.writeBits`
(part; C keeps up to 31 bits in bsBuff and moves whole bytes to zbits first (bsNEEDW, compress.c:58-67); Oracle pushes bytes at once: abstract EState to the bits zbits[0..numZ) ++ top bsLive bits of bsBuff; requires n <= 24 and v < 2^n (C ORs v unmasked, compress.c:76)). Write that copy and the
libFuzzer harness that checks it against the Lean Oracle, as
`projects/bzip2/trial/difffuzz/README.md` ("Adding a harness for the next Oracle function")
says, with `F = bsW`, `O = Bzip2.Oracle.BitIO.BitWriter.writeBits` and `M = WriteBits`.

The copy is what two proof tracks will be held to, so it has to be the Oracle function, not
something close: the same results on every input the C function can be given, the same integer
widths and wrap-around. Write its definitions so that a proof about the C can state them
naturally (round 0's `ac_before` in `AssignCodes.v` is the example), and name the definition
that is the Oracle function itself in the file's header. Reuse the copies of other Oracle
functions in `rocqspec/theories/` where `Bzip2.Oracle.BitIO.BitWriter.writeBits` calls them.

## Done when

- The verify command passes: `build.sh bsW` builds the harness (and checks the extraction),
  and the harness runs two minutes without a finding.
- The PR records step 6: which deliberate mistake you put in the copy, and how fast the
  harness caught it.
- The harness's header comment lists the preconditions it keeps, in the words a proof would
  state them.

## Files

This task may add and change only:

- `projects/bzip2/rocqspec/theories/WriteBits.v`
- `projects/bzip2/rocqspec/extraction/WriteBits.v`
- `projects/bzip2/rocqspec/ocaml/WriteBits.ml`
- `projects/bzip2/rocqspec/ocaml/WriteBits.mli`
- `projects/bzip2/trial/difffuzz/bsW.c`
- `projects/bzip2/trial/difffuzz/bsW.ml`
- `projects/bzip2/trial/difffuzz/ffi/Bzip2/DiffFuzz/bsW.lean`
