# Linking, first step: fifteen functions, and an audit without a list

12 of libbz2's 64 functions have a `linked_spec` in `Bzip2/Bridge/Linked/`. This task adds the 15 that
call no libbz2 function, and makes the axiom audit work without a hand-written list, so that the
tasks after it can run in parallel without editing the same file.

## What to do

1. **`tests/linked-specs.sh`**, run from `projects/bzip2` in the image. It finds the modules in
   `Bzip2/Bridge/Linked/` itself (all but `Basic.lean`), builds them, and fails on a build error, on a warning in
   one of them, on a module `<f>.lean` without `Bzip2.Bridge.Linked.<f>.linked_spec`, and on an axiom other than
   `propext`, `Classical.choice` and `Quot.sound`. For each it prints one line that starts
   `Bzip2.Bridge.Linked.<f>.linked_spec axioms:`. The checks of the later tasks read these lines, so the
   format matters. The list in `tests/LinkedSpecs.lean` goes; `tests/run-checks.sh` calls the script.
2. **`linked_spec`** for `BZ2_bsInitWrite`, `bsFinishWrite`, `bz_config_ok`, `init_RL`, `isempty_RL`, `prepare_new_block`, `copy_output_until_stop`, `makeMaps_e`, `mmed3`, `fallbackSimpleSort`, `default_bzalloc`, `default_bzfree`, `BZ2_bzflush`, `BZ2_bzerror`, `BZ2_bzReadGetUnused`.
   `default_bzalloc` and `default_bzfree` call `malloc` and `free`, which are `base`'s.
3. **`Linked/Basic.lean`**: add what the later tasks share, such as that `link` keeps every field of `Env` but
   `call`, and that an external name runs the same at two positive depths.

Follow the recipe in `AGENTS.md`, "Linking specifications": work callees first, one module
`Bzip2/Bridge/Linked/<f>.lean` per function, each with a theorem `linked_spec`. Its bound is the maximum of the
`entry_spec`'s and the callees' linked bounds, plus one. A callee's `Spec` comes from its `linked_spec`,
never from a hypothesis. Hypotheses about external functions are on `base`.

## Done when

- The task's check passes, and `tests/run-checks.sh` does.
- `AGENTS.md` no longer tells later work to edit a list, and `README.md` names the functions done.

## Files

This task may add and change only these (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/Bzip2/Bridge/Linked/*`
- `projects/bzip2/bridge/tests/*`
- `projects/bzip2/bridge/AGENTS.md`
- `projects/bzip2/bridge/README.md`

Report anything outside them under followups.
