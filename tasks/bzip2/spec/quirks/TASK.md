# Spec: the decoder's leniencies as switches

`Bzip2.Spec.Format.decode` describes what `bzip2 -d` accepts, which is more than the format.
`Bzip2.Spec.Quirks` (`spec/Bzip2/Spec/Quirks.lean`, do not change it) makes each leniency a
Bool field, `docs/DEVIATIONS.md` documents each one, and `Quirks.upstream`/`Quirks.strict`
turn them all on/off. Make the decoder take a `Quirks`. With a field off it rejects what that
leniency lets through, and with `Quirks.upstream` it is the decoder it is today.

`projects/bzip2/checks/spec/quirks.lean` fixes the interface and holds one witness per field.
Each witness is a stream libbz2 and `bzip2 -d` accept, and it must be rejected with only its own
field off: `.data`, except `.magic` for trailing garbage.

How (this shape keeps `bzip2/proofs/quirks` provable):

- `decode`, `Decodes` and `ValidCompression` take `(q : Quirks := .upstream)` as their last
  argument, so every statement written without it keeps its meaning. The parsers on the way
  down (`readSelectors`, `readTables`, `readBlock`, `discardPadding`, `readBlocks`,
  `readStream`, `decodeAll`) take `q` explicitly: a default cannot work for a `Parser`.
- Each strict rule is one added `require (rule || q.field)`, and nothing else in the parse
  changes: strict mode only rejects more. The places:
  - the selector count `≤ 18002`, right after the count is read;
  - each table's Kraft sum (`Huffman.Complete` is "= 1"), after that table's lengths;
    below 1 is `allowIncompleteHuffman`, above 1 is `allowOversubscribedHuffman`;
  - every RLE1 count byte `≤ 251`, on the block's RLE1 bytes (after derandomising) before
    they are decoded. A count byte is the one read right after four equal bytes
    (`Rle1.decStep`);
  - the padding bits all zero, in `discardPadding`;
  - `decodeAll` succeeds on a magic error after a complete stream only if
    `q.allowTrailingGarbage`.
- Say in `Format`'s module doc that it takes the quirks, and point to `docs/DEVIATIONS.md`.
  The witnesses' C behaviour is in `checks/spec/quirks.lean`; the ledger's citations are
  already checked.

This breaks existing proofs, and repairing them is part of this task: `verify.sh` must pass.
A prototype built this way first fails in `Proofs/Decompress/Header.lean`,
`Proofs/Compress/Selectors.lean` and `Proofs/Compress/Lengths.lean`, and the files after them
did not build. Expect call sites that need `.upstream`, and lemmas that restate a parser's body
(`readBlock_eq`, `readStream_eq`, `readBlocks`'s unfolding). Those now contain the new
`require`s, which are `require true` under `Quirks.upstream`. The `@[simp]` lemmas
`Quirks.upstream_*` in `Quirks.lean` reduce the fields. Keep every theorem's statement: the
other checks pin them (`checks/proofs/compress.lean`, `checks/proofs/decompress.lean` and
the rest). Prove the upstream `require`s away, and do not restate theorems to take `q`. Do not
change the oracle.

## Done when

- `projects/bzip2/tools/check-task.sh spec/quirks` passes.
- The checks of the finished tasks still pass:
  `for t in spec/format proofs/compress proofs/decompress; do projects/bzip2/tools/check-task.sh $t; done`.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/spec/Bzip2/Spec/Format.lean`
- `projects/bzip2/spec/Bzip2/Spec/Format/*`
- `projects/bzip2/proofs/Bzip2/Proofs/Compress.lean`
- `projects/bzip2/proofs/Bzip2/Proofs/Compress/*`
- `projects/bzip2/proofs/Bzip2/Proofs/Decompress.lean`
- `projects/bzip2/proofs/Bzip2/Proofs/Decompress/*`
- `projects/bzip2/tests/Bzip2/Test/Quirks*.lean`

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
