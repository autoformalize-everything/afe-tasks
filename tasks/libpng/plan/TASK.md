# Plan the libpng formalization

Propose the task tree the fleet will run to formalize libpng: which tasks, in what order, each
writing which files and providing what. A person reviews and merges this PR (the fleet does not:
`merge = "human"`), then copies `plan/` into afe-tasks; so the plan is the whole design, and
`docs/PLAN.md` must let a reviewer judge it without redoing your reading.

## Inputs

- `projects/libpng/README.md` ("The Lean formalization": the three layers) and
  `projects/libpng/STYLE.md`: the rules every task will follow.
- `projects/libpng/docs/surface-area/{read,write,core,types,format}.md` and
  `docs/surface-area.json`: libpng's surface; `format.md`'s list of departures from the standard.
- `projects/libpng/standard/png-3.md`: the PNG standard, W3C Third Edition.
- `projects/libpng/upstream/`: libpng 1.6.59.
- bzip2's formalization as the worked example: `projects/bzip2/` in afe-oss, and its task tree
  in afe-tasks (`tasks/bzip2/`, `tasks/bzip2/fuzz.toml`), which you can read at
  https://github.com/autoformalize-everything/afe-tasks. Copy what worked there (one module per
  task, `checks/` stubs, `Quirks` with a ledger, a stateful VM harness, golden vectors); do not
  copy its names.

## What the plan must contain

The three layers, each held to the next, with the differences between libpng and the standard
shown rather than hidden:

1. **Spec** (`spec/`, `Png.Spec.*`): the standard in Lean, stated for every `Png.Spec.Quirks`.
   At least: the datastream and chunk layout, CRC-32, chunk ordering, `IHDR`/`PLTE`/`IDAT`/
   `IEND`/`tRNS`, scanline layout, the five filters, Adam7, and what image a datastream decodes
   to. A **quirks** task owns `spec/Png/Spec/Quirks.lean`, `docs/DEVIATIONS.md` and the
   witnesses (`tools/check_deviations.py` says the format; `Quirks.strict` is the standard,
   `Quirks.libpng` is libpng), seeded from `format.md`'s departures; other spec tasks take a
   `Quirks` argument where libpng departs.
2. **Decoder** (`decoder/`, `Png.Decoder.*`): an executable decoder written from the standard,
   for every `Quirks`; it imports `Png.Spec.Quirks` and nothing else of the spec. Tasks in the
   order the proofs need them (CRC, chunks, filters, Adam7, the whole decode).
3. **Oracle** (`oracle/`, `Png.Oracle.*`): libpng's reader mirrored in Lean: its state
   (`png_struct`'s `mode`, `flags`, row and zlib state), its chunk handlers and its row
   pipeline, function by function where practical, citing the C it mirrors. Name which reader it
   mirrors first (the progressive reader, `png_process_data`, takes arbitrary input chunking and
   is what the stateful fuzzer drives) and whether the sequential reader follows.
4. **Proofs** (`proofs/`, `Png.Proofs.*`): the decoder meets the spec for every `Quirks`
   (part by part: CRC, filters, Adam7, chunk parsing, then the whole), the quirks' witnesses,
   and as much of "the oracle agrees with the decoder under `Quirks.libpng`" as is in reach,
   part by part (the filters and Adam7 at least).
5. **Fuzzing** (`fuzz/`): a libFuzzer harness comparing libpng with the oracle; a stateful
   bytecode-VM harness driving `png_process_data` with arbitrary chunking, error and warning
   callbacks, `setjmp` recovery and an allocator that checks for leaks; per-function harnesses
   for the internal filter and row routines; and a harness comparing **`Png.Decoder` under
   `Quirks.libpng` with `Png.Oracle`**, so that every difference between the decoder and the
   mirror is found and filed. `plan/fuzz.toml` lists the standing campaigns (the format of
   afe-tasks `tasks/bzip2/fuzz.toml`).
6. **Tests** (`tests/`): golden vectors from `fuzz/corpus/seed/`, `upstream/contrib/pngsuite/`
   and `upstream/contrib/testpngs/`, decoded by libpng, checked against the oracle and the
   decoder in `lake test`.

Decide and say why in `docs/PLAN.md`:

- **Scope of v1.** Decoding, with which transforms (none, or `png_set_expand` and friends),
  which ancillary chunks, which readers. Writing and the simplified API are out unless you argue
  otherwise.
- **zlib.** The decoder and the oracle must inflate `IDAT`. Either a DEFLATE (RFC 1950/1951)
  spec and implementation as their own tasks, or the spec and proofs parameterised over an
  abstract inflate with zlib reached through the FFI in executables and fuzzers. Weigh the
  cost; zlib itself is outside the formalization.
- **How the decoder and the oracle meet:** the shared output type (the decoded image, or the
  error) both produce, so that the comparison harness and the agreement proofs can state
  "equal".
- **Where the departures go:** which of `format.md`'s departures become `Quirks` fields, which
  are libpng configuration (a `pnglibconf.h` choice) and which are bugs (a finding, not a quirk).

## Each task

- `plan/tasks/<id>/TASK.md`: what to define or prove, the module and names, what to cite, and
  `## Done when` and `## Files` sections, written the way afe-tasks `tasks/bzip2/spec/crc/TASK.md`
  is (including its "Ground rules" section, adapted to libpng and to the three layers).
- `plan/tasks/<id>/task.toml`: `priority`, `deps` (as `libpng/<id>`), `paths` (non-overlapping
  across tasks: a module and its directory, `Foo.lean` and `Foo/*`), `verify` (`verify.sh`, then
  `check-task.sh <id>` for a Lean task), and `[agent] effort = "max"` for hard proofs.
- `checks/<id>.lean` for every Lean task: the declarations other tasks import, under their final
  names and types, and the examples that must hold, as bzip2's `projects/bzip2/checks/` does. It
  cannot elaborate until the task is done; it must be what the task's TASK.md promises.

Size tasks for one agent session: one spec module, one proof of one property, one harness.
Prefer more, smaller tasks with clear interfaces to large ones; 30 to 60 is the expected range.

## Done when

- `python3 projects/libpng/tools/check_plan.py --only-plan` passes: the plan's shape, paths,
  deps, checks stubs and `plan/fuzz.toml`; and so does `tools/check_citations.py` (run from
  `projects/libpng`), which checks every citation in `docs/PLAN.md`. The task texts in `plan/`
  are not checked by it: read every line you cite there too.
- `docs/PLAN.md` gives the scope, the zlib decision, the decoder/oracle interface, the departures'
  classification, and a table of every task (id, layer, deps, one line), with a dependency
  diagram.

## Files

This task may add and change only (`*` crosses directories):

- `projects/libpng/plan/*`
- `projects/libpng/checks/*`
- `projects/libpng/docs/PLAN.md`

## Ground rules

Read "The Lean formalization" in `projects/libpng/README.md` and all of
`projects/libpng/STYLE.md` first. Cite the standard as `png-3.md §N` and the C source as
`file.c:LINE`, after reading them. This task writes no Lean module outside `checks/`; it may
build a scratch prototype outside the repository to check that an interface is workable.
