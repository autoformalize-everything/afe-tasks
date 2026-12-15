# Verify `BZ2_hbAssignCodes` on the `prooflib` track

Part of the bzip2 verification trial (`projects/bzip2/trial/README.md`). Take `BZ2_hbAssignCodes`
(`huffman.c:152-166`, 15 lines, milestone M1 Huffman) as high as you can, up to
L4.

- **Oracle function:** `Bzip2.Oracle.Compress.Huffman.assignCodes` (exact). Note: code[0..alphaSize) = assignCodes length minLen maxLen, alphaSize = length.size (round 0)
- **Library callees:** none. Their tasks come first; their results records are in
  `projects/bzip2/prooflib/results/`. For L3, use their proved specs, not their code, and meet their preconditions.

Read `projects/bzip2/trial/CONTRACT.md` (sections 3 to 5 and 8) and `projects/bzip2/prooflib/AGENTS.md` first.

## Note after attempt 1

Attempt 1 (afe-oss #120) reached L4, but its check failed because `scripts/prooflib.py` rejected the
`terminates` field. afe-oss #122 fixed that check: it now accepts an optional boolean `terminates`.
This attempt continues from #120 with `master` merged in, so only the check has to be rerun.

## Done when

- `projects/bzip2/prooflib/check-task.sh BZ2_hbAssignCodes` passes.
- `projects/bzip2/prooflib/results/BZ2_hbAssignCodes.toml` records the highest level you proved, every precondition of the top
  theorem in words, `terminates = true` if the proof shows that the function returns, and, below
  L4, a `blocked` that says exactly what stops the next level: a feature the toolchain lacks,
  or the proof that is missing and why it is hard.

A level below L4 honestly recorded is an accepted result. A statement weakened to reach a
level is not, and neither is a precondition that the library's own callers cannot meet.

## Files

This task may add and change only (`*` crosses directories):

- `projects/bzip2/prooflib/fn/BZ2_hbAssignCodes/*`
- `projects/bzip2/prooflib/results/BZ2_hbAssignCodes.toml`

Everything else stays as it is: the C, the track's toolchain and shared library, its scripts,
and other functions' directories. Report anything outside these files under followups.
