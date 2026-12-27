# The block sort: the objects it adds are dead when it returns

`handle_compress` is on hold for this. After `BZ2_blockSort` returns, `generateMTFValues` puts an array on the stack
(`compress.c:122`), and where a placement puts it depends on the live objects. `BZ2_blockSort`'s `Post`
(`fn/BZ2_blockSort/State.lean`) says that the caller's objects are as they were and, by `Mem.Same`, that no new stack object is live. It
does not rule out a new live object of another kind. Neither does `Left` of `fallbackSort` (`fn/fallbackSort/Proof.lean`).

The fact is true: the sorts allocate nothing but their `alloca`s, which are dead on return, and call nothing outside the library
when they print nothing.

## What to prove

1. **`fallbackSort`.** `Left`, and so its `Spec`, has: every object of the memory left that was not in the caller's is dead, i.e. for
   `b` with `m.size <= b` and `m'[b]? = some o`, `o.live = false`.
2. **`BZ2_blockSort`.** `Post`, and so its `Spec`, has the same, on every path. `mainSort`'s and `fallbackQSort3`'s `Spec`s give what
   you need of them: check this first.
3. Both are new conclusions of the existing theorems. No hypothesis is added, no conclusion weakened, and no level drops.

`Grown.lean` in the draft pull request of `bzip2/verify/bridge/handle_compress` has the consumer: `SortDead` and `SortCall.grown`. Read it;
that task adapts it, not this one. Change `fn/mainSort/` and `fn/BZ2_compressBlock/` only where the build needs it, since that draft
changes `fn/BZ2_compressBlock/` too.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `fallbackSort`, `mainSort`, `BZ2_blockSort` and `BZ2_compressBlock`, none at a lower
  level than before.
- The records of `fallbackSort` and `BZ2_blockSort` say in words what is new.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/BZ2_blockSort/*`
- `projects/bzip2/bridge/results/BZ2_blockSort.toml`
- `projects/bzip2/bridge/fn/fallbackSort/*`
- `projects/bzip2/bridge/results/fallbackSort.toml`
- `projects/bzip2/bridge/fn/mainSort/*`
- `projects/bzip2/bridge/results/mainSort.toml`
- `projects/bzip2/bridge/fn/BZ2_compressBlock/*`
- `projects/bzip2/bridge/results/BZ2_compressBlock.toml`

Report anything outside these files under followups.
