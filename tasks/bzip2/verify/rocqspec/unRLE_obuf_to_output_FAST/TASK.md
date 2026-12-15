# Rocq copy of `Bzip2.Oracle.Stream.Decompress.Output.run`, and its differential fuzzer

Part of the bzip2 verification trial. The Rocq tracks (`vst`, `refinedc`) prove `unRLE_obuf_to_output_FAST`
(`bzlib.c:535-682`) against a Rocq copy of its Oracle function, `Bzip2.Oracle.Stream.Decompress.Output.run`
(part; with small = false; state_out_*/k0/tPos/nblock_used/rNToGo/rTPos/calculatedBlockCRC = Output.State, next_out/avail_out = bytes/avail, return = corrupt; on corruption the bytes written are in the caller's buffer but unreported (bzlib.c:633-634), Oracle gives no bytes; total_out not modelled). Write that copy and the
libFuzzer harness that checks it against the Lean Oracle, as
`projects/bzip2/trial/difffuzz/README.md` ("Adding a harness for the next Oracle function")
says, with `F = unRLE_obuf_to_output_FAST`, `O = Bzip2.Oracle.Stream.Decompress.Output.run` and `M = OutputRun`.

The copy is what two proof tracks will be held to, so it has to be the Oracle function, not
something close: the same results on every input the C function can be given, the same integer
widths and wrap-around. Write its definitions so that a proof about the C can state them
naturally (round 0's `ac_before` in `AssignCodes.v` is the example), and name the definition
that is the Oracle function itself in the file's header. Reuse the copies of other Oracle
functions in `rocqspec/theories/` where `Bzip2.Oracle.Stream.Decompress.Output.run` calls them.

## Done when

- The verify command passes: `build.sh unRLE_obuf_to_output_FAST` builds the harness (and checks the extraction),
  and the harness runs two minutes without a finding.
- The PR records step 6: which deliberate mistake you put in the copy, and how fast the
  harness caught it.
- The harness's header comment lists the preconditions it keeps, in the words a proof would
  state them.

## Files

This task may add and change only:

- `projects/bzip2/rocqspec/theories/OutputRun.v`
- `projects/bzip2/rocqspec/extraction/OutputRun.v`
- `projects/bzip2/rocqspec/ocaml/OutputRun.ml`
- `projects/bzip2/rocqspec/ocaml/OutputRun.mli`
- `projects/bzip2/trial/difffuzz/unRLE_obuf_to_output_FAST.c`
- `projects/bzip2/trial/difffuzz/unRLE_obuf_to_output_FAST.ml`
- `projects/bzip2/trial/difffuzz/ffi/Bzip2/DiffFuzz/unRLE_obuf_to_output_FAST.lean`
