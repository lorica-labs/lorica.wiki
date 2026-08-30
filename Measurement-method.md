# Measurement method

Every performance number in this project comes from the procedure on this page. It is written
down because the procedure is more transferable than any single figure, and because a number
without its method is an opinion with a unit attached.

The recipe to regenerate anything is
[bench/README.md](https://github.com/lorica-labs/lorica/blob/main/bench/README.md); the mapping
from each published number to the script, the raw data and the captured environment is
[bench/results/INDEX.md](https://github.com/lorica-labs/lorica/blob/main/bench/results/INDEX.md).

---

## The lab

Proxmox on a Dell R730, Xeon E5-2683 v3 (Haswell). Three VMs, isolated from any other network:

| role | kernel | what it does |
|---|---|---|
| target (VM 901) | 6.8.0-138 | **the only machine that may be measured.** 4 pinned vCPU at 1.875–1.953 GHz, no turbo, no `cpufreq` in the guest, hardware PMU exposed |
| generator (VM 902) | — | `trafgen`, `iperf3` |
| build (VM 900) | 7.0.0-30 | Rust stable + musl, nightly + `bpf-linker`. **Never measures** |

The measurement VM has no toolchain and its glibc is behind the build VM's, so binaries are built
static musl on the build host and travel. That is not incidental: it is what stops a measurement
from accidentally being taken on the machine that compiled it.

---

## The unit of record is the instruction

This is the single most important rule here.

Three consecutive runs of one **unchanged** program on the target:

| | run 1 | run 2 | run 3 | spread |
|---|---|---|---|---|
| cycles per packet | 612.5 | 619.7 | 652.4 | **6.5 %** |
| instructions per packet | 1 444.5 | 1 444.5 | 1 445.4 | **0.06 %** |

Nothing explains the cycle drift, and it is not neighbour load — the lowest figure came from the
busiest run. So:

- **A code regression is caught at a tenth of an instruction per packet.** The CI gate is on
  instructions, with an adaptive threshold and a 0.5 % floor.
- **A cycle ceiling only catches a gross change**, and its margin is a measurement of the
  instrument rather than a budget for the program. It is published with that caveat attached or
  not published at all.

When a change moves cycles by less than about 6 %, this project says the cycle figure is not
separable from the drift and quotes the instruction count instead. That has happened: the counter
map conversion moved instructions by +2.5 % (25× the noise floor) and cycles by +5.5 % (inside
it), and only the first is claimed.

## Nanoseconds are half the CPU time

Per-packet timings come from the `duration` field of `BPF_PROG_TEST_RUN`. That field was measured
against the task clock of the same work: **128 ns of `duration` for 262 ns of task-clock, a factor
of 2.06**, stable across three levels and three campaigns.

So every ratio and every stage-to-stage difference survives — the factor is common to both terms —
while every absolute is about half the CPU time actually spent. The guest cannot pin its own
frequency to convert them either: there is no `cpufreq` at all, and `/proc/cpuinfo` reports the
nominal TSC cadence rather than the core clock.

**Userspace numbers are not affected.** Throughput, p99, RSS and the agent's sweep cost do not
come through that field.

## The JIT randomises its own layout, and no sysctl turns it off

Programs are packed into 2 MiB huge pages cut into 64-byte chunks, with a **random hole of up to
56 bytes** in front. That is unconditional in the kernel — `net.core.bpf_jit_harden` controls
constant blinding, which is a different thing and would change the instruction count itself.

Two distinct variances follow: one per load (the hole), one per boot (KASLR of the pack base). The
project's answer is to **assume the distribution** rather than fight it — the kernel's hole is a
free Stabilizer — by reloading ×15, publishing the median and the IQR, and logging `addr % 64` for
every run so an outlier can be explained instead of discarded.

Never publish an absolute taken from a single alignment.

---

## Six habits worth stealing

**A ceiling is asserted against the compiled object.** JITed bytes, helper call counts, division
counts and instructions per packet are all checked by tests that read the program the kernel would
run. Growth breaks a build rather than surprising a reader, and raising a ceiling is a deliberate
line in a diff with the reason beside it.

**A baseline is kept beside the measurement that subtracts it.**
`bench/results/stage-cost-before/` exists so that "+37.4 instructions per packet" can be re-derived
by someone who does not believe it. A record that keeps only the second half of a subtraction asks
a reader to take the first on trust.

**Both sides of a comparison are measured in the same session.** The read-path comparison times
the mapped path and the syscall path in one run against one map, because a ratio taken on two days
is a ratio about two days. When that is impossible — a before/after across a code change — the
same machine, the same optimisation level and the same afternoon are the minimum, and the page
says so.

**A refused measurement is reported, not dropped.** Runs where `xdp:xdp_exception` was nonzero were
discarded rather than annotated, and the index says that out loud. A number whose exclusions are
invisible is a number chosen after the fact.

**A sum test detects cost that was added and is blind to cost that was moved.** This one was
learned by publishing a wrong figure and withdrawing it. Cutting a stage in two and measuring
each half is a branch inserted into the program: work whose result is dead on the cut path can
be sunk below it by the optimiser and charged to the next half. Checking that the halves add up
to the whole does not catch that, because **sinking conserves the total**. The split reported
210 instructions of "reading" and 333 of "checking"; static attribution of the same object says
the checks are fifteen instructions. The 333 was reading, deferred to its point of use.

The correction is not a better test but a second instrument. `measure-stage-cost.sh` measures
what a packet **executes** and is right between stages; `attribute-instructions.py` reads the
compiled object and measures what is **present**, and is right inside one. Neither answers the
other's question, and a figure that needs both is a figure nobody has yet.

**A negative result is written down where the next person will look for it.** Four levers were
tried in one afternoon and none worked: `opt-level = "s"` does not build, because `bpf-linker`
refuses `-Os` outright; `#[optimize(size)]` on the cold path produces a byte-identical object;
`gotox` is in the 7.0 kernel and absent from LLVM 21, so the jump-table backend is blocked on a
compiler and not a kernel; and a per-CPU array is still refused `BPF_F_MMAPABLE` on 7.0. Each of
those is now a comment in the file somebody would edit to try it. An afternoon spent twice is
the cheapest kind of waste to prevent and the easiest to forget to.

---

## What is measured where

| question | instrument |
|---|---|
| cost of one packet, per stage | `BPF_PROG_TEST_RUN` with `repeat`, under `perf stat -e cycles,instructions,cache-misses`, with a stage-cutoff object so each level is a whole-path difference |
| size of the program | `bpf_prog_info.jited_prog_len` read from a loaded program. Not `bpftool`, which cannot load this object at all — aya emits legacy `bpf_map_def` entries that libbpf 1.0 dropped |
| helper calls, kfuncs, divisions | static decode of the ELF, before the program is ever loaded. Deterministic and kernel-independent |
| kernel memory a map costs | the `memlock:` line of `/proc/self/fdinfo/<fd>`, **and** the `SUnreclaim` delta, because they differ by a factor of two and only one is what a small machine feels |
| agent cost | wall clock around the tick, with a counting global allocator asserting zero allocations |
| the attach tax, p99, throughput | a real flood from a second VM, with a latency probe on both sides |

## What is not measured, and is not claimed

- **Mpps.** The tool ceiling of this lab is ~270–295 kpps delivered, which is the *generator*, not
  the filter. No claim in this project is expressed in packets per second.
- **The pps at which on-host filtering degrades the application it protects.** Named as unknown in
  [limits.md](https://github.com/lorica-labs/lorica/blob/main/docs/limits.md) §2 rather than
  estimated.
- **Anything on bare metal.** Every figure here is from a KVM guest on virtio-net. The one number
  that is known to differ dramatically — the attach tax — is a virtio property and is labelled as
  one.
- **Instructions per packet on any kernel but 6.8.** There is no other machine in this lab that
  may be measured. The build VM runs 7.0 and is neither idle nor pinned: its sweep reported 2 431
  instructions a packet for a program the same kernel timed at the same nanoseconds as 6.8, so
  the counter and not the program is what differed. No file in `bench/results/` records it and no
  claim rests on it.

  What *is* comparable across kernels needs no PMU — the verifier's and the JIT's own output —
  and says a newer kernel buys this program nothing: 8 898 bytes JITed and 15 240 translated on
  6.8, against 8 909 and 15 256 on 7.0.
