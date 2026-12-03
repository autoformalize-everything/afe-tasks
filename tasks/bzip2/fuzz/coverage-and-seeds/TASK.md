# Fuzz: a coverage report, and OSS-Fuzz's seed inputs

Two things that tell us, and improve, how much of libbz2 the fuzzers reach.

## A coverage report

Add `projects/bzip2/fuzz/coverage.sh TARGET [CORPUS_DIR...]`: it builds libbz2 from
`upstream/*.c` with `-fprofile-instr-generate -fcoverage-mapping` (out of tree, under
`fuzz/build/coverage/`; only libbz2 instrumented, so the report is about the C library and not
the oracle or the harness), links the harness `TARGET` (`decompress`, `compress`, `stream_vm`
or a unit harness, named as `run.sh` names them) against it, replays its seed directories and
the given corpus directories once (`-runs=0`), merges the profiles with `llvm-profdata` and
prints `llvm-cov report` for the files in `upstream/`: per file, line and branch coverage, and
a total. The image has clang 14, `llvm-profdata` and `llvm-cov`. With no corpus directory it
replays the seeds only; it must finish in a minute on them. Document it in
`projects/bzip2/fuzz/README.md`.

## OSS-Fuzz's seeds

OSS-Fuzz seeds its bzip2 decompression target with the `.bz2` files under 100 kB from the
bzip2-tests collection (`oss-fuzz/projects/bzip2/build.sh`, upstream at
`https://sourceware.org/git/bzip2-tests.git`). Import them, at commit
`5f31d0d2ef548f5232e1806796817f8e342ff63f`, into `projects/bzip2/fuzz/corpus/bzip2-tests/`:

- the `*.bz2` and `*.bz2.bad` files under 100 kB, keeping each source directory (`lbzip2/`,
  `go/compress/`, ...) and its `README` and license files beside them: the collection mixes
  licenses (Apache 2.0, Ms-PL, BSD, GPLv3), and each file stays with its own;
- a `README.md` there: the source URL and commit, the selection rule, and how to redo it.

Not under `corpus/seed/`: `fuzz/make_seeds.py` deletes and rewrites that directory. Make
`run.sh` read `corpus/bzip2-tests/` too, for the `decompress` target, as a second seed
directory (libFuzzer reads directories recursively), and say so in the README.

Then measure what the import buys: report `coverage.sh decompress` on `corpus/seed` alone and
with `corpus/bzip2-tests` (the total and each file's line and branch coverage), in your result
and in a short table in the README. If some files add nothing, keep them anyway (they are
small and are libbz2's own regression inputs), but say which.

The standing fuzz campaigns are configured outside this repository and get the new seed
directory after this task. Fixing disagreements the new seeds expose is not this task's job:
report each kind under followups, with its input name and the C lines that decide it.

## Done when

- `sh projects/bzip2/fuzz/coverage.sh decompress` prints the per-file report and exits 0, and
  `fuzz/run.sh decompress 60 -runs=0` passes over the new seeds (the task's verify runs both).
- Your result has the coverage table, seeds alone and with the import.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/fuzz/coverage.sh`
- `projects/bzip2/fuzz/corpus/bzip2-tests/*`
- `projects/bzip2/fuzz/run.sh`
- `projects/bzip2/fuzz/README.md`

## Ground rules

Read "The Lean formalization" in `projects/bzip2/README.md` and all of `projects/bzip2/STYLE.md`
first; reviewers hold the change to exactly those rules and this task. Behaviour is the vendored
bzip2's: the C sources in `projects/bzip2/upstream` (commit f5dfc96: 1.0.8 plus later fixes), documented in
`projects/bzip2/docs/surface-area.md`. Cite them as `file.c:LINE` or `file.c:FROM-TO`, and read
the lines before you cite them. Build C code out of tree.

Change only the files listed under "Files" above: add your own modules, import what you need
directly, and leave everything else alone, in particular `projects/bzip2/upstream`, `projects/bzip2/tools/`,
`projects/bzip2/checks/` and the root modules.

`projects/bzip2/tools/verify.sh` must pass; it runs named stages (`packages sources build style axioms lint test`),
and after a failure you can rerun one: `projects/bzip2/tools/verify.sh style`. Quote its `verify: ...` lines in your
result's summary.
