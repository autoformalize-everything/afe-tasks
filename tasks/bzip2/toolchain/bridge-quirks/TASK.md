# Setup: quirks (UB defined on purpose) and stack bounds for the bridge track

The bridge track (`projects/bzip2/bridge/`; read its `README.md`, `AGENTS.md` and `RECIPES.md`,
then `projects/bzip2/trial/README.md` and `CONTRACT.md`) has a strict memory model
(`Bzip2/Bridge/Semantics.lean`, task `bzip2/toolchain/bridge-strict-memory`): the semantics
stops with `Stop.ub` wherever C11 leaves behaviour undefined, and in a few places where it is
stricter than C.

Sometimes the right result is "yes, this is UB in C, but it is reasonable to have it defined
in this specific case": every compiler defines it the same way, and a proof that assumes so
says something useful. This task adds **quirks**: named, opt-in definitions of specific UB.
The semantics stays strict by default; a theorem that relies on a quirk names it in its
statement, so no result can lean on one without saying so. The UB itself is still recorded
as UB (`trial/bugs.toml`); the quirk says what the result is if one accepts the definition.

## The mechanism

- `structure Quirks` in its own module (`Bzip2/Bridge/Quirks.lean`, imported by the
  semantics), one `Bool` field per quirk, every field `false` by default. `Quirks.strict` is
  the default value. `Env` gets a field `quirks : Quirks`; theorems quantify over it like the
  rest of `Env`.
- Each field's doc string gives: the C clause whose UB it defines; exactly what it defines and
  how; why that definition is reasonable (what compilers do, what WG14 proposals say); the
  libbz2 code that motivated it (`file:line`), and the `trial/bugs.toml` entry for that UB.
- A quirk only turns one specific UB into a result. With every quirk off the semantics is
  exactly the strict one. So every theorem that does not name a quirk, whose preconditions
  already exclude the UB, holds for every value of `E.quirks`: never add `E.quirks =
  Quirks.strict` or a quirk `= false` as a hypothesis. If such a theorem breaks, its proof
  quantified over the quirks in a way it should not: fix the proof.
- A theorem that relies on a quirk has a hypothesis `E.quirks.<name> = true`, one per quirk it
  needs, and no other assumption about the quirks.
- A `Stop.ub` that a quirk would define says so in its message (for example "comparison of a
  pointer to an object whose lifetime ended (C11 6.2.4p2; defined under quirk cmpDeadPtr)"),
  so a run that stops there points at the quirk.
- Results records get an optional field `quirks`: the names of the quirks any of the record's
  theorems needs, `[]` or absent if none. `tools/check_task.py` checks that every name is a
  field of `Quirks`, and that the record lists exactly the quirks its theorems' statements
  mention (the constants of their statements, as it already reads them). A record lists its
  strict theorems first; its `level` is the strict theorems' level, and the quirk theorems are
  extra results, never a substitute for the strict ones.
- Who adds a quirk: a setup task, by the user's decision. A function task never adds one. If a
  function task meets UB it thinks a quirk should define, it proves the strict theorem with
  the narrower precondition, records the UB in `trial/bugs.toml`, and proposes the quirk in the
  record's `followups`. Say this in `bridge/AGENTS.md`.

## The first quirk: `cmpDeadPtr`

libbz2 compares a dead pointer when it is misused. `BZ2_bzCompressEnd` checks that the
state's back-pointer is the stream it was given (`if (s->strm != strm)`, `bzlib.c:474`; the
same check is at `bzlib.c:414`, `815` and `868`, in `BZ2_bzCompress`, `BZ2_bzDecompress` and
`BZ2_bzDecompressEnd`). Called on a copy of a `bz_stream` whose original was freed, that
comparison is UB (C11 6.2.4p2: the pointer's value became indeterminate), so the strict
theorem needs the original to be live (`Usable m owner`). Compilers compare the addresses,
and WG14 has proposals to drop this rule ("pointer zap", N2369). On that reading the call
returns `BZ_PARAM_ERROR`, unless the allocator has put the copy at the very address of the
dead original: then the check passes and the call goes on.

- With `E.quirks.cmpDeadPtr = true`, `ptrEq` and `ptrNe` accept a pointer into an object whose
  lifetime ended and compare addresses: the address of `.mem b o` is its object's address plus
  `o`, as `ptrtoint` computes it (but without `ptrtoint`'s other checks). A dead pointer is
  unequal to null and to a function pointer. Equality of two usable pointers does not change
  (provenance and offset, as today); only a comparison with a dead pointer looks at addresses.
- Everything else stays UB on a dead pointer whatever the quirks: a relational comparison,
  `ptrtoint`, a dereference, arithmetic, a call, `free`, an argument of an external function.
  A pointer without provenance or an invalid one (changed in place) stays UB in every use but
  copying, comparisons included.
- A dead object's address may equal a live object's: an allocator reuses freed memory. The
  layout today (`Env.addr`, a bump layout in which every allocation, dead ones included,
  reserves fresh addresses) rules that out, so under it the quirk could never make a dead
  pointer equal a live one, and the lemma below would be vacuous. Change the layout so that a
  new object may take addresses of dead ones: for example, each object gets its address when
  it is allocated, chosen by the `Env` (a placement function, kept in the object), subject only
  to what C guarantees among the objects live at that point (nonzero, aligned to 16, within the
  64-bit space, no overlap, and the gap that excludes adjacency under C11 6.5.9p6). Theorems
  quantify over every placement that meets that, so they hold however the allocator reuses
  memory; the differential test and the examples may use the bump layout as one such
  placement. Nothing in the semantics or in a theorem's hypotheses may rule reuse out, and the
  documentation of the layout says that its guarantees are about live objects. The layout
  change may need a proof to change where it used the bump layout's addresses (`ptrtoint`, the
  difference of two pointers into one object): its level stays as it is, and its statement
  changes only as "The stack" below says.

For every function whose results record narrowed a precondition only because a dead-pointer
equality is UB (at least `BZ2_bzCompressEnd`; check the other records), keep the strict
theorem as it is and add, under `E.quirks.cmpDeadPtr = true`:

- an owner pointer into a dead object whose address differs from the stream's: the function
  returns `BZ_PARAM_ERROR` and leaves memory as it was;
- a lemma for the case the quirk lets through: the dead owner's address equals the stream's,
  so the check passes. State what the function then does (for `BZ2_bzCompressEnd`, which
  objects it frees), so the result shows the hazard, not hides it.

The record lists `quirks = ["cmpDeadPtr"]`. The `trial/bugs.toml` entry for this UB (the
strict-memory task adds it; add it here if it is missing) names the quirk.

## The stack

The layout covers stack objects too: the `trial/bugs.toml` case includes a `bz_stream` on the
stack whose frame has returned, and a later frame's locals may take its address. Once `alloca`
picks an address in the finite 64-bit space under C's guarantees, it can fail, and no theorem
says how much stack it needs. So the stack becomes a resource that every theorem states, as a
bound: "calling this function allocates at most X bytes of stack".

- **Stack use.** `Mem.stackUse m`: the bytes the live stack objects of `m` take, each as the
  layout reserves it (its size rounded up to 16, plus the gap). `Env` gets `stack : Nat`, the
  bytes available to stack objects: what is left of the thread's stack. The placement must give a
  legal address (`Placement.Guarantee`) to every allocation of `n` bytes that keeps `stackUse`
  within `E.stack` (`StackRoom E m (Mem.reserve n)`) in a memory with room in the address space
  (`Placement.Room E m n`), however the heap's blocks lie within that room. This is a lemma
  about the placement; the function theorems do not take `Placement.Room`. Heap allocation is
  unchanged (`malloc` may return null).
- **Running out.** An `alloca` that would take `stackUse` past `E.stack` stops with a new
  `Stop.stack`, a resource stop like `Stop.fuel`, never `Stop.ub`: running out of stack is not a
  property of the program's values, and C does not define it.
- **`StackRoom E m X`**: `stackUse m + X ≤ E.stack`.
- **The bound.** Every function that a results record's theorem runs gets
  `<f>_stack : ∀ E m args fuel, StackRoom E m X → ...`, with `X` a numeral and no other
  hypothesis (but the one "Calls" below allows). On every input, UB included, the run does not
  stop with `Stop.stack`. When it
  returns, `stackUse` of the final memory is that of `m`: the frame's objects are dead. As the
  statement quantifies over `E.stack`, this says the run never takes more than `X` bytes beyond
  what was in use at the call. libbz2 has no recursion and no variable-length arrays, so `X` does
  not depend on the input; if some function's use does, stop and report it.
- **Calls.** `E.call` is arbitrary, so a function that makes calls cannot bound its stack
  without assuming the callees' bounds. Its `_stack` theorem, and only its, takes exactly one
  more hypothesis, `E.CallsFit B`: `B` lists each function it calls with that callee's bound, as
  numerals (`[("BZ2_bz__AssertH__fail", 0), ("fgetc", 0)]`). `CallsFit` says: a call of `f`, for
  `(f, Y)` in `B`, made with `StackRoom E m Y`, never stops with `Stop.stack`, and when it
  returns the live stack objects are the ones it started with. Bounds in `B`:
  - a library function: its own `_stack` bound. A lemma shows that the callees' `_stack`
    theorems give `CallsFit` when `E.call` runs the lifted library, so the bounds compose.
  - an external function (libc): 0, since it makes no objects of the semantics;
  - an indirect call (`callInd`, for example the allocator callbacks `bzalloc` and `bzfree`):
    one entry that covers every target, with the bound the theorem assumes for them, 0 for the
    callbacks today. The README says this is an assumption about user code.

  The caller's `X` is its own frame plus the largest `Y` in `B`, the least such number.
  `tools/check_task.py` checks that `B` names exactly the functions `Lifted.lean` calls, and
  that each library callee's `Y` is that callee's `stack`. Say all this in `RECIPES.md`. The
  branch of the earlier attempt has `CallsFit` for callees of bound 0 only; generalize it, so
  that a caller of `BZ2_hbMakeCodeLengths` (bound 5216) can state its bound.
- **Tight.** Each function's `Example.lean` shows that `X` is the least bound: run on some
  input with exactly `X` bytes of room, the function ends as specified (it returns, or stops
  as its specification says, as `BZ2_bz__AssertH__fail` does with `exit(3)`); for `X > 0`, with
  16 bytes less room it stops with `Stop.stack`. For `X = 0` the run with no room is enough.
- **The existing theorems** gain one hypothesis, `StackRoom E m X` with their function's `X`,
  which is what makes every `alloca` succeed. Where a postcondition gives the final memory
  exactly, the stack objects the run allocated carry the addresses the placement gave them,
  dead after the return, in place of fixed ones. Nothing else in a statement changes: every
  other hypothesis, every conclusion a caller can see, and the level stay as they are. The
  revised theorems hold for every placement that meets C's guarantees, reuse included.
- **Records** get a field `stack = X` (bytes, the semantics' bytes). `tools/check_task.py`
  checks that a record at L1 or above has it, that it is the numeral in `<f>_stack`, and that
  each of the record's theorems takes `StackRoom` with that number (a test of the check, in the
  way the track tests its other checks). From now on a function task proves `<f>_stack` with its
  theorems: say so in `AGENTS.md`.
- **Names.** Where Mathlib's naming linter rejects a function's C name (the `__` of
  `BZ2_bz__AssertH__fail`), the `_stack` theorem uses the stem its other theorems use
  (`assertHFail_stack`), and `tools/check_task.py` maps it; no linter is switched off.
- These are bytes of the semantics' objects, not of the machine stack: a compiled frame also
  holds saved registers and spills, and can drop objects that live in registers. `README.md`
  says so.

## Tests

- In `bridge/tests/Rules.lean`, for `ptrEq` and `ptrNe`: a dead pointer with the quirk off (UB,
  and the message names the quirk) and on (a result); on, a dead pointer whose address equals
  a live one's (equal) and one whose address differs (unequal); on, a dead pointer compared
  relationally, converted with `ptrtoint`, dereferenced and passed to an external function
  (UB); on, a pointer without provenance and an invalid one compared (UB).
- In each such function's `Example.lean`: the run with a dead owner, with the quirk off (UB)
  and on (both address cases).
- In `bridge/tests/Rules.lean`, for `alloca`: success within `E.stack`, `Stop.stack` past it,
  a stack object that takes a dead frame's address under a reusing placement, and `stackUse`
  back to its old value after a frame returns.
- `tools/check_task.py`: a record whose theorem needs a quirk it does not list fails, as does
  one listing a quirk no theorem needs or one that is not a field of `Quirks` (a test of the
  check, in the way the track tests its other checks).

## Documentation

- `bridge/README.md`: a section "Quirks": what a quirk is, that every theorem without one is a
  result about strict C, and a table of the quirks (name, the UB it defines, the definition,
  why, the code that needs it, the bugs.toml entry).
- `bridge/AGENTS.md`: how a function task states a quirk theorem and its record, and that it
  never adds a quirk itself.
- `bridge/README.md`: a section "The stack": the budget, `Stop.stack`, `StackRoom`, the
  `_stack` theorems, and a table of each function's `X`.
- `trial/toolchains.md`: the bridge scorecard's memory-model cell names the quirks and the stack
  bounds.
- `trial/interventions.toml`: an entry (track bridge, by "fleet", this task).

## Done when

- `projects/bzip2/bridge/verify.sh` and `projects/bzip2/bridge/tests/run-library.sh` pass.
- The mechanism, the quirk, the stack bounds, the theorems, tests and documentation above are
  in place.

## Files

This task may add and change only (`*` crosses directories): `projects/bzip2/bridge/*`,
`projects/bzip2/trial/toolchains.md`, `projects/bzip2/trial/interventions.toml`,
`projects/bzip2/trial/bugs.toml`.
