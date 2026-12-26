# `BZ2_decompress`, part: the block arrays it leaves can be freed

`BZ2_bzBuffToBuffDecompress` is on hold for this. After a call, errors included,
`BZ2_bzDecompressEnd` frees `s->tt`, `s->ll16` and `s->ll4` (`bzlib.c:870-874`), and `free` is
undefined on anything but the base of a live heap object (`Libc.free`,
`Bzip2/Bridge/Link.lean`). `BZ2_decompress`'s `CallPost` (`fn/BZ2_decompress/RunCall.lean`) does not
give that: of a new block array it says only `Placed` (`State.lean`), and after an error `Failed` gives
the pointer and nothing of the object. An error after the arrays are allocated is reachable: the
bytes `42 5a 68 31 00` return -4 with `tt` allocated.

## What to prove

1. **`BZ2_decompress`.** Its `Spec` says of each block array present after the call (`hasTt`, `hasLl16`,
   `hasLl4`), on every return, errors and a failed second allocation included:
   - the array is a region of a live, writable object of the memory left, and that object meets what
     the caller's allocator says of the objects it returns;
   - `ll16` and `ll4`, when both are present, share no byte.

   This holds for arrays the call allocates and for arrays that were there before it.
2. **`BZ2_bzDecompress`.** Its `Spec` carries the same facts: from one call to the next, and in what it
   leaves for `BZ2_bzDecompressEnd` (`Closeable`, `fn/BZ2_bzDecompress/BetweenState.lean`) in every case.
3. **It is enough.** A lemma in `fn/BZ2_bzDecompress/`: when the allocator returns bases of heap objects
   (offset 0, kind `heap`) and `L.heap` is empty, each array present after a call is the base of a live
   heap object, and no two of the arrays, the `DState` and the stream are the same object.

## A design, not tried

A field of `Layout`, chosen by the caller, `owns : Nat -> Nat -> Obj -> Prop` (block, offset, object),
which must not depend on the object's bytes. `Allocates.region` also gives an object that meets it.
`Preserves` already keeps `live`, `writable`, `kind`, size and address, so the frames should carry it.
Another design is fine if it gives the three points above.

An allocator with an arena must stay covered: `owns := fun _ _ _ => True` asks nothing new of it. With
that choice the new `Spec`s must be no weaker than today's and ask no more. A new assumption about the
arrays that exist before a call is allowed only in this form, where the call before it proves it.

The draft pull request of `bzip2/verify/bridge/BZ2_bzBuffToBuffDecompress` has the consumer: `Held` in
its `Teardown.lean` and `header_call` in its `Heap.lean`. Read them; that task adapts them, not this one.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `BZ2_decompress` and `BZ2_bzDecompress`, neither at a
  lower level than before.
- The three points are proved, and both results records say in words what is new.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/BZ2_decompress/*`
- `projects/bzip2/bridge/results/BZ2_decompress.toml`
- `projects/bzip2/bridge/fn/BZ2_bzDecompress/*`
- `projects/bzip2/bridge/results/BZ2_bzDecompress.toml`

Report anything outside these files under followups.
