# The library: decompressing what was compressed returns `BZ_OK`

`roundtrip_closed` (`Bzip2/Bridge/Closed.lean`) says: if both calls return `BZ_OK`, the input comes back. This task removes the second "if", when the third
buffer has room for the input. `one_call_decodes` (`proofs/Bzip2/Proofs/Stdio/OneCall.lean`, the task before this one) is the Oracle's half.

## What to prove

In `Closed.lean`, or in a module next to it that it imports, in the namespace `Bzip2.Bridge.Closed`:

1. **`decompress_closed_ok`**: the hypotheses of `decompress_closed`, and that the specification reads the source,
   `Spec.Format.readStream .upstream (Spec.Format.bits a.input.data.toList) = .ok ((level, out), rest)` with `out.length ≤ a.room.toNat`. Then the call
   returns 0, the length word holds `out.length` and `dest` holds `out`. `decompressStream_of_readStream` (`Proofs/Stdio.lean`) leads from the specification to
   `decompressStream`. This covers every valid stream, not only libbz2's own.
2. **`roundtrip_closed_ok`**: the hypotheses of `roundtrip_closed`, and that the third buffer has room for the input:
   `a.input.size ≤ (d r).room.toNat` for every report `r` of a first call that returned `BZ_OK`. Then, if the first call returns 0, **so does the second**, the
   length word holds the input's size and the buffer holds the input. Equality of size and room is included.

No other hypothesis is new. In particular, nothing may be assumed of the memory that the first call leaves, or of what either call returns, except
that the first returns 0. `roundtrip_closed` and the other theorems keep their statements.

3. **The hypotheses are not empty**: a theorem `round_ok_premises` that the layout of `round_premises` meets the new hypothesis too, or a
   variant of that layout that meets all of them.
4. **`tests/Closed.lean`** audits the three theorems, as it does the others.
5. **`README.md`**, "Linking proofs": the round trip as it now stands. The remark that the second `BZ_OK` is a followup goes.
6. **`README.md`**, a new section `## What a caller must do`, for a C programmer, no longer than a page. Its content is fixed, the wording is free:
   - rules: no further decompress or read call after `BZ_DATA_ERROR`, `BZ_DATA_ERROR_MAGIC` or `BZ_MEM_ERROR`, with a link to
     `../docs/upstream-bugs/stream-vm-call-after-error.md`; valid buffers, and input and output that do not overlap; a stream and its state are not changed or moved
     between calls; callbacks that allocate and free as the specs say; no null handle for `BZ2_bzread` and `BZ2_bzerror`; an open `FILE *` in the right direction;
   - not covered: verbosity 2 to 4 where the records ask for less than 2; more than about 21 GB of input to one decompression; a failing `malloc` in the two buffer
     functions; threads, and files that others change meanwhile;
   - covered, with an error code: corrupt input, parameters out of range, calls in the wrong order.

   Check each against the `preconditions` in `results/*.toml` and correct what is wrong. A reviewer asks for changes here only for a false statement or a missing item of this list.

That the first call returns `BZ_OK` whenever `dest` is large enough is not asked: it needs a bound on the size of the compressed stream. Put it under followups.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/Bzip2/Bridge/Closed.lean`
- `projects/bzip2/bridge/Bzip2/Bridge/Closed/*`
- `projects/bzip2/bridge/fn/BZ2_bzBuffToBuffDecompress/OracleSpec.lean`
- `projects/bzip2/bridge/tests/Closed.lean`
- `projects/bzip2/bridge/README.md`

Report anything outside them under followups.
