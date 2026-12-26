# `fallbackSort` at L2 or higher: the order, and the block put back

The last of three tasks that let `BZ2_blockSort` go on.

## What to prove

For a block `w` in the first `nblock` bytes of `eclass`, `fallbackSort` (`blocksort.c:211-329`) leaves:

1. **The order:** `fmap[0 .. nblock - 1]` is `Bzip2.Oracle.Compress.FallbackSort.sort w`.
2. **The block:** the first `nblock` bytes of `eclass` are `w` again (`blocksort.c:322-327`).
   `BZ2_blockSort`'s callers read the block there.

`Spec` says both, and `entry_spec` proves them of the lifted `entry`. What `Left` says today stays.

The pieces: `run_radix` already gives `fmap` after the first pass. The bits of `bhtab` are the Oracle's
`heads`: the C sets them in place while it scans and the Oracle writes a new array, which agrees because
the scan only looks past the bucket it has just finished. `fallbackQSort3` comes in through its `Spec`,
which now gives its exact words. `sort_eq` and `fallbackSortSorts`
(`proofs/Bzip2/Proofs/Compress/Fallback/Sort.lean`) give the Oracle's loops and that the result is a
permutation that sorts the rotations; use them, do not prove them again. If they chain to
`Bzip2.Spec` as `fn/mainSort/`'s L4 theorem does, add the same for this function.

Each finished piece is a good `partial`: the rounds, the scans, the rebuilding of the block.

The new `Spec` keeps everything the old one says and adds no hypothesis: quantify over the arrays that
the memory holds, instead of asking the caller for more. `Win` and `Out` stay for the proofs that use
them. If a proof in the other listed directories breaks because the `Spec` changed, repair it there and change
nothing else in it. You may also strengthen the `Spec`s of the two callees if they lack something.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `fallbackSimpleSort`, `fallbackQSort3`, `fallbackSort`
  and `mainSort`.
- `results/fallbackSort.toml` records L2 or higher, with the Oracle function, every precondition, and what
  stops the next level.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/fallbackSort/*`
- `projects/bzip2/bridge/results/fallbackSort.toml`
- `projects/bzip2/bridge/fn/fallbackQSort3/*`
- `projects/bzip2/bridge/results/fallbackQSort3.toml`
- `projects/bzip2/bridge/fn/fallbackSimpleSort/*`
- `projects/bzip2/bridge/results/fallbackSimpleSort.toml`
- `projects/bzip2/bridge/fn/mainSort/Caller.lean`

Report anything outside these files under followups.
