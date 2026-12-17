# Setup: a `goto` rule for the VST track

This is setup work for the bzip2 verification trial's `vst` track (VST 2.17, classic, on
CompCert 3.18's Clight, Rocq 9.1.1). Read projects/bzip2/trial/README.md,
projects/bzip2/trial/CONTRACT.md, projects/bzip2/vst/AGENTS.md and projects/bzip2/vst/README.md
first, then the `goto` rows of projects/bzip2/trial/toolchains.md.

The problem. Floyd's only rule for `goto` is `semax_goto: semax Delta FF (Sgoto l) P`
(VST/floyd/SeparationLogicAsLogic.v), and `semax_Sgoto_inv` shows that every proof of a `goto`
needs a precondition that entails FF: VST's logic has no assertions for labels. So a function
that can reach a `goto` has no VST proof at all. Six libbz2 functions do, and are at L0:
BZ2_decompress (its 39 `RETURN(x)` macros are `goto save_state_and_return`, and CompCert turns
its `switch` into the loops into more gotos: read the Sgoto/Slabel in clight/decompress.v),
unRLE_obuf_to_output_FAST (5 gotos, two of them backward into a loop: bzlib.c:535-682),
BZ2_bzCompress, BZ2_bzBuffToBuffCompress, BZ2_bzBuffToBuffDecompress (2 each: jumps to error
exits) and mainSort (1, blocksort.c:854, inside a loop). Read their Clight before you design.

The goal: a way to prove `semax_body Vprog Gprog f spec` for a function whose body has reachable
gotos, with that same conclusion, so that `tools/check_task.py`'s levels and every existing
proof and caller work unchanged.

Requirements:
1. Do not change VST, CompCert, the image, `clight/`, `../upstream/` or any `fn/` directory. The
   extension is a new Rocq library in `projects/bzip2/vst/goto/` (logical name `Bzip2VST.Goto`;
   add its `-Q` to `tools/check_task.py`'s coqargs and build). Its soundness is proved against
   VST's own semantic definitions (veric: `semax`, `guard`, `believe`, Clight_core's `step` for
   `Sgoto`, which continues at `find_label l f.(fn_body) (call_cont k)`), so the trusted base is
   exactly VST's, and nothing new is assumed.
2. The axioms: only those in `tools/check_task.py`'s ALLOWED. No `Admitted`, no `Axiom`.
3. The logic: label assertions (a map from labels to assertions, or an equivalent), a rule for
   `Sgoto l` that needs the label's assertion, a rule for `Slabel`, rules for the statements
   that contain gotos (sequence, if, loop, switch, labelled statements, with break/continue/return
   as VST has them), and a function-level theorem that concludes VST's `semax_body` from proofs of
   the body and of every label's statement under the label assertions. Between labels, a proof
   must be able to use ordinary Floyd (`forward` and the rest): give a rule that lifts a VST
   `semax` of a goto-free statement into your judgement, and say how a proof switches between the
   two. Prove whatever veric lemma you need; copy one only if VST does not export it.
4. Tests: `projects/bzip2/vst/goto/test/` with a small C file of the patterns the six functions
   use (a forward jump to an exit label at the end of the function, a jump out of a loop, a
   backward jump into a loop body, gotos between labelled cases as clightgen emits them for
   bzip2's `switch`), its Clight from the pinned `clightgen` (with the flags tools/clightgen.sh
   uses), and `semax_body` proofs of each test function against a real spec (functional
   correctness, not `True`).
5. `projects/bzip2/vst/goto/check.sh`: builds the library and the tests, and checks with
   `Print Assumptions` that the soundness theorem and every test proof rest only on ALLOWED. It
   exits non-zero on any failure. The task's verify runs it and then the track's `verify.sh`,
   which must still pass.
6. Documentation: a `goto` section in projects/bzip2/vst/AGENTS.md telling a function task how to
   use the library (with a worked example from the tests); the design and its soundness argument
   in projects/bzip2/vst/goto/README.md; the vst cells of the `goto` and state-machine rows and the
   vst scorecard row in projects/bzip2/trial/toolchains.md ("work", with what the extension is);
   and an entry in projects/bzip2/trial/interventions.toml (track vst, by "fleet", this task).

Do not prove the six libbz2 functions here: they get their own tasks once this is merged. If
the full design cannot be done, the most useful partial result is a sound rule for forward
gotos to a label at the end of the function (the error exits and `save_state_and_return`),
with its tests; record what is left in the README and in your summary.

## Done when

- `projects/bzip2/vst/goto/check.sh` passes, and then `projects/bzip2/vst/verify.sh` (the task's verify runs both).
- The documentation of requirement 6 is in place.

## Files

This task may add and change only (`*` crosses directories): `projects/bzip2/vst/goto/*`,
`projects/bzip2/vst/tools/check_task.py`, `projects/bzip2/vst/build.sh`,
`projects/bzip2/vst/AGENTS.md`, `projects/bzip2/vst/README.md`, `projects/bzip2/vst/.gitignore`,
`projects/bzip2/trial/toolchains.md` and `projects/bzip2/trial/interventions.toml`.
