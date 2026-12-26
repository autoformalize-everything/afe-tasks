# push-vm: do not compare what the oracle does not model in the 19 skipped chunks

`push_vm_diff` compares libpng's trace with the oracle's. The oracle skips the content of 19 ancillary chunks
(`docs/PLAN.md`, "The VM", "Normalisation"; the list of what it leaves out is in `oracle/Png/Oracle/Dispatch.lean`,
"The handlers that are `handleSkipped`"). The harness drops libpng's warnings about them by the text's prefix, `sPLT: ` and
so on. That is not enough, and a minute of fuzzing reports three mismatches that are no bug in libpng or the oracle:

- some of those handlers warn without the prefix, such as `sPLT chunk has bad length` (`pngrutil.c:1635`), and so do
  some of the `png_set_*` functions they call (`pngset.c`);
- with `SETBENIGN 0` their benign errors are errors, such as `zTXt: unknown compression method`, and the oracle goes on.

The three inputs, in base64 (findings `differ in an error`, `differ in a warning`, `the oracle's trace ends early`):

```
SQQEBAEFAAEFAAEFAAEFAAENAAEFAAEFAAEFAAEFAAEFAAEFAAEFAAEFAAEFAAEFAAEFAAEFAAUABQABAQEFAQAABQEFAAEFAACJUE5HDQoaCgAAAA1JSERSAAAACAAAAAUIAAAAAF368okAAAA0elRYdElENgAAAAAAAAABCwsLCwsLCwsLCwsLCwsLCwsLCwslCwsLCwsLCwsLCwv4AAAAAElEQVQwrwYeAAAABUlEQVR4AQEGAGoKWBMAAAAASURBVDWvBh4AAAAESURBVPn/ABCyYpqjAAAACElEQVQgADBAAXYAoQKmgMwAAAALCwtbQFBgcICQoAJQYHCAkKBQ8gFG
BQQEBAIAiVBORw0KGgoAAAANSUhEUgAAAL8AAAACCAAAAABX3VL4AAAADHNQTFQ6IAAAQQwMDAwMDAwMCAAAAABX3XRlIAUEZGF0
BQQEBAIAiVBORw0KGgoAAAANSUhEUgAAAL8AAAACCAAAAABX3VL4AAAAHHNQTFQAAAC/AAAAAggAAAAAV91S+AAAABxpVFh0AAAAAAAAAAAAAARnQU1B/96wjwv8AAAw8AT///8=
```

## What to change

1. **Warnings, libpng's side.** In `vm.c`, drop a warning raised while libpng is processing one of the 19 chunks,
   whatever its text. `png_ptr->chunk_name` says which chunk that is (`vm.c` includes `pngpriv.h`). It keeps its value until the
   next chunk header is read, so check in the source that no warning about something else is dropped with it. The
   oracle's side can keep its prefix filter.
2. **Errors.** Call an error *unmodelled* if it is raised while one of the 19 chunks is processed and only one side
   can reach it, because the oracle does not model the chunk's content. When one side's next event is an unmodelled error and the other side's next event is not the same,
   the comparison ends there without a finding: everything before it has been compared, and what follows (with `RESUME`, for
   example) is outside the oracle's model. If the events are equal, the comparison goes on.
   An error the oracle does mirror stays compared. At least `CRC error` must; for each other message you exempt or
   keep, go by what `Dispatch.lean` says the two sides do. One trap it names: when libpng rejects a chunk's content
   it does not count the chunk as seen, so a later `duplicate` can come from the oracle alone.
3. **The texts.** Bring "Normalisation" in `docs/PLAN.md` and the comments of `vm.h`, `push_vm_diff.c` and `PushVm.lean` in
   line with the new rule. In `docs/PLAN.md` change nothing else.
4. **Seeds.** Add the three inputs to `fuzz/seeds/push_vm/`, and one for each kind of case the rule treats differently
   that they do not cover.

How `vm_run` tells the harness which events are unmodelled is your choice. Do not widen the rule to make a finding go
away: skipping every input that contains one of the 19 chunks, or every program with `SETBENIGN 0`, is not a fix.
The oracle is not to be changed.

## Done when

- The three inputs run without a finding.
- `projects/libpng/fuzz/run.sh push_vm 300 -fork=4 -ignore_crashes=1 -max_len=2048` has run on the final code (without
  `-fork` it stops at the first finding). The summary quotes its last status line and every
  distinct `AFE-FUZZ:` line. None comes from the content of a skipped chunk. Any other is a real finding: it does
  not block this task; give its input in base64 under `followups` and say which side looks wrong.
- The harness still catches mismatches. With throwaway changes, not committed, it reports each of these, and the summary
  gives the line it printed: a wrong byte in an oracle row that follows a skipped chunk; an oracle that ignores a
  CRC error in a skipped chunk under `SETCRC` with the error action; an oracle that drops a warning about tRNS.
- The verify command passes.

## Files

This task may add and change only (`*` crosses directories):

- `projects/libpng/fuzz/vm/*`
- `projects/libpng/fuzz/unit/push_vm_diff.c`
- `projects/libpng/fuzz/ffi/Png/Ffi/Unit/PushVm.lean`
- `projects/libpng/fuzz/seeds/push_vm/*`
- `projects/libpng/docs/PLAN.md`

`projects/libpng/fuzz/README.md` describes the harnesses. Cite libpng as `file.c:LINE` after reading the lines.
