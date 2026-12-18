# Engine: scalar floating point and 32-bit stack addresses in the V2 decompiler

This is engine work for the bzip2 verification trial's `prooflib` track, done in our fork of
Google DeepMind's code-verification (`autoformalize-everything/code-verification`, branch `afe`:
upstream's `d0650dd` plus `afe/`). Read `afe/README.md` first, then upstream's `CONTRIBUTING.md`,
`arm64-semantics/tools/arm64-decompile/README.md`, `arm64-semantics/ProofLib/VDec/V2/README.md`
and `COOKBOOK.md`, and the `AGENT_MEMORY.md` files they point to. The change should be one
upstream could take: follow its conventions, keep the trusted base as it is, and make each
addition general (the instruction class, not the bytes libbz2 happens to contain).

Two of libbz2's functions do not decompile with `arm64-decompile --v2`, so the track cannot state
anything about them (their records in afe-oss `projects/bzip2/prooflib/results/` explain):

- **`sendMTFValues`** (`compress.c`, atom `sendMTFValues` in `afe/bzip2/Bzip2ProofLib/Atoms/
  Compress.lean`) stops at `+0x280`, `scvtf s1, s1` (`0x5e21d821`): `unsupported leaf instruction`.
  It is in the verbosity-3 report of `compress.c:302-306`,
  `(100.0 * (float)aFreq) / (float)(s->nMTF)`, passed to `fprintf` as a `double`. The report
  needs `scvtf` (from a general register, `scvtf s0, w26` at `+0x268`, which lifts today, and the
  SIMD-scalar form from an FP register, `scvtf s1, s1`), `fcvt`, `fmul` and `fdiv`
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
  trusted ISA decodes for them: `scvtf` and `ucvtf` (from W/X registers and the SIMD-scalar form,
  single and double), `fcvt` (between single and double), `fmul`, `fdiv`, and with them `fadd`
  and `fsub` (the same encoding class), and whatever else that class needs to lift consistently.
  - Each becomes a `LowIR` operation whose meaning is the trusted semantics
    (`arm64-semantics/Arm64/Trusted/ISA/Float.lean`, `SimdFp.lean`): evaluate by calling the
    trusted definitions, under the FPCR the model fixes. Do not restate IEEE arithmetic.
  - The Lean lifter (`ProofLib/VDec/Lift/FnLift.lean`) lifts them, with a soundness lemma for
    each like `liftFnInst_simdTwoRegMisc_sound` (`FnSimdSound.lean`), so that `checkFnDecompiled`
    certifies them. No `sorry`, no new axiom.
  - The Rust decompiler emits them in step with the Lean lifter: `fn_lift` (`abs_state.rs`,
    `liveness.rs`, `lift.rs`) and what emits the blocks.
  - V2's weakest preconditions and tactics step them (`wp_step`, `wp_steps`) like the other
    pure operations.
  - A callee-saved FP register (`d8`..`d15`) saved and restored in the frame, and an FP
    argument of a variadic call (`fprintf` with a `double`), work in V2.
- **32-bit views of stack addresses.** The lifter can materialize the low 32 bits of a stack
  address, and the result of a 32-bit operation on one, soundly: the certificate relates it to
  the concrete stack pointer. Make it general (any 32-bit operation the lifter handles on 64-bit
  values), not the one `sub`.
- **Tests,** where the engine tests what it already lifts: the Rust unit tests of
  `arm64-decompile` (instruction encodings and lifting), and the Lean tests of the lifter if it
  has any (find them). Each new instruction form has a test.
- **The fixture.** Add `afe/bzip2/fn/sendMTFValues` and `afe/bzip2/fn/generateMTFValues`. Write
  `decompile.toml` the way the track does, from `arm64-decompile --inspect` (see afe-oss
  `projects/bzip2/prooflib/scripts/prooflib.py`, `init`; compare a caller such as
  `fn/BZ2_compressBlock/decompile.toml`). Write their blocks with
  `afe/bzip2/regen.py --tool ... --update sendMTFValues generateMTFValues`.
  - The other 61 functions' blocks must regenerate as committed. If the change alters some
    function's blocks, that is allowed only if it is part of the change (for example a
    function that loads an FP value now lifted another way): commit the new blocks and say in
    `afe/README.md` which functions changed and why.
  - The two new functions should not need new configuration fields beyond what `--inspect`
    writes: if they do, document the fields in the decompiler's README.
- **Documentation.** `arm64-decompile/README.md` and V2's README and COOKBOOK: what V2 lifts now.
  `afe/README.md`: a row in "Changes from upstream" per change, with what it touches, so it can
  be sent upstream as is.

## Not in this task

- The trusted base: nothing under `arm64-semantics/Arm64/Trusted/` changes. If the trusted
  semantics lacks something this needs (an FP instruction it does not decode), stop and report it.
- The V4 and V5 pipelines (`--v4`, `--v4-atom-bridge`), except where shared code needs a change
  to keep them building and their tests passing.
- The track in afe-oss. A follow-up task moves the track's pin to this branch and brings the two
  functions to L0.

## Done when

- `afe/check.sh` passes in the image: `arm64-decompile` builds, all 63 functions regenerate as
  committed, and the fixture's certificates check.
- `cargo test --offline --locked -p arm64-decompile` passes (in `arm64-semantics/tools`, with
  `CARGO_HOME=$HOME/.cargo-afe` in the image, as `afe/check.sh` sets it).
- `lake build` and `lake build VDec` pass in `arm64-semantics/ProofLib/Arm64`.

## Files

This task may add and change only (`*` crosses directories): `afe/*`,
`arm64-semantics/ProofLib/*`, `arm64-semantics/tools/*`. Not `arm64-semantics/Arm64/*` (the ISA
model and the trusted base).
