# Setup: the linked library meets its functions' specs

On the bridge track (`projects/bzip2/bridge/`; read `README.md` and `AGENTS.md`), an L3 theorem holds
for any `Env` whose `call` meets the callees' `Spec`s. Nothing shows yet that the real library,
`Library.link base n` (`Bzip2/Bridge/Lifted/Library.lean`), is such an `Env`. Without that, the
functions' theorems do not add up to one about libbz2.

## What to prove

For a function `f` with a `Spec` in `fn/f/Spec.lean`: there is a bound `N` such that for every
`n >= N`, `(Library.link base n).call "f"` meets `f`'s `Spec` in `Library.link base n`. The only
hypotheses are about `base`: what the external functions do, and the globals.

`AGENTS.md` says this needs fuel monotonicity. It probably does not. `link base (n + 1)` runs
`f`'s `entry (link base n) n`, and `entry_spec` already holds for every fuel from a bound on, in any
`Env` that meets the callees' specs. So go by the call graph, callees first, with
`N_f = max(fuelBound_f, N of each callee) + 1`. `tests/StackLink.lean` does this for stack bounds.
Check that each `Spec` reads only parts of the `Env` that `link` keeps (`stack`, `glob`, the
placement); if one does not, say so in the PR and leave that function out.

In `Bzip2/Bridge/Linked/`, one module per function:

- the general lemmas, in `Basic.lean`;
- a theorem `linked_spec` for each function that has an `entry_spec` on `master` when you start;
- for `BZ2_bz__AssertH__fail`, which calls `BZ2_bzlibVersion`, the callee's spec comes from its own
  `linked_spec`, not from a hypothesis: this is the case that shows the method composes.

## Scope

Functions finished on `master` when you start. Calls through function pointers (`bzalloc`,
`bzfree`) go to `base`: state what the theorem needs of them as hypotheses. Later functions get
their `linked_spec` in follow-up tasks; write the recipe for them in `AGENTS.md`.

## Done when

- `bridge/verify.sh` passes, and a check in `bridge/tests/` prints the axioms of every `linked_spec`
  and fails on any but the three standard ones.
- `AGENTS.md` and the "Linking proofs" section of `README.md` say what is now proved, and no longer
  that it is missing.

## Files

Only the paths in this task's `task.toml`.
