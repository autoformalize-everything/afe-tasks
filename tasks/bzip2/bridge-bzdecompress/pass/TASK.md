# `BZ2_bzDecompress`, part: one pass of the loop

`BZ2_bzDecompress` is `bzlib.c:808-858`; its Oracle is `Bzip2.Oracle.Stream.Decompress.loop` and `stepAt`
(`oracle/Bzip2/Oracle/Stream/Decompress.lean`). Read `bridge/results/BZ2_bzDecompress.toml` first: it lists what
`fn/BZ2_bzDecompress/` already proves (`Stack`, `Proof`, `Crc`, `Suspended`, `Renew`). Use it; do not prove it again.

## What to prove (`fn/BZ2_bzDecompress/Pass.lean`; more `Pass*.lean` files as you need)

One pass of `while (True)` (`bzlib.c:817-853`) on the lifted blocks, from the loop's first block, where `between`'s relation holds for an Oracle state `s`.
The callees are used through their `Spec`s, and `verbosity < 2` is an allowed precondition. `Crc.lean` has the three CRC pieces.

1. **The output call** (`bzlib.c:819-824`): the branch on `smallDecompress`, the call, and its three outcomes: corrupt, more to write, block finished.
2. **The parser's call** (`bzlib.c:841-851`): its results `needInput`, `block`, `streamEnd` and the errors. The C goes on when `s->state` is
   `BZ_X_OUTPUT`, and returns otherwise.
3. **The pass:** it either returns, with the status, memory and output that one unfolding of `Decompress.loop` gives, or comes back to the first block with
   the relation for the state on which that unfolding calls `loop` again. State it as one theorem over both, for the induction in the last task.
4. After an error the other fields need not match the Oracle: give what `ClosePre` needs, and the frame.

Take the bound on `currBlockNo` that `BZ2_decompress` requires as a hypothesis on the pass. The part `count` discharges it.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `BZ2_decompress` and `BZ2_bzDecompress`.
- Everything above is proved, for all inputs. A finished item can go in first as partial work; one more lemma towards an item is
  not a reason to stop.
- `results/BZ2_bzDecompress.toml` is not changed: the last task writes it. Say in the summary which theorems the next part should use.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/BZ2_bzDecompress/Pass*.lean`
- `projects/bzip2/bridge/fn/BZ2_bzDecompress/Between*.lean`
- `projects/bzip2/bridge/fn/BZ2_bzDecompress/Crc.lean`
