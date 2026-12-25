# `BZ2_decompress`, part: small mode's links decode to the same bytes

This part is about the Oracle's definitions and the C's algorithm only: no lifted code, no memory.

In fast mode, `BZ2_decompress` puts the links of the inverse transform in `tt`
(`decompress.c:565-572`), and the Oracle does the same (`links`,
`projects/bzip2/oracle/Bzip2/Oracle/Decompress/Block.lean:83`). In small mode it builds the links `T`
the other way round, reverses the ones on `origPtr`'s cycle in place (`decompress.c:532-551`), starts at
`origPtr` itself, and gets each byte from `cftab` with `BZ2_indexIntoF` (`BZ_GET_SMALL`,
`bzlib_private.h:475-479`). The Oracle has one `tt` for both modes. So the proof of
`unRLE_obuf_to_output_SMALL` holds for an `Output.State` whose `tt` has small mode's links (`LL`,
`fn/unRLE_obuf_to_output_SMALL/Layout.lean:299`), and nothing yet says that this state gives the
Oracle's output.

## What to prove (`fn/BZ2_decompress/SmallWalk.lean`; more `SmallWalk*.lean` files as you need)

For a block's bytes, the counts `cftab` accepts, and `origPtr < nblock`:

1. A definition of the links as small mode computes them, step by step as the C does, and
   `smallState`: the `Output.State` with those links, each entry's byte being its `cftab` bucket, and
   the walk after its first step (`decompress.c:553-561`).
2. The reversal loop ends, after at most `nblock` steps. The links are a permutation, so the walk from
   `origPtr` returns to it. The permutation may have several cycles (a malformed block): the others
   stay unreversed and are never reached. Do not assume a single cycle.
3. The facts `LL` asks of its `tt`: every link is below `nblock`, and every entry is in its byte's bucket.
4. `Output.run` on `smallState` and on the state `Parser.finishBlock` returns give the same bytes, the
   same verdict on corruption, and states that are again related, for any room in the output and any
   number of calls, with and without randomisation.

If 4 is false for some malformed block, that is a finding: report `spec_broken` with the block, and
check the C library in both modes on it.

## Done when

- `projects/bzip2/bridge/check-task.sh BZ2_decompress` passes.
- 1 to 4 are proved, and the file's header says how a caller uses them.

Do not change `results/BZ2_decompress.toml`.
