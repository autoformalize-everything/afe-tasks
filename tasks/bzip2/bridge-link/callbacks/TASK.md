# Linking: the functions that take the caller's `bzalloc` and `bzfree`

Prove `linked_spec` for `BZ2_bzCompressInit`, `BZ2_bzCompressEnd`, `BZ2_bzDecompressInit`, `BZ2_bzDecompressEnd`.

## The obstacle

The `Spec`s say what the callback does with `callExt E name` or `E.call name`, for any `name`
(`FreeSpec.callback` in `fn/BZ2_bzCompressEnd/Spec.lean` and `fn/BZ2_bzDecompressEnd/Spec.lean`, `Allocation.Call` in
`fn/BZ2_bzDecompressInit/Spec.lean`, and the compressor's Init). In `Library.link base (k + 1)` the function runs
in `Library.link base k`, so its callback runs one level down. For a name outside the library, both are `base`'s. For
the defaults, both are the same from a small depth on. But `name` may also be another libbz2 function, which could
have just enough fuel at one depth and not at the next. For that the linked statement is not true, and no
program does it.

## What to do

1. In a new file `Bzip2/Bridge/Callback.lean`, define the names that can be a callback: one that `Library.call` does not
   know, or the default for that slot (`default_bzalloc`, `default_bzfree`). A `Spec` may import
   `Lifted/Library.lean`, or the definition can use the list of names; choose what builds.
2. Add that condition where these `Spec`s speak of a callback, in the four functions and in the same statements of
   `fn/BZ2_decompress/` and `fn/BZ2_bzDecompress/` (`Allocates` in `State.lean`, through `AllocationCalls`, `CallEnv`,
   `HeaderCall`). **This is the only change to a `Spec` that is allowed**: conclusions stay, and nothing
   else is asked of the caller. Repair the functions that use them, which all pass the defaults.
3. Prove the four `linked_spec`s.

Follow the recipe in `AGENTS.md`, "Linking specifications": work callees first, one module
`Bzip2/Bridge/Linked/<f>.lean` per function, each with a theorem `linked_spec`. Its bound is the maximum of the
`entry_spec`'s and the callees' linked bounds, plus one. A callee's `Spec` comes from its `linked_spec`,
never from a hypothesis. Hypotheses about external functions are on `base`.

`BZ2_bzCompressInit` and `BZ2_bzDecompressInit` use `default_bzalloc`'s `linked_spec`.

## Done when

- The task's check passes: it runs `check-task.sh` for every function changed and every one that imports it. No
  level is lower than before.
- The records of the functions whose `Spec` changed state the condition on callbacks in words.

## Files

This task may add and change only these (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/Bzip2/Bridge/Linked/*`
- `projects/bzip2/bridge/Bzip2/Bridge/Callback.lean`
- `projects/bzip2/bridge/fn/*`
- `projects/bzip2/bridge/results/*`

Report anything outside them under followups.
