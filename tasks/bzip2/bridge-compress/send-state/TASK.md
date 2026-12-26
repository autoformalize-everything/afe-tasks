# `sendMTFValues`, part: its sections and the memory between them

`sendMTFValues` (`compress.c:239-598`) is 8,700 lines of lifted Lean, too much for one task. This task
cuts it at four points and says what memory holds at each, so that the parts `send-choose`,
`send-codes` and `send-write` can be proved separately and the task `verify/bridge/sendMTFValues` can join
them. Put it in `fn/sendMTFValues/State.lean` (more `State*.lean` files as you need).

## What to define

1. **The cuts**: the entry; `compress.c:455` (after the four iterations); `compress.c:494` (codes
   assigned); the return. Give each its lifted block and the values live there, and a table from source
   lines to blocks for all sections.
2. **`Hyps`**, what a call needs: the fields of the `EState` it reads (`nMTF`, `nInUse`, `mtfFreq`,
   `inUse`, `mtfv`, the bit writer), the arrays it writes (`len`, `code`, `rfreq`, `len_pack`,
   `selector`, `selectorMtf`), and the facts it relies on. `mtfFreq` holds the counts of `mtfv`, which the
   Oracle recounts (`Compress.Huffman.choose`). `1 <= nMTF <= 900001`, and every symbol is below
   `nInUse + 2`. State them so that `generateMTFValues` can supply them.
3. **`Chosen`** at the first cut: `len` and `selector` are those of `choose mtfv (nInUse + 2)`, and
   `nGroups` and `nSelectors` its sizes. **`Coded`** at the second: also `code` and `selectorMtf`.
4. **Room**: the hypothesis that everything written fits in `zbits`, in the form `bsW`'s `Hyps` needs
   at each call.
5. **`Sect`**, the shape of a section's theorem: from one cut to the next, a bound on the blocks used
   that depends only on constants, and what is unchanged.

`verbosity < 2` may be assumed; it skips every `fprintf`. The bounds of the seven `AssertH` checks
follow from `Hyps`; `proofs/Bzip2/Proofs/Compress/Selectors.lean` and `proofs/Bzip2/Proofs/Huffman/Tables.lean` have the
facts about `choose`.

## What to prove

- The entry block, with its stack objects, reaches the first section.
- One loop of each section, to show that the definitions work: the initial fill of `len`
  (`compress.c:267-269`), one trip of the slow cost loop (`compress.c:389-392`), one trip of the
  `selectorMtf` loop (`compress.c:465-477`), and the 16 bits of the map's first loop
  (`compress.c:504-505`), which calls `bsW` through its `Spec`.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `sendMTFValues`.
- Everything above is proved, for all inputs it names. Finished pieces can go in first as partial work.

Do not change any `Lifted.lean` or any results record.

## Files

This task may add and change only:

- `projects/bzip2/bridge/fn/sendMTFValues/State*.lean`
