# Fuzz: the stream VM against its Lean model

`projects/bzip2/fuzz/stream_vm.c` checks libbz2 against itself. Make it also check libbz2
against the oracle: run the same program through `Bzip2.Oracle.StreamVM.trace` (task
`bzip2/oracle/stream-vm`) and compare the two traces line by line.

- Export the trace through the FFI (`fuzz/ffi/`: the Lean side and `bzip2_oracle.h`), as the
  other entry points are: the program's bytes in, the lines out.
- `stream_vm.c` keeps its lines as it runs. When its own checks pass, it compares them with the
  oracle's. At the first difference it prints both lines and
  `AFE-FUZZ: stream VM: <op> differs from the oracle (<field>)`, where `<op>` is the
  operation's name and `<field>` the first field that differs (`ret`, `in`, `out`, `crc`,
  `allocs`, or `line` for anything else). Use no numbers, so the fuzz runner groups by it.
- Keep the libbz2-only build: the stream VM must still build and run where the oracle library
  is missing (`build.sh` builds it first today). Choose how: a second program, or a compile-time
  switch. Say which in `fuzz/README.md`.
- Fixing the differences it finds is not this task's job. The fuzz runner files each kind as a
  task once a campaign runs it, and the campaign is added to `tasks/bzip2/fuzz.toml` after
  this task. Report what you saw under followups.

## Done when

- The comparing harness builds and passes on every committed seed:
  `projects/bzip2/fuzz/run.sh stream_vm 60 -runs=0` exits 0 (the task's verify runs it), or the
  comparing program's run, if you made it a second one.
- A 10-minute run is reported in your result: executions, and each `AFE-FUZZ` line it found.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/fuzz/*`
- `projects/bzip2/lakefile.toml` (only if the FFI library needs it)

## Ground rules

Read "The Lean formalization" in `projects/bzip2/README.md` and all of `projects/bzip2/STYLE.md`
first; reviewers hold the change to exactly those rules and this task. Behaviour is the vendored
bzip2's: the C sources in `projects/bzip2/upstream` (commit f5dfc96: 1.0.8 plus later fixes), documented in
`projects/bzip2/docs/surface-area.md`. Cite them as `file.c:LINE` or `file.c:FROM-TO`, and read
the lines before you cite them. Build C code out of tree.

Change only the files listed under "Files" above: add your own modules, import what you need
directly, and leave everything else alone, in particular `projects/bzip2/upstream`, `projects/bzip2/tools/`,
`projects/bzip2/checks/` and the root modules. Unit tests are `#guard`s in the test module named
there.

`projects/bzip2/tools/verify.sh` must pass; it runs named stages (`packages sources build style axioms lint test`),
and after a failure you can rerun one: `projects/bzip2/tools/verify.sh style`. Quote its `verify: ...` lines in your
result's summary.
