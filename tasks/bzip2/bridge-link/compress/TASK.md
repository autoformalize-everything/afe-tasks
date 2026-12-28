# Linking: the compressor

Prove `linked_spec` for `bsPutUInt32`, `bsPutUChar`, `copy_input_until_stop`, `flush_RL`, `generateMTFValues`, `sendMTFValues`, `mainSimpleSort`, `mainQSort3`, `mainSort`, `fallbackQSort3`, `fallbackSort`, `BZ2_blockSort`, `BZ2_compressBlock`, `handle_compress`, `BZ2_bzCompress`.

Follow the recipe in `AGENTS.md`, "Linking specifications": work callees first, one module
`Bzip2/Bridge/Linked/<f>.lean` per function, each with a theorem `linked_spec`. Its bound is the maximum of the
`entry_spec`'s and the callees' linked bounds, plus one. A callee's `Spec` comes from its `linked_spec`,
never from a hypothesis. Hypotheses about external functions are on `base`.

## Notes

- `bsPutUInt32` has no `Spec` and no `entry_spec`, only theorems about its `lifted` function. Find what
  `BZ2_compressBlock`'s callee hypotheses ask of it, and add in `fn/bsPutUInt32/` the `Spec` and `entry_spec`
  that give it. Its level does not change.
- `BZ2_bz__AssertH__fail` and `fprintf` appear in the C of several of these, on paths that the proofs show are
  not taken. Do not add a hypothesis about them where the `entry_spec` has none.
- The bounds get large (`fuelBound`s are up to billions). Keep them as sums and maxima of named constants, and do not let
  the kernel or `simp` evaluate them.
- Except for `bsPutUInt32`, nothing in `fn/` should need a change. If a `Spec` cannot be carried from one depth to the
  next, report which clause.

## Files

This task may add and change only these (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/Bzip2/Bridge/Linked/*`
- `projects/bzip2/bridge/fn/*`
- `projects/bzip2/bridge/results/*`

Report anything outside them under followups.
