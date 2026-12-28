# Linking: the decompressor

Prove `linked_spec` for `unRLE_obuf_to_output_SMALL`, `BZ2_decompress`, `BZ2_bzDecompress`.

Follow the recipe in `AGENTS.md`, "Linking specifications": work callees first, one module
`Bzip2/Bridge/Linked/<f>.lean` per function, each with a theorem `linked_spec`. Its bound is the maximum of the
`entry_spec`'s and the callees' linked bounds, plus one. A callee's `Spec` comes from its `linked_spec`,
never from a hypothesis. Hypotheses about external functions are on `base`.

## Notes

- `BZ2_decompress`'s `Spec` speaks of the caller's allocator. `bzip2/bridge-link/callbacks` has restricted the callback
  to an external function or `default_bzalloc`, so its call is the same at two positive depths. The lemmas for that are in
  `Linked/` or `Bzip2/Bridge/Callback.lean`.
- `Callees.fprintf` (`fn/BZ2_decompress/State.lean`) is about an external function: state it on `base`.
- The `fuelBound`s here are up to 2^64. Keep them as sums and maxima of named constants, and do not let the kernel or `simp`
  evaluate them.
- Nothing in `fn/` should need a change. If a clause of a `Spec` cannot be carried from one depth to the next, report which.

## Files

This task may add and change only these (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/Bzip2/Bridge/Linked/*`
- `projects/bzip2/bridge/fn/*`
- `projects/bzip2/bridge/results/*`

Report anything outside them under followups.
