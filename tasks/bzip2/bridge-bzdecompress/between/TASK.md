# `BZ2_bzDecompress`, part: the memory between two calls

`BZ2_bzDecompress` is `bzlib.c:808-858`; its Oracle is `Bzip2.Oracle.Stream.Decompress.loop` and `stepAt`
(`oracle/Bzip2/Oracle/Stream/Decompress.lean`). Read `bridge/results/BZ2_bzDecompress.toml` first: it lists what
`fn/BZ2_bzDecompress/` already proves (`Stack`, `Proof`, `Crc`, `Suspended`, `Renew`). Use it; do not prove it again.

## What to prove (`fn/BZ2_bzDecompress/Between.lean`; more `Between*.lean` files as you need)

One relation, **`Handle L g s m`** (the name is a suggestion), between memory and the Oracle's `State` between two calls, for the stages parsing,
output and idle.

1. **Parsing** is nearly done: `CallPost.needInput_renew` (`Renew.lean`) covers every `needInput` result, header calls that allocate included.
   State it as the relation's parsing case.
2. **The output stage.** The `Hyps` of `unRLE_obuf_to_output_FAST` and `_SMALL` for the output state, for any new output window, beside what the
   parser needs to go on at `blkhdr1`. The output functions write `DState` bytes that `Held` counts as the decompressor's (the output state,
   and `calculatedBlockCRC` at byte 3184), so split `Held`: what they write, and the rest, which their `after` keeps.
3. **Moving between stages:** from `BZ2_decompress`'s `block` result to the output stage; from the output stage, after any output call that
   is not corrupt, to itself; and from a finished block with its CRC written (`Crc.lean`) to the parser's `Rep` at `blkhdr1`.
4. **A new call:** the relation survives the caller setting `next_in`, `avail_in`, `next_out` and `avail_out`, and any frame that writes none of
   the decompressor's bytes. It holds after `BZ2_bzDecompressInit` (`between_initialized`).
5. **It gives what `BZ2_bzDecompressEnd` reads** (`ClosePre`, `fn/BZ2_bzDecompressEnd/Spec.lean`), and so does `BZ2_decompress`'s `Failed`.

`BZ2_decompress` stays at L3 with its record kept true: do not weaken a conclusion or add a hypothesis there.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `BZ2_decompress` and `BZ2_bzDecompress`.
- Everything above is proved, for all inputs. A finished item can go in first as partial work; one more lemma towards an item is
  not a reason to stop.
- `results/BZ2_bzDecompress.toml` is not changed: the last task writes it. Say in the summary which theorems the next part should use.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/BZ2_bzDecompress/Between*.lean`
- `projects/bzip2/bridge/fn/BZ2_bzDecompress/Renew.lean`
- `projects/bzip2/bridge/fn/BZ2_bzDecompress/Suspended.lean`
- `projects/bzip2/bridge/fn/BZ2_decompress/*`
- `projects/bzip2/bridge/results/BZ2_decompress.toml`
