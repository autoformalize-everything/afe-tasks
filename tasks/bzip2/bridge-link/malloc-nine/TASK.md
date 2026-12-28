# `BZ2_bzBuffToBuffCompress`: the default `malloc` meets the theorem's assumptions

`BZ2_bzBuffToBuffCompress_refines` assumes `Heap E m` and `Fits E m` (`fn/BZ2_bzBuffToBuffCompress/Heap.lean`,
`Spec.lean`). Nothing shows that the bridge's own `malloc` meets them. For the decompressor this is proved: `heap_default`
and `BZ2_bzBuffToBuffDecompress_refines_default` (`fn/BZ2_bzBuffToBuffDecompress/DefaultMalloc.lean`). Its proof
does not cover the compressor, because at level 9 `arr2` has 3,600,136 bytes (`bzlib.c:178`), 136 more than `maxBlock`.

## What to prove

`BZ2_bzBuffToBuffCompress_refines_default`: the conclusion of `BZ2_bzBuffToBuffCompress_refines` for every level 1 to 9, with
`malloc` and `free` as `Libc.extAt`, the default placements of heap and stack objects, `E.addrBase` and the end of each of the
caller's objects below a stated bound, the callees' `Spec`s, `StackRoom` and `Api E m a`. There is no other
hypothesis about the allocator or about `Fits`.

A way that needs no change to the decompressor's files (read, not tried): `Heap.overshoot` and `Heap.last` ask for one more
block after a memory `u` that `Later E m u` describes, and `Large` goes on with `Later` from `u` with that block. So use
`Later.objects_below` twice, with the caller's objects below 2^60, say, so that `u`'s and the large block are below
2^61. `fits_reuse` gives `Fits` from the same bound on the live objects. Raising `maxBlock`, or making it a parameter
of `Later`, is allowed too, if no theorem of the decompressor gets weaker.

## Done when

- The task's check passes, and neither record's level is lower.
- `BZ2_bzBuffToBuffCompress`'s record lists the theorem, and its `preconditions` and `followups` no longer say that this is open.

## Files

This task may add and change only these (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/BZ2_bzBuffToBuffCompress/*`
- `projects/bzip2/bridge/results/BZ2_bzBuffToBuffCompress.toml`
- `projects/bzip2/bridge/fn/BZ2_bzBuffToBuffDecompress/*`
- `projects/bzip2/bridge/results/BZ2_bzBuffToBuffDecompress.toml`

Report anything outside them under followups.
