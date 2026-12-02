# Oracle: the stream VM in Lean

`projects/bzip2/fuzz/stream_vm.c` runs a byte-coded program against libbz2's streaming API and
prints one fingerprint line per step (`AFE_VM_TRACE=1`). Write the same VM in Lean,
`Bzip2.Oracle.StreamVM.trace : ByteArray → Array String`, over the resumable compressor and
decompressor (`Bzip2.Oracle.Stream.Compress`, `Bzip2.Oracle.Stream.Decompress`), so that for
every program on which the C VM's self-checks pass, the two print the same lines. Task
`bzip2/fuzz/stream-vm-diff` will then compare them on every fuzz input.

`projects/bzip2/fuzz/VM_FORMAT.md` is the contract: the wire format and decoder, the twelve
operations and their operands, the state and its capacities, the fingerprint lines (including
`skip:` and `quirk:` tokens), and the ending steps numbered 256. Where it is silent,
`stream_vm.c` decides; if the two disagree, say so in your result's `debug` rather than pick.
The VM's checks (`AFE-FUZZ`) are not part of the model: `trace` only prints.

Things to get right: the size classes and clamping; `flip` leaving alone the stream `c` is
still writing; the one-shot reference is not printed, but `d_init`'s lines are; `d0`/`d1` print
one value while they agree and both otherwise; the CRC in the lines is CRC-32 (IEEE, reflected,
`0xFFFFFFFF` in and out), not bzip2's block CRC; `oom` arms the lane's `Alloc.failIn`, and
that count belongs to the lane: it carries across `c_end`/`d_end` and the next Init (the `oom`
seed's trace depends on it), so do not reset it there; `skip:after-error` follows
`Status.stopsDecompress`, not `Status.isError`.

An earlier attempt stopped because `checks/oracle/stream-vm.lean` did not parse (doc comments
before `#guard`). afe-oss #44 fixed the check, so the check is now as described. If you continue
that attempt's pull request (#42), rebase it on master first.

## Done when

- `projects/bzip2/tools/check-task.sh oracle/stream-vm` passes: seven seeds' traces, generated
  from the C VM.
- Unit tests (`tests/Bzip2/Test/StreamVM*.lean`) cover the decoder (sizes, slices, a program cut
  off mid-operation, an unknown operation, the header and legacy inputs) and each skip token.
- For every seed in `projects/bzip2/fuzz/corpus/stream_vm-seed/`, the compiled `trace` equals
  the C VM's lines. Report how you checked the large ones (the check runs only seven).

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/oracle/Bzip2/Oracle/StreamVM.lean`
- `projects/bzip2/oracle/Bzip2/Oracle/StreamVM/*`
- `projects/bzip2/tests/Bzip2/Test/StreamVM*.lean`

## Ground rules

Read "The Lean formalization" in `projects/bzip2/README.md` and all of `projects/bzip2/STYLE.md`
first; reviewers hold the change to exactly those rules and this task. Behaviour is the vendored
bzip2's: the C sources in `projects/bzip2/upstream` (commit f5dfc96: 1.0.8 plus later fixes), documented in
`projects/bzip2/docs/surface-area.md`. Cite them as `file.c:LINE` or `file.c:FROM-TO`, and read
the lines before you cite them. Build C code out of tree.

Change only the files listed under "Files" above: add your own modules, import what you need
directly, and leave everything else alone, in particular `projects/bzip2/upstream`, `projects/bzip2/tools/`,
`projects/bzip2/checks/` and the root modules. Unit tests are `#guard`s in the test module named
there.

`projects/bzip2/tools/verify.sh` must pass; it runs named stages (`packages sources build style axioms lint test`),
and after a failure you can rerun one: `projects/bzip2/tools/verify.sh style`. Quote its `verify: ...` lines in your
result's summary.
