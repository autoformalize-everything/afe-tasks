# `BZ2_decompress`, part: the symbols, runs and move-to-front

The interface is `fn/BZ2_decompress/State.lean` (read its header first): `Rep`, `Inv`, `ArmSpec`, the
`GET_BITS` lemmas and the label-to-block table. Do not change it. If it is wrong or too weak for an
arm here, report `spec_broken` with the arm and the exact goal that fails.

## What to prove (`fn/BZ2_decompress/Symbols.lean`; more `Symbols*.lean` files as you need)

`ArmSpec` for the labels `mtf1` to `mtf6` (`decompress.c:379-491`), up to the end-of-block symbol. When
that symbol is read, the run is at `AtFinish` (`State.lean`); what follows is the part `output`.

Three lemmas carry it: `GET_MTF_VAL` against `Parser.lookup`; the 16-segment move-to-front
(`decompress.c:427-481`) against `moveToFront`, with its fast case, its general case and the rebuild
when a segment reaches 0; and a run's fill loop against `pushRun`, for `tt` and for `ll16`. Runs can
overrun the block: the C stores until `nblock` reaches `nblockMAX` and then returns the error, the
Oracle returns it at once. Only the return value has to agree there.


## Done when

- `projects/bzip2/bridge/check-task.sh BZ2_decompress` passes.
- Everything above is proved, for all inputs. Finished pieces can go in first as partial work.

Do not change `results/BZ2_decompress.toml`. The other parts are proved in their own files at the same
time as this one: do not import or repeat them.
