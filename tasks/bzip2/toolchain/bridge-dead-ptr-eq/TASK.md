# Setup: comparing a dead pointer, as an explicit assumption of the bridge track

The bridge track (`projects/bzip2/bridge/`; read its `README.md`, `AGENTS.md` and `RECIPES.md`,
then `projects/bzip2/trial/README.md` and `CONTRACT.md`) has a strict memory model
(`Bzip2/Bridge/Semantics.lean`, task `bzip2/toolchain/bridge-strict-memory`): when an object's
lifetime ends, every pointer to it is indeterminate (C11 6.2.4p2), and any use but copying it is
UB, an equality comparison included (`ptrEq`, `ptrNe`).

libbz2 compares such pointers when it is misused. `BZ2_bzCompressEnd` checks that the state's
back-pointer is the stream it was given (`if (s->strm != strm)`, `bzlib.c:474`; the same check
is in `BZ2_bzCompress`, `BZ2_bzDecompress` and `BZ2_bzDecompressEnd`). Called on a copy of a
`bz_stream` whose original was freed, that comparison is UB, so the strict theorem needs the
original to be live (`Usable m owner`). Compilers compare the addresses, and WG14 has proposals
to drop this rule ("pointer zap", N2369). On that reading the call returns `BZ_PARAM_ERROR`,
unless the allocator has put the copy at the very address of the dead original: then the check
passes and the call goes on.

Keep the semantics strict, and add an escape hatch for equality only, as an assumption a
theorem states when it needs it.

## The semantics

- A `Bool` that the semantics takes from outside, `E.cmpDead` (a field of `Env`), which every
  theorem quantifies over like the rest of `Env`. Strict when `false`.
- With `E.cmpDead = true`, `ptrEq` and `ptrNe` accept a pointer into an object whose lifetime
  ended and compare addresses: the address of `.mem b o` is its object's address plus `o`, as
  `ptrtoint` computes it (but without `ptrtoint`'s other checks). A dead pointer is unequal to null and to a function pointer. Two pointers that
  are both usable compare as today (by provenance and offset), whatever the flag.
- Everything else stays UB on a dead pointer whatever the flag: a relational comparison,
  `ptrtoint`, a dereference, arithmetic, a call, `free`, an argument of an external function.
  A pointer without provenance or an invalid one (changed in place) stays UB in every use but
  copying, comparisons included.
- A dead object's address may equal a live object's: an allocator reuses freed memory. The
  layout today (`Env.addr`, a bump layout in which every allocation, dead ones included,
  reserves fresh addresses) rules that out, so under it the hatch could never make a dead
  pointer equal a live one, and the lemma below would be vacuous. Change the layout so that a
  new object may take addresses of dead ones: for example, each object gets its address when
  it is allocated, chosen by the `Env` (a placement function, kept in the object), subject only
  to what C guarantees among the objects live at that point (nonzero, aligned to 16, within the
  64-bit space, no overlap, and the gap that excludes adjacency under C11 6.5.9p6). Theorems
  quantify over every placement that meets that, so they hold however the allocator reuses
  memory; the differential test and the examples may use the bump layout as one such
  placement. Nothing in the semantics or in a theorem's hypotheses may rule reuse out, and
  the documentation of the layout says that its guarantees are about live objects.
- Equality of usable pointers does not change: by provenance and offset, as today. Only a
  comparison with a dead pointer, under the flag, looks at addresses.
- Each rule's doc string says it is an assumption beyond C11 (6.2.4p2), and why.

The flag only turns UB into a result, so every existing theorem, which already excludes that
UB, must still hold for both values of the flag. The layout change may need a theorem's proof
to change where it used the bump layout's addresses (`ptrtoint`, the difference of two
pointers into one object): its statement and level stay as they are. Do not add `E.cmpDead = false` to any of them.
If one breaks, the theorem quantified over the flag in a way it should not: fix the proof.

## The theorems

For every function whose results record narrowed a precondition only because the strict model
made a dead-pointer equality UB (at least `BZ2_bzCompressEnd`; check the other records), keep
the strict theorem as it is and add one under the hatch:

- `(hcmp : E.cmpDead = true)`, an owner pointer into a dead object whose address differs from
  the stream's: the function returns `BZ_PARAM_ERROR` and leaves memory as it was;
- a lemma for the case the hatch lets through: the dead owner's address equals the stream's,
  so the check passes. State what the function then does (for `BZ2_bzCompressEnd`, which
  objects it frees), so the result shows the hazard, not hides it.

The record lists the new theorems, gives `E.cmpDead = true` as their precondition, and keeps
the strict ones first. Its `level` is that of the strict theorems.

## Tests

In `bridge/tests/Rules.lean`, for `ptrEq` and `ptrNe`: a dead pointer with the flag off (UB,
as today) and on (a result); on, a dead pointer whose address equals a live one's (equal) and
one whose address differs (unequal); on, a dead pointer compared relationally, converted with
`ptrtoint`, dereferenced and passed to an external function (UB); on, a pointer without
provenance and an invalid one compared (UB). In each function's `Example.lean`: the run with
a dead owner, with the flag off (UB) and on (both address cases).

## Documentation

- `bridge/README.md`, "The semantics": the flag, what it allows, that it is off in every
  theorem that does not name it, and why it exists.
- `trial/toolchains.md`: the bridge scorecard's memory-model cell names the hatch.
- `trial/interventions.toml`: an entry (track bridge, by "fleet", this task).

## Done when

- `projects/bzip2/bridge/verify.sh` and `projects/bzip2/bridge/tests/run-library.sh` pass.
- The theorems, tests and documentation above are in place.

## Files

This task may add and change only (`*` crosses directories): `projects/bzip2/bridge/*`,
`projects/bzip2/trial/toolchains.md`, `projects/bzip2/trial/interventions.toml`.
