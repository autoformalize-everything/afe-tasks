# `BZ2_bzDecompress`, part: how often the loop runs

`BZ2_bzDecompress` is `bzlib.c:808-858`; its Oracle is `Bzip2.Oracle.Stream.Decompress.loop` and `stepAt`
(`oracle/Bzip2/Oracle/Stream/Decompress.lean`). Read `bridge/results/BZ2_bzDecompress.toml` first: it lists what
`fn/BZ2_bzDecompress/` already proves (`Stack`, `Proof`, `Crc`, `Suspended`, `Renew`). Use it; do not prove it again.

## What to prove (`fn/BZ2_bzDecompress/Count.lean`; more `Count*.lean` files as you need)

This part is about the Oracle and a counter: no memory and no lifted code. It can be done at the same time as the others.

1. **A block takes input.** `Parser.run` from a state at `blkhdr1` that ends in `.block` reads at least 80 bits. From any other state, it reads
   some number of bits that is not negative, and this happens at most once in a call.
2. **The fuel is enough.** For every state that satisfies the parser's invariant, `loop` with fuel `2 * (inEnd - start) + 4`, as `stepAt` calls it,
   never reaches its fuel-0 case. State it so that an induction over passes can use it: a measure of the state that is below the fuel at the
   start and falls on every pass that goes on.
3. **`currBlockNo` stays small.** The Oracle has no such field: on the bridge it is in `Ghost`, and each call of `BZ2_decompress` adds `bump pc s'.pc`
   (`fn/BZ2_decompress/Run.lean`), 0 or 1. Its `Spec` requires `idx s.pc <= 9 -> currBlockNo != BitVec.intMax 32`. Show that this holds before each call
   of the parser in that loop, by counting the bumps. The hypothesis is a bound on `currBlockNo` at the start of the call and on the call's input. A first
   call with any `avail_in` below `2^32` must meet it. State what `currBlockNo` is after the call too, for the next one.

`proofs/Bzip2/Proofs/StreamInvariance/` has lemmas to start from: `arm_bits` (`Resume/Call.lean`), `go_fuel` (`Resume/Run.lean`), and the unfoldings of `loop`
(`Chunks/Relation.lean`). If one of the three is false, report `spec_broken` with the counterexample.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `BZ2_decompress` and `BZ2_bzDecompress`.
- Everything above is proved, for all inputs. A finished item can go in first as partial work; one more lemma towards an item is
  not a reason to stop.
- `results/BZ2_bzDecompress.toml` is not changed: the last task writes it. Say in the summary which theorems the next part should use.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/BZ2_bzDecompress/Count*.lean`
