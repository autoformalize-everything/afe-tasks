# Rocq copy of `Bzip2.Oracle.Compress.Blocks.addPairToBlock`, and its differential fuzzer

Part of the bzip2 verification trial. The Rocq tracks (`vst`, `refinedc`) prove `add_pair_to_block`
(`bzlib.c:215-247`) against a Rocq copy of its Oracle function, `Bzip2.Oracle.Compress.Blocks.addPairToBlock`
(exact; EState block/nblock/blockCRC/inUse/state_in_ch/state_in_len = Blocks.State; requires state_in_ch < 256 (Oracle's none case is the callers' test, bzlib.c:254, 277) and 1 <= state_in_len <= 255 (len 0 writes inUse[-4], bzlib.c:238)). Write that copy and the
libFuzzer harness that checks it against the Lean Oracle, as
`projects/bzip2/trial/difffuzz/README.md` ("Adding a harness for the next Oracle function")
says, with `F = add_pair_to_block`, `O = Bzip2.Oracle.Compress.Blocks.addPairToBlock` and `M = AddPairToBlock`.

The copy is what two proof tracks will be held to, so it has to be the Oracle function, not
something close: the same results on every input the C function can be given, the same integer
widths and wrap-around. Write its definitions so that a proof about the C can state them
naturally (round 0's `ac_before` in `AssignCodes.v` is the example), and name the definition
that is the Oracle function itself in the file's header. Reuse the copies of other Oracle
functions in `rocqspec/theories/` where `Bzip2.Oracle.Compress.Blocks.addPairToBlock` calls them.

## Done when

- The verify command passes: `build.sh add_pair_to_block` builds the harness (and checks the extraction),
  and the harness runs two minutes without a finding.
- The PR records step 6: which deliberate mistake you put in the copy, and how fast the
  harness caught it.
- The harness's header comment lists the preconditions it keeps, in the words a proof would
  state them.

## Files

This task may add and change only:

- `projects/bzip2/rocqspec/theories/AddPairToBlock.v`
- `projects/bzip2/rocqspec/extraction/AddPairToBlock.v`
- `projects/bzip2/rocqspec/ocaml/AddPairToBlock.ml`
- `projects/bzip2/rocqspec/ocaml/AddPairToBlock.mli`
- `projects/bzip2/trial/difffuzz/add_pair_to_block.c`
- `projects/bzip2/trial/difffuzz/add_pair_to_block.ml`
- `projects/bzip2/trial/difffuzz/ffi/Bzip2/DiffFuzz/add_pair_to_block.lean`
