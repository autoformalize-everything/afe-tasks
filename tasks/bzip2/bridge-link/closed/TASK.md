# Linking, last step: theorems about libbz2 as a whole

After the tasks before this one, 62 of the 64 functions have a `linked_spec`. This task adds the last two and states
the result for a caller of the library.

## What to prove

1. **`linked_spec`** for `BZ2_bzBuffToBuffCompress`, `BZ2_bzBuffToBuffDecompress`. The check wants all 64.
2. **`Bzip2/Bridge/Closed.lean`**, namespace `Bzip2.Bridge.Closed`: theorems about
   `(Library.link base n).call "BZ2_bzBuffToBuffCompress"` and `"BZ2_bzBuffToBuffDecompress"`, for every `n` from a stated bound on,
   where
   - `base` has `malloc` and `free` as `Libc.extAt` with the default placements, and the globals at
     `globalAddr Globals.all ext`;
   - the memory starts with the library's globals as `globalMem` lays them out, followed by any objects of the caller's. Prove
     the premises about the constant tables (`BZ2_crc32Table`, `BZ2_rNums`, `incs`) from that;
   - the caller's objects end below a stated address, and there is enough stack;
   - what is left are the documented conditions on the arguments: valid buffers that do not overlap, the parameter ranges,
     `verbosity` 0 or 1. If an `fprintf` clause is still needed, it is on `base`.

   The theorems:
   - `compress_closed`: the conclusion of `BZ2_bzBuffToBuffCompress_refines` with its L4 part: after `BZ_OK`, the bytes at `dest` are
     a valid compression of the input;
   - `decompress_closed`: the same for `BZ2_bzBuffToBuffDecompress_decodes`;
   - `roundtrip_closed`: compress with `BZ_OK`, then decompress exactly the bytes produced, from the memory the first
     call left, into a third buffer. If the second call returns `BZ_OK` too, it delivers the input. That it does
     return `BZ_OK` when there is room is not asked: the Oracle has no such lemma yet. Put that under followups.
3. **The hypotheses are not empty**: an `example` or theorem with a concrete `base`, memory and small arguments that meets all of
   those of `compress_closed` and `decompress_closed`.
4. **`tests/Closed.lean`** prints a line `Bzip2.Bridge.Closed.<theorem> axioms: ...` for each of the three and fails on an axiom other than
   `propext`, `Classical.choice` and `Quot.sound`. `tests/run-checks.sh` runs it.
5. **`README.md`**, "Linking proofs": what is proved of the library as a whole, in words a C programmer can follow, and what is still
   assumed or trusted. Remove what is out of date there and in `AGENTS.md`.

Follow the recipe in `AGENTS.md`, "Linking specifications": work callees first, one module
`Bzip2/Bridge/Linked/<f>.lean` per function, each with a theorem `linked_spec`. Its bound is the maximum of the
`entry_spec`'s and the callees' linked bounds, plus one. A callee's `Spec` comes from its `linked_spec`,
never from a hypothesis. Hypotheses about external functions are on `base`.

## Files

This task may add and change only these (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/Bzip2/Bridge/Linked/*`
- `projects/bzip2/bridge/Bzip2/Bridge/Closed.lean`
- `projects/bzip2/bridge/tests/*`
- `projects/bzip2/bridge/AGENTS.md`
- `projects/bzip2/bridge/README.md`
- `projects/bzip2/bridge/fn/*`
- `projects/bzip2/bridge/results/*`

Report anything outside them under followups.
