# Pilot: `BZ2_hbAssignCodes` as x86-64 machine code

Every other track has proved this function (`huffman.c`; 45 instructions here, two nested loops, one
array read and one written). Prove it on the amd64 track with the call contract that
`bzip2/toolchain/amd64-call-contract` added (`projects/bzip2/amd64/AGENTS.md`). The result decides
whether to build a decompiler for this track, so what it cost matters as much as the theorem.

## What to prove

L2: called with valid arrays and lengths, the function returns, keeps what the ABI says, and leaves in
`code` what the Oracle function in `trial/oracle-map.tsv` gives, with every other byte outside its
stack unchanged. `prooflib/fn/BZ2_hbAssignCodes/` and `bridge/fn/BZ2_hbAssignCodes/` have the loop
invariants and preconditions: start from them. An honest L1 is accepted, with `blocked` saying what
stops L2.

Add the instruction rules it needs to the shared module, including loads and stores with scaled
indexes, stated for any register, address and value.

## Measurements, in the record's `notes`

- lines of proof for the rules that other functions can reuse, and for this function alone;
- how long the function's proof takes to check, and its peak memory;
- which steps were mechanical and would be a decompiler's or a tactic's work, and which needed an idea;
- of the instruction forms in the other 61 listings, how many have a rule now and how many do not.

## Done when

- The verify command passes, with the record at L1 or higher and the measurements in it.

## Files

Only the paths in this task's `task.toml`. Do not change the contract; if it is wrong, stop and say how.
