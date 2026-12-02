# Proofs: a leniency only widens what is accepted

`Bzip2.Spec.Format.decode` takes a `Bzip2.Spec.Quirks` (task `bzip2/spec/quirks`). Prove in
`Bzip2.Proofs.Quirks` what `projects/bzip2/checks/proofs/quirks.lean` states:

- `decode_mono`: if `q ≤ q'` and `decode input q = .ok output`, then
  `decode input q' = .ok output`;
- `decode_upstream_of_strict`: what the strict decoder accepts, `bzip2 -d` decodes the same way
  (`Decodes`, i.e. `Quirks.upstream`).

Each strict rule is a `require (rule || q.field)` and changes nothing else in the parse, so a
successful run under `q` passes every `require` under `q'` and takes the same path. Expect a
lemma per parser, `p q bs = .ok r → p q' bs = .ok r`, by induction on the fuel where there is
one. `decodeAll`'s trailing-garbage branch is the one place where a failed `readStream`
becomes a success. If a statement is false of `Format` as written (a strict check that does more
than reject), show the counterexample in your result's `debug` (`spec_broken`, kind
`spec_mismatch`) instead of proving something weaker.

## Done when

- `projects/bzip2/tools/check-task.sh proofs/quirks` passes.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/proofs/Bzip2/Proofs/Quirks.lean`
- `projects/bzip2/proofs/Bzip2/Proofs/Quirks/*`

## Ground rules

Read "The Lean formalization" in `projects/bzip2/README.md` and all of `projects/bzip2/STYLE.md`
first; reviewers hold the change to exactly those rules and this task. Behaviour is the vendored
bzip2's: the C sources in `projects/bzip2/upstream` (commit f5dfc96: 1.0.8 plus later fixes), documented in
`projects/bzip2/docs/surface-area.md`. Cite them as `file.c:LINE` or `file.c:FROM-TO`, and read
the lines before you cite them. Build C code out of tree.

Change only the files listed under "Files" above: add your own modules, import what you need
directly, and leave everything else alone, in particular `projects/bzip2/upstream`, `projects/bzip2/tools/`,
`projects/bzip2/checks/` and the root modules. Unit tests are `#guard`s in the test module named
there.

`projects/bzip2/tools/verify.sh` must pass; it runs named stages (`packages sources build style axioms lint test`),
and after a failure you can rerun one: `projects/bzip2/tools/verify.sh style`. Quote its `verify: ...` lines in your
result's summary.
