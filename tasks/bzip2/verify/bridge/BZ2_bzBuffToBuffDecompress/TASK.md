# Verify `BZ2_bzBuffToBuffDecompress` on the `bridge` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take
`BZ2_bzBuffToBuffDecompress` (`bzlib.c:1302-1351`) to L3, and to L4 for the `BZ_OK` case if the
theorems named below chain.

- **Oracle function:** `Bzip2.Oracle.Stream.Decompress.run` (part), as
  `run small source [(sourceLen, *destLen)]`: Init, one call, End. The C maps `BZ_OK` to
  `BZ_UNEXPECTED_EOF` (`avail_out > 0`) or `BZ_OUTBUFF_FULL`, and sets `*destLen` on success.
- **Library callees:** `BZ2_bzDecompressInit`, `BZ2_bzDecompress`, `BZ2_bzDecompressEnd`, each
  through its `Spec`. Their allocator callbacks are `default_bzalloc` and `default_bzfree`.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/bridge/AGENTS.md`
first.

## Where this stands

`BZ2_decompress`'s contract did not say that the block arrays can be freed, which put this task on hold.
`bzip2/bridge-decompress/owned-blocks` fixed that, errors included. Continue from this task's pull
request: steps 1 and 2 and the parameter error are done there, and `readStream_of_streamEnd` shows that
the theorems of step 4 chain. `Heap.lean` and `Teardown.lean` need small changes for the new contract.
Next is step 3.

## Step 1: a `Spec` for `default_bzfree`

`default_bzfree` is proved at L1 but has no `Spec.lean`, and L3 may assume nothing else about it.
For this task you write it, in `fn/default_bzfree/`, in the style of `fn/default_bzalloc/Spec.lean`,
with an `entry_spec`. This is an exception to the rule in `AGENTS.md` that a callee's spec is left to
its own task.

## Step 2: one contract for `malloc` and `free`

State once what is assumed of the external `malloc` and `free`, and derive from it what each callee
asks for:

- `Allocation.Call`, `Room` and `Matches` for `BZ2_bzDecompressInit`;
- `AllocationCalls` and `HeapApart` for `BZ2_bzDecompress` (the bytes the allocator may change, `heap`, are none);
- `TeardownSpec` for `BZ2_bzDecompressEnd`, for each combination of workspaces that can exist.

Allocations succeed (`failAt = none`): that is an accepted precondition. Show that the contract can
be met: a lemma that `Libc.extAt` gives it wherever its placement is valid.

## Step 3: the function

1. `BZ_PARAM_ERROR` (`bzlib.c:1313-1317`): nothing is written.
2. Init, the four assignments, the one call, then End on every path, errors included. Every
   allocation is freed.
3. The result, by the Oracle's status: the return code; on success `*destLen` and the bytes at
   `dest`. On the other paths `*destLen` is unchanged. Nothing outside `dest`'s `*destLen` bytes and
   `*destLen` itself changes in the caller's objects.

The preconditions are the API's: `dest` has room for `*destLen` bytes, `source` has `sourceLen`
readable bytes, `destLen` points to an `unsigned int`, and the three do not overlap. `sourceLen = 0`
and `*destLen = 0` are covered. The constant tables are as `Globals.lean` has them. `verbosity < 2` is
allowed if `BZ2_bzDecompress`'s `Spec` needs it.

## Step 4: L4, if it chains

For `BZ_OK`, `Bzip2.Proofs.StreamInvariance.decompress_chunks` gives `decompressStream source`, and
`Bzip2.Proofs.Decompress.Stream.sim_decode` (`proofs/Bzip2/Proofs/Decompress/Stream.lean`) relates the one-stream decoder to
`Bzip2.Spec.Format.readStream`. If they chain, add a theorem that when the C returns `BZ_OK`, the
bytes at `dest` are what `readStream` gives for `source`. Nobody has checked that they do. If not,
stop at L3 and say in `blocked` which lemma is missing. Do not add to `proofs/`.

The function decodes the first stream only and ignores what follows it, so do not claim
`Spec.Format.Decodes`, which is about the whole input.

## Progress

A finished step is a good `partial`: commit it, and say which step is next. An attempt that adds no
new theorem reports `failure` and commits nothing. If the `Spec` of `BZ2_bzDecompress` or
`BZ2_decompress` lacks something you need, strengthen it here, without weakening a conclusion or adding a hypothesis. A gap that cannot be
closed inside the files below is `spec_broken`, naming the goal.

## Done when

- `projects/bzip2/bridge/check-task.sh` passes for `default_bzfree`, `BZ2_decompress`,
  `BZ2_bzDecompress` and `BZ2_bzBuffToBuffDecompress`.
- `projects/bzip2/bridge/results/BZ2_bzBuffToBuffDecompress.toml` records the level proved, every
  precondition of the top theorem in words, `terminates = true`, and what stops the next level.
- `fn/BZ2_bzBuffToBuffDecompress/` has `Spec.lean` and `Stack.lean`, as `AGENTS.md` asks.

A lower level honestly recorded is accepted. A statement weakened to reach a level is not.

## Files

This task may add and change only (`*` crosses directories), and never a `Lifted.lean`:

- `projects/bzip2/bridge/fn/BZ2_bzBuffToBuffDecompress/*`
- `projects/bzip2/bridge/results/BZ2_bzBuffToBuffDecompress.toml`
- `projects/bzip2/bridge/fn/default_bzfree/*`
- `projects/bzip2/bridge/results/default_bzfree.toml`
- `projects/bzip2/bridge/fn/BZ2_bzDecompress/*`
- `projects/bzip2/bridge/results/BZ2_bzDecompress.toml`
- `projects/bzip2/bridge/fn/BZ2_decompress/*`
- `projects/bzip2/bridge/results/BZ2_decompress.toml`

Everything else stays as it is. Report anything outside these files under followups. The linked-library
theorems (`Bzip2/Bridge/Linked/`) for these functions are a later task.
