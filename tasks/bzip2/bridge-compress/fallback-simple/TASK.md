# `fallbackSimpleSort` at L2: the exact words it leaves

`BZ2_blockSort` is on hold because the fallback sort's contracts say only that the words of `fmap` stay
below `nblock`, not which words they are. This is the first of three tasks that fix it.

## What to prove

`fallbackSimpleSort` (`blocksort.c:30-59`) leaves in `fmap` exactly what
`Bzip2.Oracle.Compress.FallbackSort.simpleSort` returns
(`oracle/Bzip2/Oracle/Compress/FallbackSort.lean`). It is `private`: reach it with `open private`, as `fn/mainSimpleSort/Spec.lean` does for the main sort.

- For every range the `Spec` covers today, the empty one (`hi = lo - 1`) included, where `fmap` is
  unchanged. The Oracle takes `lo` and `hi` as `Nat`, so `lo = 0`, `hi = -1` needs its own statement.
- The words of `fmap[lo..hi]` and of `eclass` are the Oracle's arrays. No other byte changes.
- `Spec` says so, and `entry_spec` proves it of the lifted `entry`.

`simpleSort_eq` and `simpleSort_spec` (`proofs/Bzip2/Proofs/Compress/Fallback/Insertion.lean`) give the
Oracle's loops and that the result is a sorted permutation. `Loops.lean` has one lemma per C loop, which
now has to carry the exact words. `fn/mainSimpleSort/` did the same for the main sort.

The new `Spec` keeps everything the old one says and adds no hypothesis: quantify over the arrays that
the memory holds, instead of asking the caller for more. `Win` and `Out` stay for the proofs that use
them. If a proof in the other listed directories breaks because the `Spec` changed, repair it there and change
nothing else in it.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `fallbackSimpleSort`, `fallbackQSort3`, `fallbackSort`
  and `mainSort`.
- `results/fallbackSimpleSort.toml` records L2 or higher, with the Oracle function, every precondition,
  and what stops the next level.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/fallbackSimpleSort/*`
- `projects/bzip2/bridge/results/fallbackSimpleSort.toml`
- `projects/bzip2/bridge/fn/fallbackQSort3/*`
- `projects/bzip2/bridge/results/fallbackQSort3.toml`
- `projects/bzip2/bridge/fn/fallbackSort/*`
- `projects/bzip2/bridge/results/fallbackSort.toml`
- `projects/bzip2/bridge/fn/mainSort/Caller.lean`

Report anything outside these files under followups.
