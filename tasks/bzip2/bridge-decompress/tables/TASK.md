# `BZ2_decompress`, part: the symbol map, the selectors and the Huffman tables

The interface is `fn/BZ2_decompress/State.lean` (read its header first): `Rep`, `Inv`, `ArmSpec`, the
`GET_BITS` lemmas and the label-to-block table. Do not change it. If it is wrong or too weak for an
arm here, report `spec_broken` with the arm and the exact goal that fails.

## What to prove (`fn/BZ2_decompress/Tables.lean`; more `Tables*.lean` files as you need)

`ArmSpec` for the labels `mapping1`, `mapping2`, `selector1` to `selector3` and `coding1` to `coding3`
(`decompress.c:266-377`), except `mapping1` and `coding2`, which `State.lean` has.

This includes what runs between labels: `makeMaps_d`, undoing the selectors' move-to-front
(`selectorsDone`), and, after the last length, `BZ2_hbCreateDecodeTables` for each group and the
set-up of `mtfa`, `mtfbase` and `unzftab` up to the first symbol (`groupDone`, `startSymbols`). Use
the callees' `Spec`s, not their code. Note where the C differs in order from the Oracle: the C builds all
decoding tables after the last group, the Oracle one per group; the `len` rows carry the difference.


## Done when

- `projects/bzip2/bridge/check-task.sh BZ2_decompress` passes.
- Everything above is proved, for all inputs. Finished pieces can go in first as partial work.

Do not change `results/BZ2_decompress.toml`. The other parts are proved in their own files at the same
time as this one: do not import or repeat them.
