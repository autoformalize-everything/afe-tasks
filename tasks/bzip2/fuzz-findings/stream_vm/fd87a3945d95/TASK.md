# Fuzz finding `fd87a3945d95`: lockstep small=0/1: statuses differ

The `stream_vm` fuzz campaign found an input that makes `projects/bzip2/fuzz/build/stream_vm` fail: `input.bin` in this
task's directory (54 bytes, minimized), first on `master` at f6e88a04bf.

Reproduce: build with `sh projects/bzip2/fuzz/build.sh`, then run `projects/bzip2/fuzz/build/stream_vm <this task's directory>/input.bin`.
It printed:

```text
INFO: Running with entropic power schedule (0xFF, 100).
INFO: Seed: 3881287026
INFO: Loaded 1 modules   (18004 inline 8-bit counters): 18004 [0xfef878, 0xff3ecc), 
INFO: Loaded 1 PC tables (18004 PCs): 18004 [0xff3ed0,0x103a410), 
/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm: Running 1 inputs 1 time(s) each.
Running: /home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/art/min-fd87a3945d95
stream_vm: last steps:
  step=0 op=plain_bytes len=12 total=12
  step=1 op=plain_run byte=06 len=27 total=39
  step=2 op=plain_bytes len=3 total=42
  step=3 op=c_init lane=c ret=BZ_OK in=0 out=0 crc=00000000 allocs=4
  step=4 op=c_step:finish lane=c ret=BZ_STREAM_END in=42 out=68 crc=af7c9cfd allocs=4
  step=5 op=flip target=comp pos=47 xor=ff
  step=6 op=d_init:comp lane=d ret=BZ_OK in=0 out=0 crc=00000000 allocs=1/1
  step=7 op=d_step lane=d ret=BZ_OK in=58 out=6 crc=760496c3 allocs=2/3
  step=8 op=d_step lane=d ret=BZ_OK in=0 out=6 crc=6020abdc allocs=2/3
  step=9 op=d_step lane=d ret=BZ_OK in=0 out=3 crc=b6fb2ecd allocs=2/3
  step=10 op=d_step lane=d ret=BZ_OK in=0 out=6 crc=353719c8 allocs=2/3
  step=11 op=d_step lane=d ret=BZ_OK in=0 out=3 crc=f8f46cc9 allocs=2/3
  step=12 op=d_step lane=d ret=BZ_DATA_ERROR/BZ_OK in=0/0 out=0/6 crc=f8f46cc9/aef2e06b allocs=2/3 quirk:unreported-output
AFE-FUZZ: lockstep small=0/1: statuses differ
==7== ERROR: libFuzzer: deadly signal
    #0 0x4ed721 in __sanitizer_print_stack_trace (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x4ed721) (BuildId: cd6410b6b318ef1a3bd8659ae0c905e48b078c1f)
    #1 0x460078 in fuzzer::PrintStackTrace() (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x460078) (BuildId: cd6410b6b318ef1a3bd8659ae0c905e48b078c1f)
    #2 0x445943 in fuzzer::Fuzzer::CrashCallback() (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x445943) (BuildId: cd6410b6b318ef1a3bd8659ae0c905e48b078c1f)
    #3 0x77950c8f404f  (/lib/x86_64-linux-gnu/libc.so.6+0x3c04f) (BuildId: 93ac61ec5a8eb1396f9fbd350e3169a558528a40)
    #4 0x77950c942eeb  (/lib/x86_64-linux-gnu/libc.so.6+0x8aeeb) (BuildId: 93ac61ec5a8eb1396f9fbd350e3169a558528a40)
    #5 0x77950c8f3fb1 in raise (/lib/x86_64-linux-gnu/libc.so.6+0x3bfb1) (BuildId: 93ac61ec5a8eb1396f9fbd350e3169a558528a40)
    #6 0x77950c8de471 in abort (/lib/x86_64-linux-gnu/libc.so.6+0x26471) (BuildId: 93ac61ec5a8eb1396f9fbd350e3169a558528a40)
    #7 0x52675e in fail /home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/stream_vm.c:231:5
    #8 0x525670 in op_d_step /home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/stream_vm.c:548:31
    #9 0x525670 in run /home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/stream_vm.c:611:17
    #10 0x51efc7 in LLVMFuzzerTestOneInput /home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/stream_vm.c:798:35
    #11 0x446d33 in fuzzer::Fuzzer::ExecuteCallback(unsigned char const*, unsigned long) (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x446d33) (BuildId: cd6410b6b318ef1a3bd8659ae0c905e48b078c1f)
    #12 0x430d3f in fuzzer::RunOneTest(fuzzer::Fuzzer*, char const*, unsigned long) (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x430d3f) (BuildId: cd6410b6b318ef1a3bd8659ae0c905e48b078c1f)
    #13 0x436a76 in fuzzer::FuzzerDriver(int*, char***, int (*)(unsigned char const*, unsigned long)) (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x436a76) (BuildId: cd6410b6b318ef1a3bd8659ae0c905e48b078c1f)
    #14 0x4608b2 in main (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x4608b2) (BuildId: cd6410b6b318ef1a3bd8659ae0c905e48b078c1f)
    #15 0x77950c8df249  (/lib/x86_64-linux-gnu/libc.so.6+0x27249) (BuildId: 93ac61ec5a8eb1396f9fbd350e3169a558528a40)
    #16 0x77950c8df304 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x27304) (BuildId: 93ac61ec5a8eb1396f9fbd350e3169a558528a40)
    #17 0x42b3d0 in _start (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x42b3d0) (BuildId: cd6410b6b318ef1a3bd8659ae0c905e48b078c1f)

NOTE: libFuzzer has rudimentary signal handlers.
      Combine libFuzzer with AddressSanitizer or similar for better crash reports.
SUMMARY: libFuzzer: deadly signal
```

## First, classify it

Before changing anything, find out whose fault the failure is, and say which in the summary,
with the evidence (the upstream `file.c:LINE`, the spec clause, the oracle line):

1. **A bug in what this task may change** (`oracle_bug`). The stream VM (projects/bzip2/fuzz/stream_vm.c, VM_FORMAT.md) found a program on which libbz2's
streaming API and the oracle's trace of it (Bzip2.Oracle.StreamVM.trace) differ, or on which libbz2
fails its own checks. Rerun input.bin with AFE_VM_TRACE=1 to see both traces. libbz2
(projects/bzip2/upstream) is the reference: read the lines that decide the differing step and cite
them. Fix the oracle (the VM model or the stream oracle it calls) so it agrees, and add the program
as a #guard on Bzip2.Oracle.StreamVM.trace in tests/Bzip2/Test/StreamVMTrace.lean. If libbz2 alone
is wrong, that is an upstream bug (below).
2. **The spec (or the proofs) are wrong too** (`spec_and_oracle_bug`): fixing it properly needs
   files outside this task's `paths`. Do not work around the `paths`. Report
   `"outcome": "spec_broken"` with `spec_issue.kind = "spec_mismatch"`, listing in
   `suggested_fix` every spec and proof file that must change and how. A person widens the task.
3. **Upstream is wrong** (`upstream_c_bug`): the upstream C code violates the format's normative
   rule. Never change the normative spec to match it; whether the oracle follows upstream is up
   to the project (above). Write a report to `projects/bzip2/docs/upstream-bugs/fd87a3945d95.md`: the minimal reproducer (this input, or a smaller one),
   what the upstream code does with it and where (`file.c:LINE`), what the format's normative
   rule says instead, and why this is upstream's fault. If the differential harness must get
   past it to keep fuzzing, add a quirk toggle for it where the project keeps them (with its
   entry in the project's deviation ledger, if it has one) instead of changing the normative
   spec. Once the report is on `master`, the fuzz runner files this signature no more, and
   keeps rechecking the input to notice when it stops failing.
4. **The harness is wrong** (`harness_bug`): the fuzz harness compares the wrong things, or
   mishandles the input. If its files are outside this task's `paths`, report `spec_broken` with
   `spec_issue.kind = "paths_too_narrow"`, naming the harness file and the fix.

## Done when

- `projects/bzip2/fuzz/build/stream_vm input.bin` exits 0 on your branch, and the project's checks pass; or, for an
  upstream bug, the report above is written (and the input passes if you added a quirk toggle);
  or you reported `spec_broken`.

The fuzz runner reruns this input on `master` after every round and cancels this task if the
input stops failing there (fixed by another change).

## Widened after the first attempt

Epoch 1 classified this `harness_bug` (task.json has its report). The libbz2 fast decoder
reports the truncated final run (`bzlib.c:633-634`) on the call that writes its last byte; the
small decoder checks `avail_out` first (`bzlib.c:715`, `764`) and reports it one call later. The
oracle's trace already matches C. The paths now include `projects/bzip2/fuzz/stream_vm.c` and
`projects/bzip2/fuzz/VM_FORMAT.md`: check that diagnosis yourself, then let `op_d_step` accept
`BZ_DATA_ERROR` (fast) against `BZ_OK` (small) on such a call, while consumed input stays equal,
`out[0] <= out[1]` and the output bytes agree; document it in VM_FORMAT.md's lockstep and
`quirk:unreported-output` rows; and add this input as a `#guard` in
`tests/Bzip2/Test/StreamVMTrace.lean`. `input.bin` is now beside this file.
