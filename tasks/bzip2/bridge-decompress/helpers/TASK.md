# `BZ2_decompress`, part: specs of its helpers

`BZ2_decompress` calls `BZ2_indexIntoF` and `makeMaps_d`. Both are proved at L1, but
`BZ2_indexIntoF` exports no `Spec`, and neither has a `linked_spec`.

## What to do

1. `fn/BZ2_indexIntoF/Spec.lean`: a `Spec` with the preconditions its record already lists, and
   `entry_spec`, in the form of `fn/makeMaps_d/Spec.lean` and its proof. The result is the index the
   search returns: say that it is fully defined and below 256, and that memory is unchanged. The
   `Spec` must also imply `IndexIntoF` (`fn/unRLE_obuf_to_output_SMALL/Walk.lean:34`): when
   `cftab[0] <= indx < cftab[256]` (signed), `cftab[r] <= indx < cftab[r + 1]`. Prove that
   implication, in `Spec.lean` or beside it.
2. `Bzip2/Bridge/Linked/makeMaps_d.lean` and `Bzip2/Bridge/Linked/BZ2_indexIntoF.lean`: `linked_spec`
   for each, by the recipe in `AGENTS.md`, "Linking specifications", and added to
   `tests/LinkedSpecs.lean`. Add both to the README's list under "Linking proofs".

3. `fn/makeMaps_d/Proof.lean`: wrap line 278, which is over the 100-character limit. Linking
   `makeMaps_d` brings this file into the shared library, where `verify.sh` fails on the linter's
   warning. Change only the line breaks: no statement, no proof step.

The first attempt (afe-oss #241) did 1 and 2; continue from it.

Other changes to those functions' proofs or levels are out of scope.

## Done when

`projects/bzip2/bridge/verify.sh` passes with both in `tests/LinkedSpecs.lean`.
