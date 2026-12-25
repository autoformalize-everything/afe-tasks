# Setup: fuzz the bridge's lifted code against native C

The bridge track (`projects/bzip2/bridge/`; read its `README.md` and `AGENTS.md`) proves theorems
about Lean code that `tools/lift_llvm.py` makes from LLVM IR, run by `Bzip2/Bridge/Semantics.lean`.
Nothing proves that the lifter or the semantics is right, and `tests/run-library.sh` compares them
with C on five inputs only. This task builds libFuzzer harnesses that compare them on many.

## What to build

In `projects/bzip2/bridge/fuzz/`:

1. **The lifted library as native code.** Compile `Library.link` and what it needs with Lean's
   compiler into a static library callable from C, as `projects/bzip2/fuzz/ffi/` does for the
   Oracle. The interpreter that `run-library.sh` uses is too slow. The proofs' files do not change.
2. **`decompress_lifted.c`:** arbitrary bytes, `small` 0 and 1, and an output size taken from the
   input, through `BZ2_bzBuffToBuffDecompress`, lifted and native. Compare the return code,
   `*destLen` and the output bytes. Seeds: `projects/bzip2/fuzz/corpus/`.
3. **`compress_lifted.c`:** level, work factor and data from the input, through
   `BZ2_bzBuffToBuffCompress`. Compare the same three things.

The native side is `upstream/` compiled by clang with AddressSanitizer and UBSan. The lifted side
stopping with `Stop.ub`, `Stop.stack` or `Stop.fuel` is a failure that prints the stop's message.
Give it enough fuel and stack for the largest input, and say how you chose them.

`build.sh` builds everything into `bridge/fuzz/build/` (ignored by git). `self-test.sh` runs each
harness for one minute, then shows that they catch mistakes: in scratch copies, plant at least four
(for example a signed comparison made unsigned, a wrong shift width, a wrong field offset, a missing
sign extension; at least one in the semantics and one in lifted code) and require each to be found
within two minutes. It fails if one is missed.

## Findings

A disagreement is a result. Reduce it, add an entry to `trial/bugs.toml` (which side is wrong, with
the C or LLVM reference), and save the input under `bridge/fuzz/findings/`. Do not fix the lifter or
the semantics here: put the fix under followups. If a finding stops the harness from making
progress, skip exactly that case, in one named place that cites the `bugs.toml` entry.

## Scope

These two entry points and libbz2's own code. Generated C programs, single-function harnesses and
the stdio layer are out of scope.

## Done when

- The verify command passes.
- `bridge/README.md` has a short section: what is compared, what is not, inputs per second for each
  harness, the code coverage of `upstream/*.c` after ten minutes, and how to run a longer campaign.

The fuzz campaign itself is added to the fleet's `fuzz.toml` after this is merged, by a person.

## Files

Only the paths in this task's `task.toml`. In `lakefile.toml`, add targets; change no existing one.
