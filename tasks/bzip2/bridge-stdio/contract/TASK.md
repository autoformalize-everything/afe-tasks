# The bridge's contract for C's stdio

The stdio functions call `fread`, `fwrite`, `fgetc`, `ungetc`, `ferror`, `fflush`, `fclose`, `fopen` and `fdopen` through `callExt`.
State once, in `Bzip2/Bridge/Stdio.lean`, what is assumed of them, against `Bzip2.Oracle.Stdio.File`. Seventeen functions will rest on it.

## The contract

- **`Holds f F m`**, a predicate the environment supplies: in memory `m`, the stream pointer `f` stands for the `File` `F`. The bridge
  has no state but memory, so a file's state lives there too, in regions that belong to the C library (its *footprint*).
- **One clause for each call**: from memory where `f` holds `F`, it returns what the model returns, leaves memory where `f` holds the
  model's next file, and changes nothing outside the footprint and the bytes `fread` delivers. A write to memory outside the footprint
  keeps `Holds`. The footprint is apart from the caller's buffers and the library's objects.
- **Two files at once** (`stdin` and `stdout`): a call on one keeps the other.
- **`fopen`, `fdopen`**: the `Host`'s result, called with the mode string the C builds (`"rb"` or `"wb"`). A new file's footprint is fresh.
- **`strcat`, `strcmp`, `__ctype_b_loc`** (`bzlib.c:1414-1424`): what C11 says of the strings and digits the library uses them on.
- What each needs of its arguments: usable pointers, and defined bytes for `fwrite`.

Assume nothing that a real C library does not give. In particular, do not assume where `FILE` objects are or what they contain.

## What to prove

1. **It can be met.** Give a concrete environment, with the file's state in memory, and prove that it meets every clause. Without this,
   the seventeen theorems could be about nothing.
2. **`myfeof` to L2.** It is at L1 with its own assumptions (`Callees` in `fn/myfeof/Spec.lean`). Derive them from the contract, prove
   it against `Bzip2.Oracle.Stdio.File.atEof`, and give `Spec` in those terms. `BZ2_bzRead` is its only caller. Keep `linked_spec`
   (`Bzip2/Bridge/Linked/myfeof.lean`) building.

`README.md` and `AGENTS.md` get a short section: what the contract assumes, and how a function's proof uses it.

## Done when

- The verify command passes and `results/myfeof.toml` says L2.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/bridge/Bzip2/Bridge/Stdio.lean`
- `projects/bzip2/bridge/Bzip2/Bridge/Stdio/*`
- `projects/bzip2/bridge/fn/myfeof/*`
- `projects/bzip2/bridge/results/myfeof.toml`
- `projects/bzip2/bridge/README.md`
- `projects/bzip2/bridge/AGENTS.md`
