# The Oracle for the stdio layer: one file at a time

The 17 functions of libbz2's stdio layer (`bzlib.c:906-1241`, `1386-1569`) have no Oracle function, so the bridge
track can prove them safe but not correct. Write that Oracle, over the streaming one (`Bzip2.Oracle.Stream`).

## The model of I/O: local and deterministic (the user's decision, 2026-12-26)

A `FILE` is a value, and each C library call is a function on it. There is no filesystem, no table of open
files, no other process and no time. Do not add any.

**`File`** has:

- for input: the bytes, the position, and optionally the offset at which reading fails;
- for output: the bytes accepted so far, and a script with one entry for each coming output call
  (`fwrite`, `fflush`): how many bytes it accepts and whether it fails. When the script is used up, calls succeed;
- the error flag. Nothing in the library clears it.

**The calls**, as C11 7.21 has them: `ferror`, `fgetc`, `ungetc` (only of the byte just read), `fread` (short only at the end
of the input or on an error), `fwrite` (short only on an error), `fflush`. A write error may show only at a later
call, because C buffers: the script must be able to say so. `fclose` ends the file; the library ignores its result.

**Opening:** `bzopen_or_bzdopen` gets a `Host`: the files `stdin` and `stdout` name, and the result of the one
`fopen` or `fdopen` it may make (a `File`, or none). The path matters only for whether it is empty.

## The functions

In namespace `Bzip2.Oracle.Stdio`, on a **`Handle`** (a `bzFile`, `bzlib.c:892-902`): the `File`, whether it writes, the
stream's state, the input read and not yet used, and `lastErr`. Use these names, which other tasks cite:

| C | Oracle |
|---|---|
| `myfeof` | `File.atEof` |
| `BZ2_bzReadOpen`, `BZ2_bzRead`, `BZ2_bzReadGetUnused`, `BZ2_bzReadClose` | `readOpen`, `read`, `readGetUnused`, `readClose` |
| `BZ2_bzWriteOpen`, `BZ2_bzWrite`, `BZ2_bzWriteClose64`, `BZ2_bzWriteClose` | `writeOpen`, `write`, `writeClose64`, `writeClose` |
| `bzopen_or_bzdopen`, `BZ2_bzopen`, `BZ2_bzdopen` | `openMode`, `bzopen`, `bzdopen` |
| `BZ2_bzread`, `BZ2_bzwrite`, `BZ2_bzflush`, `BZ2_bzclose`, `BZ2_bzerror` | `bzread`, `bzwrite`, `bzflush`, `bzclose`, `bzerror` |

Each returns the code it stores in `*bzerror`, its result, and the new `Handle` (or none once closed), with the live
allocations as `Alloc` counts them. They must be total: no `partial def`, since proofs unfold them. Follow the C where
it is surprising. For example:

- `myfeof` takes a failed read for the end of the file, so `BZ2_bzRead` can report a read error as
  `BZ_UNEXPECTED_EOF` (`bzlib.c:908-909`, `1192`, `1207-1209`);
- `BZ2_bzWriteClose64` skips finishing the stream when `lastErr` is not `BZ_OK`, and still returns `BZ_OK`;
- `BZ2_bzclose` closes a second time with `abandon` when the first close fails, and never closes `stdin` or `stdout`.

What C leaves undefined is outside the model: say so in the header (a null handle where the C reads through it; a read
after a decoding error, as in `trial/oracle-map.tsv`'s row for `BZ2_bzDecompress`).

## Tests and the map

- `#guard`s in `tests/Bzip2/Test/Stdio.lean`: a round trip in several chunk sizes, trailing bytes given back by
  `readGetUnused`, a truncated file, a read error in the middle, a short write, an error that shows at `fflush`, each
  error code the layer can return, and the mode strings.
- `trial/oracle-map.tsv`: fill in `oracle`, `fit` and `notes` for the 17 rows, and change no other row.

## Done when

- `projects/bzip2/tools/verify.sh` passes.
- The header of `Stdio.lean` says what is modelled, what is not, and why each assumption about C's stdio is allowed.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/oracle/Bzip2/Oracle/Stdio.lean`
- `projects/bzip2/oracle/Bzip2/Oracle/Stdio/*`
- `projects/bzip2/tests/Bzip2/Test/Stdio*.lean`
- `projects/bzip2/trial/oracle-map.tsv`

## Rules

Read "The Lean formalization" in `projects/bzip2/README.md` and all of `projects/bzip2/STYLE.md` first. The C in
`projects/bzip2/upstream/` decides every detail; cite it as `file.c:LINE` after reading the lines.
