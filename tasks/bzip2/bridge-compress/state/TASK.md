# The compressor's memory between calls, and room for its output

`BZ2_compressBlock`, `handle_compress`, `BZ2_bzCompress`, `BZ2_bzCompressInit` and
`BZ2_bzBuffToBuffCompress` all need one description of what the `EState` and its arrays hold. This
task writes it, in `fn/BZ2_compressBlock/State.lean` (more `State*.lean` files as you need), and shows
that it fits the specs already proved. The Oracle's state is `Bzip2.Oracle.Stream.Compress.State`
(`oracle/Bzip2/Oracle/Stream/Compress.lean`; its block closing is in `Stream/Compress/Block.lean`).
`fn/BZ2_decompress/State.lean` is the decompressor's counterpart: read it for style.

## What to define

1. **`Inv`**, well-formedness of the Oracle's state: the level in 1..9, `workFactor` in 1..250, the
   size of the block against `nblockMAX = 100000 * level - 19` (`bzlib.c:194`) plus what one
   `add_pair_to_block` can add past it, the pending run's length, `inUse`, and the bit buffer.
2. **`Rep`**, the relation between that state and memory: the stream, the `EState` at some offset of
   a live object, `arr1`, `arr2` and `ftab` in separate regions, and `BZ2_crc32Table`. `ptr`, `mtfv`
   and `block` alias `arr1` and `arr2` (`bzlib.c:198-201`); `zbits` is set at each closing
   (`compress.c:619`) and means nothing before the first. Say only what is read later: `arr1`, `ftab`
   and the tables of `sendMTFValues` are undefined between closings.
3. A variant for the two modes of `s->state` (`BZ_S_INPUT`, `BZ_S_OUTPUT`): in the second,
   `zbits[state_out_pos .. numZ)` holds the bytes still to hand out.

## What to prove

- `Rep` gives the `Hyps` of `add_pair_to_block` (when a run is pending) and, once `zbits` is set, of
  `bsW`; and it is re-established from the memory each of them leaves (`after`).
- `Rep` gives the fields `BZ2_bzCompressEnd` reads (`Layout` in `fn/BZ2_bzCompressEnd/Spec.lean`).
- `Rep` does not depend on the stream's four window fields: a caller can set a new `next_in`,
  `avail_in`, `next_out` and `avail_out`.
- **The output fits.** `zbits` starts at byte `nblock` of `arr2`, which has
  `4 * (100000 * level + 34)` bytes, and `bsW` requires room for every byte it moves. Show that all
  the bits one closing writes, with those pending before it, fit there, for every state that meets
  `Inv`. By hand: at most 17 bits for each of at most `nblock + 1` symbols, 18002 selectors of at
  most 6 bits, and the headers, map and code lengths; that leaves margin at every level. State it about the Oracle's
  writer at every prefix of the closing, so that each call of `bsW` can use it.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `BZ2_compressBlock`.
- Everything above is proved, for all inputs it names. Finished pieces can go in first as partial work.

Do not change any `Lifted.lean` or any results record.

## Files

This task may add and change only:

- `projects/bzip2/bridge/fn/BZ2_compressBlock/State*.lean`
