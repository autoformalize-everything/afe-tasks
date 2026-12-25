# `BZ2_decompress`, part: the stream, block and end headers

The interface is `fn/BZ2_decompress/State.lean` (read its header first): `Rep`, `Inv`, `ArmSpec`, the
`GET_BITS` lemmas and the label-to-block table. Do not change it. If it is wrong or too weak for an
arm here, report `spec_broken` with the arm and the exact goal that fails.

## What to prove (`fn/BZ2_decompress/Header.lean`; more `Header*.lean` files as you need)

`ArmSpec` for the labels `magic1` to `magic4`, `blkhdr1` to `blkhdr6`, `bcrc1` to `bcrc4`, `randbit`,
`origptr1` to `origptr3`, `endhdr2` to `endhdr6` and `ccrc1` to `ccrc4`
(`decompress.c:197-264` and `:590-612`), except `blkhdr2`, which `State.lean` has.

Most are one shape: read a byte, compare or shift it in. Prove that shape once and apply it. Two are
different: `magic4` allocates the block arrays, one in fast mode and two in small mode, and either
can fail (`decompress.c:211-220`; the Oracle's `levelByte`); `blkhdr6` can call `fprintf`.


## Done when

- `projects/bzip2/bridge/check-task.sh BZ2_decompress` passes.
- Everything above is proved, for all inputs. Finished pieces can go in first as partial work.

Do not change `results/BZ2_decompress.toml`. The other parts are proved in their own files at the same
time as this one: do not import or repeat them.
