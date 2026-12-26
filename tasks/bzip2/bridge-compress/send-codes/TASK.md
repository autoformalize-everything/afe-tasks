# `sendMTFValues`, part: selectors and codes

The interface is `fn/sendMTFValues/State.lean`: read its header first and do not change it. If it is
wrong or too weak here, report `spec_broken` with the exact goal that fails.

## What to prove (`fn/sendMTFValues/Codes.lean`; more `Codes*.lean` files as you need)

The section from `Chosen` to `Coded` (`compress.c:455-492`):

- the two `AssertH` checks on the counts hold;
- the move-to-front of the selectors, against what `Compress.Stream.writeSelectors` writes for each;
- the shortest and longest length of each table, the checks 3004 and 3005, and `BZ2_hbAssignCodes` through
  its `Spec`: `code` then holds the Oracle's codes for every symbol.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `sendMTFValues`.
- Everything above is proved, for all inputs it names. Finished pieces can go in first as partial work.

Do not change any `Lifted.lean` or any results record.

## Files

This task may add and change only:

- `projects/bzip2/bridge/fn/sendMTFValues/Codes*.lean`
