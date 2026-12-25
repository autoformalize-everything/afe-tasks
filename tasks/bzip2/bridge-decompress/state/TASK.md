# `BZ2_decompress`, part: the state relation and the shape of the proof

`BZ2_decompress` (`decompress.c:106-647`) can stop at any of 41 labels when the input runs out, and
resume there in a later call. Every other part of its proof needs one thing first: what the
`DState`'s bytes hold at each label. The Oracle has that state already:
`Bzip2.Oracle.Stream.Decompress.Machine.State`, with one `arm` per label in `Parser.lean`
(`Parser.arm`, `Parser.go`, `Parser.run`). This task relates the two, and shows on a few arms that the
relation works. Prove refinement of the Oracle directly; safety and termination come with it.

## What to define (`fn/BZ2_decompress/State.lean`; more `State*.lean` files as you need)

1. **`Inv`**, a well-formedness invariant of `Machine.State`, by label: the bounds that make the
   later array accesses safe. For example `nGroups` in 2..6, the selectors below `nGroups`,
   `blockSize100k` in 1..9, `tt.size <= nblockMAX`, the `mtf` list a permutation of 0..255.
2. **`Rep`**, the relation between a `Machine.State` and memory at a label: the stream (`next_in`,
   `avail_in`, `total_in`), the `DState` at some offset of a live object, the block arrays (`tt`, or
   `ll16` and `ll4` in small mode) in regions separate from both, and the C locals. State the locals
   once, so that the same relation serves a label reached inside a call (values in block arguments)
   and one resumed from `save_*`. It constrains only what is read later from that label: the rest
   may be undefined. `mtfa`/`mtfbase` hold the `mtf` list in the C's 16-segment layout.
3. **`ArmSpec pc`**, the statement each arm's theorem has: from the lifted block where label `pc`
   begins, on memory that meets `Rep` for a state that meets `Inv`, after at most a stated number of
   blocks the run is at the next label's block with `Rep` and `Inv` for the state `Parser.arm pc`
   gives, or at the common exit with the return value of the `Ret` it stops with. After
   `needInput` and `streamEnd` the memory represents the Oracle's state (it is not exact after an
   error: `Machine.lean`'s header); after an error, say only the return value and that the memory
   outside the function's own regions is unchanged.
4. **`AtFinish`**, the point between the parts `symbols` and `output`: the run is at the block where
   `decompress.c:496` begins, and memory meets `Rep` and `Inv` for a state on which the Oracle calls
   `finishBlock`. For the labels `mtf1` to `mtf6`, `ArmSpec` may end there instead of following
   `finishBlock`, so no label's theorem has to speak about `Ret.block`: that is `output`'s.
5. **The environment**: what is assumed of `bzalloc` (null, or a fresh writable region of the
   requested size; follow `Allocation.Call` in `fn/BZ2_bzDecompressInit/Spec.lean`), of `fprintf`
   (called when `verbosity >= 2`), and the callees' `Spec`s.

## What to prove, to show that the definitions work

- The state `BZ2_bzDecompressInit` leaves (`initialized` in its `Spec.lean`), with a stream whose
  input fields are valid, meets `Rep` and `Inv` at `magic1`.
- `GET_BITS` (`decompress.c:43-65`): one lemma per lifted shape that matches it to
  `Machine.getBits`, for both ways it ends.
- The entry: from the function's first block, through the restore from `save_*` and the `switch`, to
  the label's block; and the common exit, which writes `save_*` back and returns.
- `ArmSpec` for four arms that use the definitions differently: `blkhdr2` (straight-line),
  `mapping1` (a loop resumed in its middle), `coding2` (nested loops, `len`), and `mtf5`'s read
  of its first bits up to `Parser.lookup` (the group's table through `gLimit`/`gBase`/`gPerm`).

`fn/unRLE_obuf_to_output_FAST/` is the nearest finished proof in style: a layout, a memory function
and block lemmas. The 41 labels' lifted blocks follow the `switch` in `Lifted.lean`; put the table
from label to block in the file, since the other parts need it.

## Done when

- `projects/bzip2/bridge/check-task.sh BZ2_decompress` passes.
- All of the above is proved, and `State.lean`'s header tells the author of another arm what to
  prove and which lemmas to use.

Do not change `results/BZ2_decompress.toml`. The other arms belong to the tasks `header`, `tables`,
`symbols` and `output`, which start when this one is merged.
