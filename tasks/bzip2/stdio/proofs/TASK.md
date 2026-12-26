# Proofs: a file written through the stdio layer reads back

The bridge track proves each C function of the stdio layer against `Bzip2.Oracle.Stdio`. What a user of the library wants is a
statement about a whole sequence of calls. Prove it here, about the Oracle, in `proofs/Bzip2/Proofs/Stdio.lean`.

1. **Reading.** Open a file with no read failure and read with any positive sizes until `BZ_STREAM_END`: the bytes
   delivered are what the specification's one-stream reader (`Bzip2.Spec.Format.readStream`) gives for the file's bytes, and
   `readGetUnused` with the rest of the file is exactly what follows the stream.
2. **Writing.** Open for writing, write any chunks, and close, with no failure in the script: the close returns `BZ_OK`, and the
   specification reads the bytes in the file back to the chunks in order.
3. **Failures are not silent when writing:** if every `write`, and then `writeClose64` with `abandon` 0, returns `BZ_OK`, then the
   file accepted every byte of that stream. If this is false, the counterexample is the result: prove it, and report it under followups.
4. **Both together:** what 2 writes, 1 reads.

`decompress_chunks` and `compress_roundtrip` (`proofs/Bzip2/Proofs/StreamInvariance.lean`) carry the streaming part, and
`proofs/Bzip2/Proofs/Decompress/Stream.lean` the step to the specification. The new work is the 5000-byte buffer.

Partial work is welcome if it adds a proved theorem. An attempt that adds none reports `failure` and commits nothing. A theorem that is
false of the Oracle, other than 3, is `spec_broken` with the counterexample.

## Done when

- All four are proved, and `projects/bzip2/tools/verify.sh` passes.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/proofs/Bzip2/Proofs/Stdio.lean`
- `projects/bzip2/proofs/Bzip2/Proofs/Stdio/*`

## Rules

Read "The Lean formalization" in `projects/bzip2/README.md` and all of `projects/bzip2/STYLE.md` first. The C in
`projects/bzip2/upstream/` decides every detail; cite it as `file.c:LINE` after reading the lines.
