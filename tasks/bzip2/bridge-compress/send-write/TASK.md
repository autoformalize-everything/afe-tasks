# `sendMTFValues`, part: writing the bits

The interface is `fn/sendMTFValues/State.lean`: read its header first and do not change it. If it is
wrong or too weak here, report `spec_broken` with the exact goal that fails.

## What to prove (`fn/sendMTFValues/Write.lean`; more `Write*.lean` files as you need)

The section from `Coded` to the return (`compress.c:494-598`). Each piece writes the bits of its
Oracle function, with every `bsW` through its `Spec`:

- the map (`Compress.Stream.writeMap`), the selectors (`writeSelectors`), the code lengths
  (`writeLengths`) and the symbols (`writeSymbols`), whose fast track (50 calls at once) and slow
  version must write the same bits;
- the checks 3006 and 3007 hold.

The bytes in `zbits` and the bit buffer must come out exactly, not only as one bit sequence: how many
whole bytes have left the buffer depends on the last call of `bsW`
(`oracle/Bzip2/Oracle/Stream/Compress/Block.lean`, header).

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `sendMTFValues`.
- Everything above is proved, for all inputs it names. Finished pieces can go in first as partial work.

Do not change any `Lifted.lean` or any results record.

## Files

This task may add and change only:

- `projects/bzip2/bridge/fn/sendMTFValues/Write*.lean`
