# Engine: scalar floating point and 32-bit stack addresses in the V2 decompiler

This is engine work for the bzip2 verification trial's `prooflib` track, done in our fork of
Google DeepMind's code-verification (`autoformalize-everything/code-verification`, branch `afe`,
which is upstream's `d0650dd`). Read upstream's `CONTRIBUTING.md`,
`arm64-semantics/tools/arm64-decompile/README.md`, `arm64-semantics/ProofLib/VDec/V2/README.md`
and `COOKBOOK.md`, and the `AGENT_MEMORY.md` files they point to. The change is meant to go
upstream as it is: follow upstream's conventions, keep the trusted base as it is, make each
addition general (the instruction class, not the bytes libbz2 happens to contain), and put
nothing about bzip2 or our trial in the repository.

The track lives in `autoformalize-everything/afe-oss`, `projects/bzip2/prooflib` (read its
`README.md` and `AGENTS.md`). The setup step clones it to `$HOME/afe-oss`, outside this checkout;
its `scripts/engine-check.sh` checks an engine checkout against the track. Do not commit to it.

Two of libbz2's functions do not decompile with `arm64-decompile --v2`, so the track cannot state
anything about them (their records in afe-oss `projects/bzip2/prooflib/results/` explain):

- **`sendMTFValues`** (`compress.c`, atom `sendMTFValues` in the track's
  `Bzip2ProofLib/Atoms/Compress.lean`) stops at `+0x280`, `scvtf s1, s1` (`0x5e21d821`):
  `unsupported leaf instruction`. It is in the verbosity-3 report of `compress.c:302-306`,
  `(100.0 * (float)aFreq) / (float)(s->nMTF)`, passed to `fprintf` as a `double`. The report
  needs `scvtf` (from a general register, `scvtf s0, w26` at `+0x268`, which the trusted ISA
  decodes but V2 does not lift yet: a minimal fixture fails with `unsupported fmovGprVec`; and
  the SIMD-scalar form from an FP register, `scvtf s1, s1`), `fcvt`, `fmul` and `fdiv`
  (`+0x298..+0x2a8`). It also needs `d8`, which clang saves in the frame and loads `100.0` into
  on the main path (`fmov d8, x10` at `+0x164`, which lifts today), and the `double` argument of a
  variadic call in `v0`. Pruning the report's block (`--unreachable-block 28`) is not the fix:
  lifting then fails at `32-bit load from private slot 2 expected i32, got Some(SavedD(0))`.
- **`generateMTFValues`** fails with `cannot materialize32 EntrySp(-320)`: `sub w15, w15, w12`
  (`+0x98`) takes the low 32 bits of a stack address (`j = ryy_j - &(yy[0])`, `compress.c:205`, a
  pointer difference into the local array `yy[256]` computed in 32 bits). Declaring the
  alloca (`--allocas 0:256`) does not help.

## What to do

- **Scalar floating point in V2.** Lift the scalar FP instructions above in every form the
  trusted semantics executes, single and double precision: `scvtf` and `ucvtf` (from W/X
  registers and the SIMD-scalar form), `fcvt` (between single and double), `fmul`, `fdiv`, and
  with them `fadd` and `fsub` (the same encoding class), and whatever else that class needs to
  lift consistently. Half precision is out: the trusted decoder accepts the FP16 forms of
  `fadd`/`fsub`/`fmul`/`fdiv` (`fpDataProc2`, `ftype = 3`) but the trusted evaluator raises an
  exception on them (`Eval.lean`), so the lifter rejects them as it rejects other unsupported
  instructions.
  - Each becomes a `LowIR` operation whose meaning is the trusted semantics
    (`arm64-semantics/Arm64/Trusted/ISA/Float.lean`, `SimdFp.lean`) under the FPCR the model
    fixes: the lifter's soundness lemmas prove that the operation computes what the trusted
    instruction does.
  - **Keep upstream's package layering** (`arm64-semantics/lakefile.lean`'s module doc):
    `prooflib-core` (`ProofLib/Core`, where `LowIR` and its evaluator live) depends only on
    `asm-core` and stays ISA-agnostic, so it must not require `arm64` or import `Arm64.*`. So
    the IR cannot call `Arm64.Trusted` from `prooflib-core`. Either give the FP operations an
    ISA-agnostic meaning in `prooflib-core` (an IEEE-754 binary32/64 evaluator there, which the
    lemmas in `prooflib-arm64` prove equal to the trusted definitions), or let the ISA layer
    supply their meaning (for example an evaluator parameter or class that `prooflib-arm64`
    instantiates with the trusted definitions). Choose the one that fits how `LowIR` and the
    lifter are built, and say why in the PR. Do not change any package's dependencies.
  - The Lean lifter (`ProofLib/VDec/Lift/FnLift.lean`) lifts them, with a soundness lemma for
    each like `liftFnInst_simdTwoRegMisc_sound` (`FnSimdSound.lean`), so that `checkFnDecompiled`
    certifies them. No `sorry`, no new axiom.
  - The Rust decompiler emits them in step with the Lean lifter: `fn_lift` (`abs_state.rs`,
    `liveness.rs`, `lift.rs`) and what emits the blocks.
  - V2's weakest preconditions and tactics step them (`wp_step`, `wp_steps`) like the other
    pure operations.
  - A callee-saved FP register (`d8`..`d15`) saved and restored in the frame, and an FP
    argument of a variadic call (`fprintf` with a `double`), work in V2. The track's `init`
    keeps the FP counts the decompiler infers for an external callee (`fprintf`:
    `[8, 0, 1, 0]`); check that `sendMTFValues`' blocks pass `v0` to that call.
  - **Optional FP operands only at variadic calls.** Where some calls of one variadic callee
    pass an FP argument and others do not (`fprintf` with and without a `double`), the calls
    that do not may pass an undefined value in its place, and that must not make the caller
    take the register as an input. Limit this to calls of a callee that is variadic: a known
    variadic external (`fprintf`, `printf` and their kind) or one declared so in the
    configuration. Every other call, whatever kind it is (direct, tail, sibling, indirect, or
    one whose signature comes from `--call-sig` or from inferring a callee in the same file),
    keeps the FP operands of its signature required, exactly as the engine did before this
    change, with a test for each kind.
- **32-bit views of stack addresses.** The lifter can materialize the low 32 bits of a stack
  address, and the result of a 32-bit operation on one, soundly: the certificate relates it to
  the concrete stack pointer. Make it general, not the one `sub`: within a block, every
  instruction the lifter handles that reads only the low bits of a register (a W operand, an
  extended-register operand, a W-source DUP or INS, an SXTW/UXTB-style alias) works when the
  register holds a stack address, through one shared reader, including across block joins.
  Gaps found after that which only need one more instruction routed through the shared reader
  are follow-ups: list them in V2's README as limits, not in this task.
- **Tests,** where the engine tests what it already lifts: the Rust unit tests of
  `arm64-decompile` (instruction encodings and lifting), and the Lean tests of the lifter if it
  has any (find them). Each new instruction form has a test.
- **The check against libbz2.** `sh $HOME/afe-oss/projects/bzip2/prooflib/scripts/engine-check.sh
  $PWD sendMTFValues generateMTFValues` (read the script) builds this checkout's decompiler,
  regenerates the blocks of the 61 functions that decompile today and compares them with the
  track's, writes the two new functions' configuration (`prooflib.py init`, from
  `arm64-decompile --inspect`) and blocks, and builds the track against this checkout: every
  certificate and every proof.
  - The 61 functions' blocks must regenerate as committed, and the track's proofs must still
    check. If the change alters some function's blocks as part of the change (for example a
    function that loads an FP value now lifted another way), say which and why in your summary
    and the PR: the track's follow-up task regenerates them.
  - The two new functions should not need configuration beyond what `--inspect` writes: if
    they do, the decompiler should infer it, or its README should document the field.
- **Documentation.** `arm64-decompile/README.md` and V2's README and COOKBOOK: what V2 lifts now.
  Write a PR description to `out/pr-description.md`: each change with what it touches, with
  nothing about bzip2 or the trial, so it can go upstream as is. The runner writes the PR's own
  body and you cannot edit the PR, so the maintainer copies the file into it after each
  attempt. A review reads it in the PR body (reviews do not see `out/`).

## Not in this task

- The trusted base: nothing under `arm64-semantics/Arm64/Trusted/` changes. If the trusted
  semantics lacks something this needs (an FP instruction it does not decode), stop and report it.
- The V4 and V5 pipelines (`--v4`, `--v4-atom-bridge`), except where shared code needs a change
  to keep them building and their tests passing.
- The track in afe-oss. A follow-up task moves the track's pin to this branch and brings the two
  functions to L0.

## Done when

- `engine-check.sh` as above passes in the image: the decompiler builds, the 61 functions
  regenerate as committed, the two new ones decompile, and the track builds against this
  checkout.
- `cargo test --offline --locked -p arm64-decompile` passes (in `arm64-semantics/tools`, with
  `CARGO_HOME=$HOME/.cargo-engine` in the image, as `engine-check.sh` sets it).
- `lake build` and `lake build VDec` pass in `arm64-semantics/ProofLib/Arm64`.

## Files

This task may add and change only (`*` crosses directories): `arm64-semantics/ProofLib/*`,
`arm64-semantics/tools/*`. Not `arm64-semantics/Arm64/*` (the ISA
model and the trusted base).
