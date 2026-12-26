# The main sort's Oracle: check the work budget where the C does

`Bzip2.Oracle.Compress.MainSort.simpleSort` (`oracle/Bzip2/Oracle/Compress/MainSort.lean`) returns as soon as the budget is negative after any insertion.
`mainSimpleSort` (`blocksort.c:484-555`) does up to three insertions, "copy 1" to "copy 3", and only then checks. So the two
leave different arrays and budgets once the budget has run out: for the places 0, 1, 2 the bridge track found a run
where the C ends with budget -6 and the Oracle with -3.

It cannot be seen from outside, because `BZ2_blockSort` throws that sort away (`blocksort.c:1075-1080`), and `ShellModel.lean` says so. But
the bridge track proves the C function against this Oracle function, and that statement is false as it stands.

## What to do

1. **`simpleSort`** follows the C: groups of up to three insertions, with the check after a whole group only. When `i > hi` ends a group early, the C
   leaves the pass *without* the check and goes on to the next gap. Keep that.
2. **The rest of the file.** Compare `gt`, `quickSort`, `med3` and `sort?` with `blocksort.c:347-469` and `:581-1017` line by line for the same kind of
   difference: where the budget is charged and checked, what is left in the array at an early return, the order of the stack in
   `mainQSort3`. Correct what differs. The PR says, for each function, that it agrees or what was changed.
3. **The proofs** in `Proofs/Compress/MainSort/` hold again, with the statements of `simpleSort_spec`, `quickSort_spec` and everything built on them
   unchanged, and with no new hypothesis. `ShellModel.lean`'s header no longer describes a difference.
4. **`#guard`s** in `tests/Bzip2/Test/MainSort.lean`: `simpleSort` and `quickSort` on small inputs, with the array and the budget. Get the expected values by
   running the C functions, not the Oracle, and say how in the file's header. Cover: the budget running out after the first, second
   and third insertion of a group, and in a group that `i > hi` ends early; and a run that does not run out.

Leave the names, types and `private` marks as they are: the bridge and other tracks open them. `gt` is already proved against the C there
(`bridge/fn/mainGtU/`), so a change to it needs a counterexample in the PR.

## Done when

- `projects/bzip2/tools/verify.sh` passes.
- The four points above are done.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/oracle/Bzip2/Oracle/Compress/MainSort.lean`
- `projects/bzip2/proofs/Bzip2/Proofs/Compress/MainSort/*`
- `projects/bzip2/proofs/Bzip2/Proofs/StreamInvariance/Sort.lean`
- `projects/bzip2/tests/Bzip2/Test/MainSort*.lean`
