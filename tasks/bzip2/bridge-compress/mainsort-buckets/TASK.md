# `mainSort`, part: the main loop

The interface is `fn/mainSort/State.lean`: read its header first and do not change it. If it is wrong or
too weak here, report `spec_broken` with the exact goal that fails.

## What to prove (`fn/mainSort/Buckets.lean`; more `Buckets*.lean` files as you need)

One trip of the main loop of `mainSort` (`blocksort.c:868-1005`), from `LoopAt i` to `LoopAt (i + 1)`, and then all 256:

1. sorting the unsorted small buckets, `mainQSort3` through its `Spec`, with the early return when the
   budget goes below 0 (the Oracle returns `none`; `ptr` is then only partly sorted);
2. the two scans that place the buckets `[t, ss]`, with `copyEnd` signed;
3. the quadrant values, in the 34 extra entries too, which trip 255 skips.

The checks 1002, 1006 and 1007 hold. 1007 needs the sortedness facts in
`proofs/Bzip2/Proofs/Compress/MainSort/`: use those theorems, do not prove them again.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `mainSort`.
- Everything above is proved, for all inputs it names. Finished pieces can go in first as partial work.

Do not change any `Lifted.lean` or any results record.

## Files

This task may add and change only:

- `projects/bzip2/bridge/fn/mainSort/Buckets*.lean`
