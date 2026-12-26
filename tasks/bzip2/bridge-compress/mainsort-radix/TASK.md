# `mainSort`, part: the radix sort and the running order

`mainSort` (`blocksort.c:751-1012`) is split in two at the start of its main loop. This task defines what
memory holds there and proves the first half.

## What to define (`fn/mainSort/State.lean`)

`Hyps` for a call (`ptr`, `block` with its 34 extra bytes, `quadrant`, `ftab`, `budget`; `block` and
`quadrant` are two places in one object, `blocksort.c:1052-1054`), and **`LoopAt i`**, what memory and the
locals hold when trip `i` of the main loop begins, against the variables of
`Bzip2.Oracle.Compress.MainSort.sort?`: `ftab` without `SETMASK` is `count`, its `SETMASK` bits are
`smallDone`, then `p`, `quadrant`, `order`, `bigDone` and `budget`. The budget on entry is the Oracle's
`n * budgetPerByte workFactor`. The Oracle's `do` block needs a restatement by trips first:
`proofs/Bzip2/Proofs/Compress/MainSort/` has one to reuse. `verbosity < 4` may be assumed (`< 2` is fine).

## What to prove (`fn/mainSort/Radix.lean`)

From the entry to `LoopAt 0`: the counts with the four-way unrolled loops, the 34 extra bytes, the
running sums, the placing of the pointers, and the shell sort of the running order. `LoopAt` must also
carry what the second half needs so that every index is in bounds; check it against the loop's three steps before
you finish.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `mainSort`.
- Everything above is proved, for all inputs it names. Finished pieces can go in first as partial work.

Do not change any `Lifted.lean` or any results record.

## Files

This task may add and change only:

- `projects/bzip2/bridge/fn/mainSort/State*.lean`
- `projects/bzip2/bridge/fn/mainSort/Radix*.lean`
