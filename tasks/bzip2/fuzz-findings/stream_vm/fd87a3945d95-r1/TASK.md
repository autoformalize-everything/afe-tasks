# Fuzz finding `fd87a3945d95-r1`: lockstep small=0/1: statuses differ

The `stream_vm` fuzz campaign found an input that makes `projects/bzip2/fuzz/build/stream_vm` fail: `input.bin` in this
task's directory (512 bytes, minimized), first on `master` at f98d4e7840.

Reproduce: build with `sh projects/bzip2/fuzz/build.sh`, then run `projects/bzip2/fuzz/build/stream_vm <this task's directory>/input.bin`.
It printed:

```text
INFO: Running with entropic power schedule (0xFF, 100).
INFO: Seed: 3910321908
INFO: Loaded 1 modules   (18028 inline 8-bit counters): 18028 [0xfef8b8, 0xff3f24), 
INFO: Loaded 1 PC tables (18028 PCs): 18028 [0xff3f28,0x103a5e8), 
/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm: Running 1 inputs 1 time(s) each.
Running: /home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/art/min-fd87a3945d95-r1
stream_vm: last steps:
  step=77 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=78 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=79 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=80 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=81 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=82 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=83 op=c_step:finish lane=c ret=BZ_PARAM_ERROR in=0 out=0 crc=cd624485 allocs=0
  step=84 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=85 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=86 op=c_step:finish lane=c ret=BZ_PARAM_ERROR in=0 out=0 crc=cd624485 allocs=0
  step=87 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=88 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=89 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=90 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=91 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=92 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=93 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=94 op=c_step:finish lane=c ret=BZ_PARAM_ERROR in=0 out=0 crc=cd624485 allocs=0
  step=95 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=96 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=97 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=98 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=99 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=100 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=101 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=102 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=103 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=104 op=c_step:finish lane=c ret=BZ_PARAM_ERROR in=0 out=0 crc=cd624485 allocs=0
  step=105 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=106 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=107 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=108 op=d_step lane=d ret=BZ_OK in=1 out=0 crc=00000000 allocs=2/3
  step=109 op=d_step lane=d ret=BZ_OK in=1 out=3 crc=44f5a713 allocs=2/3
  step=110 op=d_step lane=d ret=BZ_OK in=0 out=3 crc=760496c3 allocs=2/3
  step=111 op=d_step lane=d ret=BZ_OK in=0 out=3 crc=f76a66f9 allocs=2/3
  step=112 op=d_step lane=d ret=BZ_OK in=0 out=3 crc=6020abdc allocs=2/3
  step=113 op=d_step lane=d ret=BZ_OK in=0 out=3 crc=b6fb2ecd allocs=2/3
  step=114 op=d_step lane=d ret=BZ_OK in=0 out=3 crc=fcea800e allocs=2/3
  step=115 op=d_step lane=d ret=BZ_OK in=0 out=3 crc=353719c8 allocs=2/3
  step=116 op=d_step lane=d ret=BZ_OK in=0 out=3 crc=f8f46cc9 allocs=2/3
  step=117 op=d_step lane=d ret=BZ_OK in=0 out=3 crc=a913188a allocs=2/3
  step=118 op=d_step lane=d ret=BZ_DATA_ERROR/BZ_OK in=0/0 out=0/3 crc=a913188a/aef2e06b allocs=2/3 quirk:unreported-output
  step=119 op=plain_run byte=03 len=2 total=44
  step=120 op=raw_bytes len=1 total=1
  step=121 op=c_init lane=c ret=BZ_OK in=0 out=0 crc=cd624485 allocs=4
  step=122 op=d_end lane=d ret=BZ_OK/BZ_OK in=0/0 out=0/0 crc=a913188a/aef2e06b allocs=0/0 quirk:unreported-output
  step=123 op=c_init lane=c skip:reinit
  step=124 op=d_step:skip:after-error lane=d ret=BZ_DATA_ERROR/BZ_PARAM_ERROR in=0/0 out=0/0 crc=a913188a/aef2e06b allocs=0/0 quirk:unreported-output
AFE-FUZZ: lockstep small=0/1: statuses differ
==7== ERROR: libFuzzer: deadly signal
    #0 0x4ed721 in __sanitizer_print_stack_trace (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x4ed721) (BuildId: 88d24f64506b4ea5bac989cde766e47481f6b0fd)
    #1 0x460078 in fuzzer::PrintStackTrace() (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x460078) (BuildId: 88d24f64506b4ea5bac989cde766e47481f6b0fd)
    #2 0x445943 in fuzzer::Fuzzer::CrashCallback() (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x445943) (BuildId: 88d24f64506b4ea5bac989cde766e47481f6b0fd)
    #3 0x7432d347104f  (/lib/x86_64-linux-gnu/libc.so.6+0x3c04f) (BuildId: 93ac61ec5a8eb1396f9fbd350e3169a558528a40)
    #4 0x7432d34bfeeb  (/lib/x86_64-linux-gnu/libc.so.6+0x8aeeb) (BuildId: 93ac61ec5a8eb1396f9fbd350e3169a558528a40)
    #5 0x7432d3470fb1 in raise (/lib/x86_64-linux-gnu/libc.so.6+0x3bfb1) (BuildId: 93ac61ec5a8eb1396f9fbd350e3169a558528a40)
    #6 0x7432d345b471 in abort (/lib/x86_64-linux-gnu/libc.so.6+0x26471) (BuildId: 93ac61ec5a8eb1396f9fbd350e3169a558528a40)
    #7 0x526c1e in fail /home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/stream_vm.c:238:5
    #8 0x525bd0 in op_d_step /home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/stream_vm.c:566:53
    #9 0x525bd0 in run /home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/stream_vm.c:631:17
    #10 0x51efc7 in LLVMFuzzerTestOneInput /home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/stream_vm.c:818:35
    #11 0x446d33 in fuzzer::Fuzzer::ExecuteCallback(unsigned char const*, unsigned long) (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x446d33) (BuildId: 88d24f64506b4ea5bac989cde766e47481f6b0fd)
    #12 0x430d3f in fuzzer::RunOneTest(fuzzer::Fuzzer*, char const*, unsigned long) (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x430d3f) (BuildId: 88d24f64506b4ea5bac989cde766e47481f6b0fd)
    #13 0x436a76 in fuzzer::FuzzerDriver(int*, char***, int (*)(unsigned char const*, unsigned long)) (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x436a76) (BuildId: 88d24f64506b4ea5bac989cde766e47481f6b0fd)
    #14 0x4608b2 in main (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x4608b2) (BuildId: 88d24f64506b4ea5bac989cde766e47481f6b0fd)
    #15 0x7432d345c249  (/lib/x86_64-linux-gnu/libc.so.6+0x27249) (BuildId: 93ac61ec5a8eb1396f9fbd350e3169a558528a40)
    #16 0x7432d345c304 in __libc_start_main (/lib/x86_64-linux-gnu/libc.so.6+0x27304) (BuildId: 93ac61ec5a8eb1396f9fbd350e3169a558528a40)
    #17 0x42b3d0 in _start (/home/null/.local/share/afe-fleet/fleets/afe/fuzz/bzip2/stream_vm/work/projects/bzip2/fuzz/build/stream_vm+0x42b3d0) (BuildId: 88d24f64506b4ea5bac989cde766e47481f6b0fd)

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
   to the project (above). Write a report to `projects/bzip2/docs/upstream-bugs/fd87a3945d95-r1.md`: the minimal reproducer (this input, or a smaller one),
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
