# Setup: a call contract for the amd64 track, and its first function

The amd64 track (`projects/bzip2/amd64/`; read `AGENTS.md`, above all "The program logic" and
"Gaps") has libbz2's x86-64 bytes on a formal processor model, but no statement of what a correct
function call is. Its program logic (`X86Demo/ProofInfra` in the model) is about whole processes that
end with `exit_group`. This task adds the contract, proves it sound, and uses it on one small
function.

## The contract

In `Bzip2Amd64/`, define what it means that code at an address, called under the System V AMD64 ABI,
meets a precondition and a postcondition. From a state where `rip` is the entry and the return
address is at `[rsp]`, with the precondition, one thread's run of the model:

- reaches the return address with `rsp` 8 higher, in finitely many of the function's own
  instructions. Interrupts and other threads' steps between them are the model's; say what you assume
  about them;
- raises no exception on the way that a Linux process would see as a signal;
- keeps `rbx`, `rbp`, `r12`-`r15`, the direction flag, and the MXCSR and x87 control settings;
- changes only the memory the postcondition names and the stack below the entry `rsp`, at most a
  stated number of bytes of it, the red zone included;
- ends in the postcondition, which speaks of `rax` and memory.

The high bits of a register holding a narrow argument or result are unspecified: the contract must
let a spec say so.

Prove it sound: a lemma that takes the contract to a statement about the model's own execution
relation, as `adequate` does for a process. A rule for calling a function that meets the contract is
needed later: state it in the design notes, prove it only if it is short.

## The first function

Prove `mmed3` (`blocksort.c`; 11 instructions, no memory but the return address) with the contract,
at L1 or higher: it terminates safely and keeps what the ABI says. L2 needs the Oracle function that
`trial/oracle-map.tsv` names; take it if it is short. Write only the instruction rules `mmed3` uses
(`mov`, `cmp`, `cmov`, `movzx`, `jcc`, `ret`, at the widths it uses), in a shared module where others
can be added.

`Check.lean` then accepts levels above L0, for a theorem that states the contract for the function's
own listing, as `trial/CONTRACT.md` sections 5 and 8 say. Add tests to `tests/run-checks.sh`: a
theorem about another function's listing, and one without the contract, are both refused.

## Scope

One thread, integer code, no linker fields, no calls. Data sections, placement of symbols, SSE and a
decompiler are out of scope. **If the soundness proof turns out to need changes to the model or its
program logic, stop** and report what is missing, with the smallest example: that is an accepted
result of the attempt, and the decision to go on is the user's.

## Done when

- The verify command passes, with `results/mmed3.toml` at L1 or higher.
- `AGENTS.md` describes the contract, lists its assumptions in words, says how to prove a function
  with it, and updates "Gaps".

## Files

Only the paths in this task's `task.toml`.
