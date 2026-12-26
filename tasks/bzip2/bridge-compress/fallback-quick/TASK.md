# `fallbackQSort3` at L2 or L3: the exact words it leaves

The second of three tasks that let `BZ2_blockSort` go on. Its proof needs the exact order, not only a
sorted permutation: on a block with equal rotations `s->origPtr` depends on how ties fall.

## What to prove

`fallbackQSort3` (`blocksort.c:92-180`) leaves in `fmap` exactly what
`Bzip2.Oracle.Compress.FallbackSort.quickSort` returns. It is `private`: reach it with `open private`, as `fn/mainSimpleSort/Spec.lean` does for the main sort.

- The callee `fallbackSimpleSort` comes in through its `Spec`, which now gives its exact words.
- The partition carries the words of `fmap` as the Oracle's array, through `scanLo`, `scanHi`, `part`,
  `vswap1` and `vswap2` (`Part.lean`).
- The C pushes empty ranges and the Oracle does not (`blocksort.c:169-178`), so the C's stack is the
  Oracle's with empty entries between. Popping one changes neither `fmap` nor `r`.
- `Spec` says so, and that the new words are a permutation of the old ones; `entry_spec` proves it of the
  lifted `entry`.

`quick_eq` and `quickSort_spec` (`proofs/Bzip2/Proofs/Compress/Fallback/Quick.lean`) give the Oracle's
loop and that the result is a sorted permutation. `fn/mainQSort3/` did the same for the main sort.

The new `Spec` keeps everything the old one says and adds no hypothesis: quantify over the arrays that
the memory holds, instead of asking the caller for more. `Win` and `Out` stay for the proofs that use
them. If a proof in the other listed directories breaks because the `Spec` changed, repair it there and change
nothing else in it. You may also strengthen `fallbackSimpleSort`'s `Spec` if it lacks something.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `fallbackSimpleSort`, `fallbackQSort3`, `fallbackSort`
  and `mainSort`.
- `results/fallbackQSort3.toml` records L2 or higher, with the Oracle function, every precondition, and
  what stops the next level.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/fallbackQSort3/*`
- `projects/bzip2/bridge/results/fallbackQSort3.toml`
- `projects/bzip2/bridge/fn/fallbackSimpleSort/*`
- `projects/bzip2/bridge/results/fallbackSimpleSort.toml`
- `projects/bzip2/bridge/fn/fallbackSort/*`
- `projects/bzip2/bridge/results/fallbackSort.toml`
- `projects/bzip2/bridge/fn/mainSort/Caller.lean`

Report anything outside these files under followups.
