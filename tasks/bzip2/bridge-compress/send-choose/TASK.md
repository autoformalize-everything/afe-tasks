# `sendMTFValues`, part: choosing the tables

The interface is `fn/sendMTFValues/State.lean`: read its header first and do not change it. If it is
wrong or too weak here, report `spec_broken` with the exact goal that fails.

## What to prove (`fn/sendMTFValues/Choose.lean`; more `Choose*.lean` files as you need)

The section from the entry to `Chosen` (`compress.c:266-452`), against
`Bzip2.Oracle.Compress.Huffman.choose`:

- the number of tables and the initial lengths (`compress.c:271-317`, the Oracle's `initialLens`);
- one iteration: the cost of a group, by the fast track (50 symbols at once through `len_pack`,
  `compress.c:358-386`) and by the slow version, which must give the same costs; the choice of `bt`; and the
  counts in `rfreq`, also in two versions;
- `BZ2_hbMakeCodeLengths` through its `Spec`, for each table. Its counts add up to at most `2 ^ 22`;
- the four iterations.

The packed costs are two 16-bit sums in one word: show that the low one never carries.
`proofs/Bzip2/Proofs/Huffman/Choose.lean` restates `choose` in a form that is easier to follow.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `sendMTFValues`.
- Everything above is proved, for all inputs it names. Finished pieces can go in first as partial work.

Do not change any `Lifted.lean` or any results record.

## Files

This task may add and change only:

- `projects/bzip2/bridge/fn/sendMTFValues/Choose*.lean`
