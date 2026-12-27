# `BZ2_decompress`: a condition on `malloc` that a real `malloc` can meet

`BZ2_bzRead` is on hold for this, and `BZ2_bzBuffToBuffDecompress`'s theorem has the same defect. `BZ2_decompress`'s `Spec` asks that
its allocations behave as the caller's allocator promises in every memory that has the local `pos` (`decompress.c:310`) at **any** address
(`CallEnv.alloc`, `fn/BZ2_decompress/RunCall.lean`). `HeaderCall.alloc` (`fn/BZ2_bzDecompress/PassParser.lean`) copies it. With `pos` at the
top of the address space, or at the address it is about to choose, no usual `malloc` succeeds. So when the model says that an
allocation succeeds, the condition cannot be met.

`fn/BZ2_bzRead/DefaultMalloc.lean`, on the draft branch of `bzip2/verify/bridge/BZ2_bzRead`, proves this
(`no_reading_above`, `no_reading_blind`).

## What to prove

1. **`BZ2_decompress` and `BZ2_bzDecompress`.** `CallEnv.alloc`, `CallEnv.goEnv` and `HeaderCall.alloc` ask for the memories with `pos` at
   `E.stackPlace m 6` only, the address `alloca` gives it, where `m` is the memory before `pos`. The proof uses it nowhere else. This
   weakens a hypothesis. No conclusion changes.
2. **`BZ2_bzBuffToBuffDecompress`.** `header_call` (`Heap.lean`) follows. `Heap.malloc` has the same defect one level down, and needs its own
   change: it asks `malloc` to succeed in every memory that `Later` describes, and `Later` says nothing of where the objects that are new
   since `m0` lie, so one of them may be at the top of the address space. Make `Later` say it: for example, that each new object is where
   `E.stackPlace` or `malloc` put it when it was made, or that it ends below a bound that both placements keep. Not tried.
3. **It can be met.** A theorem in `fn/BZ2_bzBuffToBuffDecompress/`: with the bridge's own `malloc` and `free` (`Libc.extAt`) and the
   default placements of heap and stack objects, when every object of the caller's memory ends below a stated bound (2^61, say) and the
   model lets no allocation fail, the premises of `BZ2_bzBuffToBuffDecompress`'s theorem about the allocator hold. It must have no other
   hypothesis about the allocator. If one of those premises still fails for another reason, report it with the counterexample.

The `BZ2_bzRead` worker tried 1, and `header_call`'s part of 2, on a copy: every module built, and the default `malloc` met the new
`HeaderCall`. It did not look at `Later`.

Change `fn/BZ2_bzReadOpen/` only where the build needs it: the draft of `BZ2_bzRead` changes it too, and `fn/BZ2_bzDecompress/`
(`BetweenState.lean`, `Renew.lean`, `Carry.lean`).

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for the four functions below, none at a lower level than before.
- The three points are proved, and the records of the first three functions state the new condition in words.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/BZ2_decompress/*`
- `projects/bzip2/bridge/results/BZ2_decompress.toml`
- `projects/bzip2/bridge/fn/BZ2_bzDecompress/*`
- `projects/bzip2/bridge/results/BZ2_bzDecompress.toml`
- `projects/bzip2/bridge/fn/BZ2_bzBuffToBuffDecompress/*`
- `projects/bzip2/bridge/results/BZ2_bzBuffToBuffDecompress.toml`
- `projects/bzip2/bridge/fn/BZ2_bzReadOpen/*`
- `projects/bzip2/bridge/results/BZ2_bzReadOpen.toml`

Report anything outside these files under followups.
