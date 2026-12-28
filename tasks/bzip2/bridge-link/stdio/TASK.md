# Linking: the file functions

Prove `linked_spec` for `BZ2_bzReadOpen`, `BZ2_bzRead`, `BZ2_bzReadClose`, `BZ2_bzread`, `BZ2_bzWriteOpen`, `BZ2_bzWrite`, `BZ2_bzWriteClose64`, `BZ2_bzWriteClose`, `BZ2_bzwrite`, `bzopen_or_bzdopen`, `BZ2_bzopen`, `BZ2_bzdopen`, `BZ2_bzclose`.

Follow the recipe in `AGENTS.md`, "Linking specifications": work callees first, one module
`Bzip2/Bridge/Linked/<f>.lean` per function, each with a theorem `linked_spec`. Its bound is the maximum of the
`entry_spec`'s and the callees' linked bounds, plus one. A callee's `Spec` comes from its `linked_spec`,
never from a hypothesis. Hypotheses about external functions are on `base`.

## Notes

- Hypotheses about stdio, `malloc` and `free` are on `base`: `Stdio.Contract base L`, `Frees`, `Free`, the `Heap` of
  `fn/BZ2_bzWriteOpen/Allocator.lean`. `Contract.congr` carries the contract to `Library.link base (n + 1)`, and
  `callExt_link_succ` each single name. Where a `Spec` itself assumes such a clause of `E`, carry it from one depth to the
  other the same way.
- `bzopen_or_bzdopen`, `BZ2_bzopen` and `BZ2_bzdopen` have a `Spec` with a bound `n` on the length of the mode string, and fuel that
  grows with it. Their `linked_spec` is for each `n`, with a bound that depends on `n`.
- **The assumptions can be met together.** Add a theorem in `Bzip2/Bridge/Stdio/` or `Linked/`: one concrete `base` meets
  the stdio contract (as `Stdio.Meets.contract` does) and has the bridge's `malloc` and `free` (`Libc.extAt`, with the
  default placement), so that one `base` satisfies the hypotheses of all these theorems. If it is in `Linked/`, put it in a
  function's module: the audit expects a `linked_spec` in each.
- Nothing in `fn/` should need a change, except where the new condition on callbacks was not yet passed on. If a clause
  cannot be carried from one depth to the next, report which.

## Files

This task may add and change only these (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/Bzip2/Bridge/Linked/*`
- `projects/bzip2/bridge/Bzip2/Bridge/Stdio/*`
- `projects/bzip2/bridge/fn/*`
- `projects/bzip2/bridge/results/*`

Report anything outside them under followups.
