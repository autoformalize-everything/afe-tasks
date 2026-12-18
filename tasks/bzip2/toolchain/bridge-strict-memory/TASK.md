# Setup: a strict memory model for the bridge track

The bridge track (`projects/bzip2/bridge/`; read its `README.md`, `AGENTS.md` and `RECIPES.md`,
then `projects/bzip2/trial/README.md` and `CONTRACT.md`) gives lifted LLVM IR a meaning in
`Bzip2/Bridge/Semantics.lean` and `Link.lean`. Today a new object's bytes (`alloca`, `malloc`)
are `E.junk`'s, ordinary values that a theorem must hold for: that proves a result does not
depend on them, but not that no decision does. Pointers follow LLVM, which allows more than C.
Make the semantics as strict as C, in two parts. UB stays a `Stop.ub` with a message naming
the rule.

## 1. Uninitialized bits, tracked per bit

- Every byte in memory carries its value and which of its 8 bits are defined. A new object
  (`alloca`, `malloc`) starts with no defined bit. A load gives a value with a per-bit
  "defined" mask; a store keeps the mask. Copying undefined bits is not UB.
- Propagation, as MemorySanitizer does it: `and` is defined where both bits are, or either is a
  defined 0; `or` where both are, or either is a defined 1; `xor`, `not`, `trunc`, `zext`,
  `sext`, `bitcast` and shifts by a defined amount carry the mask bit by bit; `select` and phi
  give the value they pick with its own mask (the condition must be defined, below), as
  MemorySanitizer does: clang turns `c ? x : y` into a `select` of both arms, and C reads only
  the arm it takes (C11 6.5.15p4), so an undefined bit in the other arm is not UB; every other
  operation (arithmetic, comparisons) has every result bit undefined when any input bit is
  undefined. An operation whose UB the defined bits already decide (an `nuw`/`nsw` overflow, a
  shift by the width or more) is UB as before, whatever the undefined bits are.
- UB when an undefined bit reaches: a branch, `switch` or `select` condition; an address (a
  `getelementptr` index, a pointer's offset); a divisor; a shift amount; a pointer that is
  called; an argument of an external function (libc, stdio, `bzalloc`/`bzfree`); or the bytes
  a function hands back to code outside the library (the public API's outputs: for the
  differential test, the compressed and decompressed buffers must be fully defined).
- `fallbackSort`'s sentinel loop (`blocksort.c:248-251`, `bridge/README.md`) reads words of
  `bhtab` that were never written and writes them back with one bit set. That must pass: no
  undefined bit of those words is ever tested. If it does not, the rule or its propagation is
  wrong, not bzip2.
- `E.junk` goes away; `E.arb` (the value of an `undef` operand) gives undefined bits too.

## 2. Pointers, as C has them

Every pointer has provenance: the object it was derived from. Follow C11 (6.5.6, 6.5.8, 6.5.9,
6.2.4), and be stricter than ISO/IEC TS 6010 where it is lenient: a pointer keeps its provenance
only while it is derived from a valid pointer by the operations below; a pointer changed in
place loses it. Cite the clause (or say "stricter than C") in each rule's doc string.

- A pointer is null, a function, or an object (its provenance) and an offset. Pointer arithmetic
  must stay within `[0, size]` of its object (one past the end allowed, not dereferenced), with
  or without `inbounds`; only `+ 0` on null.
- A relational comparison of pointers (`icmp` `ult`, `ule`, `ugt`, `uge`, signed or not) needs
  both in the same object; equality may compare any two.
- `ptrtoint` gives an integer that remembers the pointer's object. The difference of two such
  integers (how clang lowers pointer subtraction, `generateMTFValues`) needs the same object and
  is a plain integer. `inttoptr` gives a pointer **without provenance**, whatever the integer:
  any use of it other than copying is UB (stricter than C, whose TS 6010 lets it pick up an
  exposed object's provenance).
- **A pointer changed in place is invalid.** A pointer stored in memory is its 8 fragments, each
  knowing its pointer and its position. A pointer load gets a valid pointer only when the 8 bytes
  are the fragments 0..7 of one valid pointer, in order. If any of its bytes was overwritten (an
  integer store over part of it, a fragment of another pointer, an undefined byte), the load
  gives an invalid pointer: copying it is allowed, any other use is UB. An integer load of a
  pointer's bytes is UB, as now.
- When an object's lifetime ends (`free`, or the return of the function that made a stack
  object), every pointer to it becomes indeterminate: any use other than copying it
  (dereference, arithmetic, comparison, `ptrtoint`, a call, `free`) is UB.
- Copying a pointer's fragments byte by byte (an `i8` load and store, `memcpy`), all 8 in order,
  keeps the pointer valid; any other use of a fragment (arithmetic, a branch, an integer load
  wider than a byte) is UB.

Tests for this part include: a pointer with one byte overwritten and stored back, then
dereferenced (UB); the same pointer copied byte by byte, all 8 in order (valid); `inttoptr` of
a `ptrtoint` of a valid pointer, dereferenced (UB).

## Not in this task

- **Bounds of an array inside a struct.** The object of a pointer is its allocation (`alloca`,
  `malloc`, a global): arithmetic within `[0, size]` of that is allowed, even past the end of an
  array member (C11 6.5.6p8 is stricter). Tracking member bounds would mean carrying them through
  every field access in the lifter; record it as a known gap in `trial/toolchains.md`.
- **Adjacent objects.** C11 6.5.9p6 makes a pointer one past the end of an object equal to the
  start of an object that immediately follows it. Make the address layout (`E.addr`) keep a gap
  between objects, document it, and test it, rather than modelling adjacency.

## Keep everything that holds today

- The lifter (`tools/lift_llvm.py`) may change, to tell the lifted code what it now needs (for
  example which comparisons are of pointers); regenerate every `Lifted.lean` and
  `Lifted/Library.lean`, and keep `--check` passing.
- Every function with a results record (`bridge/results/*.toml`: 6 at L4, 2 at L3, 3 at L1 on
  master when this task was written, and any merged since) keeps its level, with its proof
  repaired (`bridge/RECIPES.md`, and `Proofs/Ops.lean` for the shared lemmas: one `run_` lemma
  per operation, now with the masks and the pointer rules). Its conclusion stays the same on
  every input that meets the new rules. A precondition may be strengthened only where a checked
  run meets the old preconditions and reaches a UB these rules add (for example a dead owner
  pointer that `BZ2_bzCompressEnd` compares, `bzlib.c:474`), and the record cites that run. Do
  not strengthen it beyond that: a value the C code ignores (the result of `ungetc` or
  `fprintf`) may be undefined. A theorem that needed `E.junk`-style quantification now needs the
  defined bits instead.
- `tests/run-library.sh` passes: the lifted compressor and decompressor, on its five inputs,
  give the C library's bytes, with no UB and with fully defined output.
- New tests in `bridge/tests/`: for each rule above, a small case where it fires and the
  nearest case where it does not.

If a rule finds UB in bzip2, check it against the C standard: real UB in C goes in
`trial/bugs.toml` (place `bzip2`), with the input and the run that shows it; UB only under these
rules (stricter than C) means the rule is wrong: fix the rule. Either way the differential test
must pass at the end.

## Documentation

- `bridge/README.md`, "The semantics": the new rules, what they cover, and where they are
  stricter than C or LLVM.
- `trial/toolchains.md`: the bridge scorecard (the memory model).
- `trial/interventions.toml`: an entry (track bridge, by "fleet", this task).

## Files

This task may add and change only (`*` crosses directories): `projects/bzip2/bridge/*`,
`projects/bzip2/trial/toolchains.md`, `projects/bzip2/trial/interventions.toml`,
`projects/bzip2/trial/bugs.toml`.
