# `BZ2_decompress`, part: the end of a block: cftab and the inverse transform

The interface is `fn/BZ2_decompress/State.lean` (read its header first): `Rep`, `Inv`, `ArmSpec`, the
`GET_BITS` lemmas and the label-to-block table. Do not change it. If it is wrong or too weak for an
arm here, report `spec_broken` with the arm and the exact goal that fails.

## What to prove (`fn/BZ2_decompress/Output.lean`; more `Output*.lean` files as you need)

The code after the end-of-block symbol (`decompress.c:494-584`) against `Parser.finishBlock`: from
`AtFinish` (`State.lean`) to the common exit, with a bound on the number of blocks.

- The range checks and `cftab` against `cftab` in the Oracle, with its `.error` cases.
- Fast mode: the `tt` links (`decompress.c:565-572`) and the first byte. At the exit, memory meets
  `Hyps` of `unRLE_obuf_to_output_FAST` for the `Output.State` in the Oracle's `Ret.block`.
- Small mode: `ll16`/`ll4`, the pointer reversal (`decompress.c:542-551`), and the first byte through
  `BZ2_indexIntoF`. Its tables are not an encoding of the Oracle's `tt`: they hold other links. At the
  exit, memory meets `Hyps` of `unRLE_obuf_to_output_SMALL` for `smallState` (`SmallWalk.lean`), which
  the task `small-walk` relates to the Oracle's.

For both, leave out the parts of `Hyps` about the output buffer, which the caller supplies.
`helpers` gives `BZ2_indexIntoF`'s `Spec`.


## Done when

- `projects/bzip2/bridge/check-task.sh BZ2_decompress` passes.
- Everything above is proved, for all inputs. Finished pieces can go in first as partial work.

Do not change `results/BZ2_decompress.toml`. The other parts are proved in their own files at the same
time as this one: do not import or repeat them.
