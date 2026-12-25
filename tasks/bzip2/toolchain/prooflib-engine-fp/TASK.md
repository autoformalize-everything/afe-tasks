# Setup: move the prooflib track to code-verification 48b00ab3; sendMTFValues and generateMTFValues to L0

This is setup work for the bzip2 verification trial's `prooflib` track
(`projects/bzip2/prooflib/`; read its `README.md` and `AGENTS.md`, then
`projects/bzip2/trial/README.md`, `CONTRACT.md` and `trial/setup/prooflib.md`).

The track is pinned to our fork of code-verification (`autoformalize-everything/code-verification`,
branch `afe`) at `d0650dd`. Two functions stop in the decompiler there: `sendMTFValues` at
`scvtf s1, s1` (scalar floating point in the verbosity report) and `generateMTFValues` at
`cannot materialize32 EntrySp(-320)` (a pointer difference into a local array, computed in 32
bits). Task `bzip2/toolchain/prooflib-decompiler` extended the V2 decompiler for both, in the
fork: `48b00ab3053da848c7e93f90d643757b3cb93936` on `afe` ("Certify scalar floating-point
operations and stack-address word reads in VDec V2", code-verification#2; its description lists
what changed and its READMEs list what V2 lifts now and its limits). Its check against this track
regenerated the 61 functions that decompile at `d0650dd` with identical blocks, built the track's
proofs, and decompiled both functions from the configuration `prooflib.py init` writes.

The image for this task, `afe-bzip2-prooflib:cv-48b00ab` (`images/bzip2-prooflib/Dockerfile` on
master, built with `COMMIT=48b00ab3…`), has that engine in `/opt/code-verification`, read-only and
built, with `elf2lean`, `arm64-decompile` and `bv-smt` in `/usr/local/bin`. The compiler and the
seven objects do not change: `objects/SHA256SUMS` stays as it is.

## What to do

- **The pin.** `48b00ab3053da848c7e93f90d643757b3cb93936` everywhere the track names the engine:
  `scripts/use-image-packages.sh`, `scripts/rebuild.sh`, `lakefile.lean`'s doc, `README.md`,
  `AGENTS.md`, the Dockerfile's `ARG COMMIT` default and its comments. Refresh
  `lake-manifest.json` if it records the engine's revision. The Lean version does not change.
- **The existing functions.** Regenerate their atoms and `Decomp` files with the new engine;
  their blocks should come out the same (the engine change was checked to keep them). Every
  results record keeps its level and every L1+ theorem its statement. If a block or a proof does
  change, say which and why in the record; if a statement cannot stay the same, stop and report
  it (outcome `spec_issue`), do not weaken it.
- **sendMTFValues and generateMTFValues to L0.** `prooflib.py init` and the decompile step, as for
  the track's other L0 functions: the configuration `init` writes (change it only where you must,
  and say why in the record's notes), the `Decomp.lean` (or `Decomp/` shards for a function as
  large as sendMTFValues), the kernel-checked decompilation theorem, `regen-check`, and the
  results record: level `L0`, the theorem, `blocked = ""`, notes in the form of the other L0
  records (blocks, instructions, relocations, calls, data). Check that sendMTFValues' report
  passes the computed `double` to `fprintf` (signature `[8, 0, 1, 0]`). L1 and above for these
  two are function tasks, not this one.
- **Other records.** Every record whose `blocked` or `notes`, and every `decompile.toml` whose
  comments, name a decompiler limitation (for example `fn/BZ2_blockSort/decompile.toml`, which
  prunes floating-point blocks): say what the new engine does. Do not change a decompiled
  function's configuration or level here; if a pruning is no longer needed, say so in its notes as
  a follow-up.

## Not in this task

- Changes to the engine, and to the image beyond the pin and comments. If the engine lacks
  something, stop and report it. The image is rebuilt by hand.
- Proofs above L0 for the two functions.

## Documentation

- `README.md` and `AGENTS.md`: the pin, what the decompiler now lifts (scalar single and double
  floating point, 32-bit views of stack addresses, FP arguments of variadic calls) and the limits
  the engine's README lists, where they matter to this track (for example when `call_sigs` must
  declare a variadic call's FP count).
- `trial/setup/prooflib.md`: the engine change (the decompiler task, its PR, what it added) and
  this move.
- `trial/toolchains.md`: the prooflib cells that name the engine version or these two functions.
- `trial/interventions.toml`: an entry (track prooflib, by "fleet", this task and
  `bzip2/toolchain/prooflib-decompiler`).

## Done when

- `projects/bzip2/prooflib/verify.sh -j 4` passes in the image: every record checks, at its level.
- `python3 projects/bzip2/prooflib/scripts/prooflib.py regen-check <f>` passes for every function
  with a `Decomp.lean` or `Decomp/`, the two new ones included.

## Files

This task may add and change only (`*` crosses directories): `projects/bzip2/prooflib/*`,
`projects/bzip2/trial/toolchains.md`, `projects/bzip2/trial/interventions.toml`,
`projects/bzip2/trial/setup/prooflib.md`, `images/bzip2-prooflib/Dockerfile` (the pin and comments).
