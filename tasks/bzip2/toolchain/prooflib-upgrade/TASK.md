# Setup: move the prooflib track to code-verification d0650dd (Lean 4.36)

This is setup work for the bzip2 verification trial's `prooflib` track
(`projects/bzip2/prooflib/`; read its `README.md` and `AGENTS.md`, then
`projects/bzip2/trial/README.md`, `CONTRACT.md` and `trial/setup/prooflib.md`).

The track is pinned to google-deepmind/code-verification at `72cffaef` (2026-12-09), on Lean
4.35. Upstream's `d0650dd` (2026-12-17) moves the engine to Lean 4.36, the version of the
trial's other Lean tracks and of the bzip2 Oracle, Spec and proofs. It also splits the engine
into layered Lake packages (`asm-core`, `arm64`, `prooflib-core`, `prooflib-arm64` with the
opt-in `VDec` library; see `arm64-semantics/lakefile.lean`'s module doc), and replaces
`rust-obj2lean` with `elf2lean`. The track needs this move before the decompiler work that
follows it (task `bzip2/toolchain/prooflib-decompiler`), which builds on upstream's head so
that its changes can go upstream.

The engine now comes from our fork, `autoformalize-everything/code-verification`: branch `afe`
is upstream's `d0650dd`, with nothing of ours yet. The image for this task,
`afe-bzip2-prooflib:cv-d0650dd` (`images/bzip2-prooflib/Dockerfile` on master), has it in
`/opt/code-verification`, read-only and built: the Lean packages including `VDec`, and
`elf2lean`, `arm64-decompile` and `bv-smt` in `/usr/local/bin`. The compiler and the seven
objects do not change: clang 22.1.8, and `objects/SHA256SUMS` stays as it is.

## What to do

- **The pin.** `d0650dd3a2ec5f02e3fb75f21ecaca0e26ebc979` from the fork, everywhere the track
  names the engine: `scripts/use-image-packages.sh`, `scripts/rebuild.sh` (clone the fork;
  its `afe` branch holds the commit), `lakefile.lean`'s doc, `README.md`, `AGENTS.md`.
- **Lean 4.36.** `lean-toolchain` is the engine's. `lakefile.lean` requires
  `«prooflib-arm64»` from `vendor/code-verification/arm64-semantics/ProofLib/Arm64` (in place
  of `prooflib` from `.../ProofLib`); refresh `lake-manifest.json`. The Oracle library
  (`Bzip2Oracle`, built from `../oracle` unchanged) now builds with the Oracle's own Lean
  version: say so where the docs explain the old copy-across-versions arrangement.
- **The generators.** `scripts/prooflib.py` uses `elf2lean` where it used `rust-obj2lean`
  (atoms), with whatever its options became, and `arm64-decompile` as before. Regenerate
  `Bzip2ProofLib/Atoms/*` and every `fn/*/Decomp.lean` (and `Decomp/` shards), and keep
  `prooflib.py regen-check` meaningful: it must still regenerate the atoms and the blocks from
  the pinned objects and compare them with what is committed.
- **Every function keeps what it has.** Each results record keeps its level. The L0 records
  stay L0 (the function still decompiles, with a kernel-checked certificate). Each L1 and above
  proof is repaired against the new ProofLib, its statement meaning the same as before. Where
  ProofLib renamed or changed the vocabulary of a statement (`AbiCallOk`, `FnSpecAt`,
  `checkFnDecompiled`, the `liftFn_abiCallOk_decompiled*` lemmas, `CodeAtomLoaded`), use the
  new names and say in `AGENTS.md` what became what. If a statement cannot mean the same with
  the new engine, stop and report it (outcome `spec_issue`, with the old and new statements):
  do not weaken it to pass.
- **`check-task.sh`** checks the same things: the axioms (update the allow-list only if the
  engine's own axioms changed, and say which), the theorems' kinds and statements, the
  regeneration check. `AGENTS.md`'s recipes (the steps, the lemma names, the examples) match
  the new engine.
- **The functions that do not decompile.** `sendMTFValues` and `generateMTFValues` stay at
  `none`, but their records' `blocked` text must describe what the new decompiler does:
  `sendMTFValues` now gets past the hoisted `fmov d8, x10` and stops at `scvtf s1, s1`
  (`+0x280`); `generateMTFValues` still fails with `cannot materialize32 EntrySp(-320)`.
  Check both, and every other record whose `blocked` names a decompiler or engine limitation.
  Do not try to fix the decompiler here: that is the next task, in the fork.

## Not in this task

- Changes to the engine. If it lacks something this task needs, stop and report it.
- Changes to the image. If the image lacks something, report it; the image is rebuilt by
  hand. `images/bzip2-prooflib/Dockerfile` may get comment fixes only.
- New proofs. A record that was blocked stays blocked unless the new engine removes its blocker
  with no proof work beyond the repair; if one does, say so in its record and in your summary.

## Documentation

- `README.md` and `AGENTS.md`: the pin, the fork, the Lean version, the new names.
- `trial/setup/prooflib.md`: the move (the pin, what changed upstream, what had to change here,
  how long it took).
- `trial/toolchains.md`: the prooflib cells that mention the engine version, the Lean version
  or `rust-obj2lean`.
- `trial/interventions.toml`: an entry (track prooflib, by "fleet", this task).

## Done when

- `projects/bzip2/prooflib/verify.sh -j 4` passes in the image: every record checks, at the
  level it had.
- `python3 projects/bzip2/prooflib/scripts/prooflib.py regen-check <f>` passes for every
  function with a `Decomp.lean`.

## Files

This task may add and change only (`*` crosses directories): `projects/bzip2/prooflib/*`,
`projects/bzip2/trial/toolchains.md`, `projects/bzip2/trial/interventions.toml`,
`projects/bzip2/trial/setup/prooflib.md`, `images/bzip2-prooflib/Dockerfile` (comments only).
