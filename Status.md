# Status

What a running agent does today, what it does not, and why. This page is the one to check before
deploying and before believing anything else in the documentation.

Last verified against `main` on kernel 6.8.0-138, with 179 kernel tests green on the lab and no
failures.

---

## Works

| | evidence |
|---|---|
| The XDP program loads and passes the verifier on 6.8 and above | `tests/jited_size.rs`, CI kernel matrix on 6.8 / 6.12 / 7.0 |
| **Drops** truncated frames, over-deep encapsulation, incoherent IP or L4 length, impossible TCP flags, IP options, non-initial fragments | on the packet path, no configuration, counted individually |
| **Refuses the sources your configuration names.** `--config` compiles a file and publishes it before the program is attached | `docs/usage.md` §6, `examples/lorica.toml` |
| **Enforces the amplification catalogue and the leaky buckets when you arm them**, through `--policy` or the file's `[settings]` | `crates/lorica-common/tests/settings_names.rs` |
| **Counts** thirty-four named exceptions, including all ten amplification and coherence signatures and every over-budget packet | `lorica-ctl status`, `/metrics` |
| Costs **1 402.3 instructions per packet** on the full pipeline, 8 898 JITed bytes | `measure-stage-cost.sh`, `tests/jited_size.rs` |
| Reads its counters through a **mapped array, no syscall**: 208 µs for 50 000 slots, 0.21 % of a core at 10 Hz | `measure_batch`, before/after in one session |
| The agent tick allocates **nothing** | `tests/tick_budget.rs`, counting global allocator |
| Prometheus endpoint with a **compile-time bounded** series count and no attacker-chosen label | `tests/series_cap.rs` |
| One aggregate journal line per second whatever the packet rate, plus a per-tick scheduler diagnostic | `tests/log_volume.rs` |
| Unix control socket: `status`, `tiers`, `rules`, `arm`, `disarm`, `attach`, `detach` | `docs/usage.md` |
| Every rule carries a deadline on the kernel's own jiffy clock, so rules expire if the agent dies | `lorica-ctl rules` asserts no active entry lacks one |
| Persisted mitigation state, hardened once a second | `tests/store.rs` |

### Where a rule goes, and why you cannot say

Stage 3 has two halves and the file does not choose between them. An IPv4 `deny` with no scope
and no `ttl_secs` goes into the two flat tables — 20 MiB fixed, one memory access an address, no
kernel memory per entry. Everything else goes into the LPM trie, whose cost does grow with its
contents: a scope, a deadline and IPv6 are the three things a flat slot has no room for.

One rule constrains the split and it is about correctness rather than taste. The flat tables are
read **first**, so a `/24` deny placed there would answer before a `/32` allow in the trie is
consulted — precedence by specificity, inverted, on exactly the pair of rules an operator writes
because they expect the longer to win. So a prefix goes flat only when nothing longer inside it
stays behind.

Both halves bump the same counters, so a dashboard never depends on which structure a rule
compiled into.

---

## Does not work yet

Two wires are open. Neither can be closed from the command line; each needs code.

### 1. The reverse-path check counts but does not enforce

Its bit is the loader's and not the operator's, and deliberately so: whether a strict check
discriminates anything is a property of the routing table, not a preference. On a host with a
default route it would refuse nothing and cost every packet a `bpf_fib_lookup`. The evaluator
that reads that criterion exists and is tested, and the netlink watcher that would notice it
changing exists too.

The agent never runs either, so the bit stays clear on every load.

**What it needs:** the agent asking the question at load time. There should never be a flag for
it — a flag would let an operator claim a verdict the routing table cannot support.

### 2. The detection ladder cannot reach a rung that refuses

Rungs 3 and 4 need a key whose *own* counter slot is rising — that is what makes a refusal
unshareable. Rungs 5 and 6 need the bucket bank's levels. The tick publishes the thirty-four
named counters and neither of those two inputs, so both vectors are empty and the ladder tops out
at **rung 1 of 7**, which does not refuse anything.

Armed or not, `written` stays at zero.

**What it needs:** the tick mapping each unified-list entry to its counter slot and publishing
both that and the bank levels into the snapshot. This is the one that matters — it is the
difference between a filter you aim and a filter that aims itself. The counter map is already
sized for it: a configuration gives it one slot per entry the list can hold.

### And: the configuration is read once

At startup, and `lorica-ctl reload` refuses rather than reporting a re-read that did not happen.
Restarting is the supported path and the design expects it: the policy word, the signature
selection and the map sizes are fixed at load, because reading them from a map instead would cost
a helper call on every packet that reaches a stage with a knob.

---

## What that means for a deployment

If you attach Lorica to an interface today and an attack arrives:

- the sources **you named** are refused, at one memory access an address;
- the stages **you armed** refuse what they classify — ten amplification vectors, the leaky-bucket
  bank;
- malformed and impossible traffic **is** dropped, unconditionally;
- an attacker you did **not** name and no armed stage recognises will be counted in detail and
  passed. The ladder will describe it and refuse nobody.

So: worth deploying against a threat you can describe, and worth deploying to measure your own
traffic. Not yet worth deploying against an attacker you expect the tool to find for you.

---

## Decided but not taken

Not gaps — decisions deliberately left open, with the measurement that will settle them.

| | state |
|---|---|
| **Bucketised cuckoo blocklist** behind `--features blocklist-cuckoo` | implemented, loads on 6.8. Zero insertion failures over 2.1 billion insertions; equivalence against the shipped table verified over all 4 294 967 296 addresses. Its size advantage was measured against a 9 995-byte object and the shipped one is now 8 898, so the comparison needs re-running before it decides anything |
| **Reducing the compiled probe count** | closed by simulation. `P(worst probe length ≥ 12) = 13.4 %` over a thousand key sets, and the hash is not keyed, so a refusal is permanent per configuration. See [Features](Features) |
| **Compiling the IPv6 walker out for IPv4-only deployments** | measured at **212 instructions a packet, 14.9 %** — for code an IPv4 packet executes none of. Not shippable as it stands: an object built that way passes every IPv6 packet, which is a hole and not a faster filter |
| **Clearing the trie half of stage 3 when nothing needs it** | measured at **245 instructions a packet, 17.4 %**, the largest single figure this project has. Blocked on a hole rather than on work: `arm` moves a running agent into a mode that writes into the trie, and the trie word is fixed at load, so an agent loaded without it would accept an `arm` and write refusals nothing reads |
| **TC clsact instead of native XDP in a VM** | open. The attach tax is an XDP-before-GRO property, so a post-GRO hook may avoid it entirely |
| **SYN cookies** | out of scope for this program: a separate module on a higher kernel floor |

---

## What a newer kernel would buy: nothing, and it was asked rather than assumed

Every capability in the matrix is present on 7.0. None is reachable from the code as written, and
the same object measures the same on both kernels: 8 898 bytes JITed and 15 240 translated on 6.8
against 8 909 and 15 256 on 7.0, 110 ns against 112 with spreads of 5 and 8.

Two levers that looked like they were waiting for a kernel are not:

- **A per-CPU array is still not mmappable on 7.0** — `BPF_MAP_CREATE` answers `EINVAL`. The
  counter map's striping is the design, not a 6.8 compromise.
- **`gotox` is in the kernel and not in the compiler.** 7.0 carries it; LLVM 21 offers BPF ISA v1
  through v4 and cannot emit it. The jump-table backend for the signature cascade is blocked on a
  newer LLVM, not a newer kernel.

---

## How to check this page is still true

```bash
# every static budget, against the compiled object
cargo test -p lorica-dataplane --test helper_budget --test jited_size

# the whole suite, including the kernel tests, on a 6.8 host
bash scripts/lab/kernel-tests.sh

# the numbers above, regenerated
bash scripts/lab/measure-stage-cost.sh

# where the instructions of the program are, by source region — no kernel needed
python3 scripts/lab/attribute-instructions.py
```

If one of them disagrees with this page, the page is wrong. Please open an issue.
