# Status

What a running agent does today, what it does not, and why. This page is the one to check before
deploying and before believing anything else in the documentation.

Last verified against `main` on kernel 6.8.0-138, with the whole test suite green on the lab
(70 test targets, no failures).

---

## Works

| | evidence |
|---|---|
| The XDP program loads and passes the verifier on 6.8 and above | `tests/jited_size.rs`, CI kernel matrix on 6.8 / 6.12 / 7.0 |
| **Drops** truncated frames, over-deep encapsulation, incoherent IP or L4 length, impossible TCP flags, IP options, non-initial fragments | on the packet path, no configuration, counted individually |
| **Counts** thirty-four named exceptions, including all ten amplification and coherence signatures and every over-budget packet | `lorica-ctl status`, `/metrics` |
| Costs **1 480.5 instructions per packet** on the full pipeline, 9 995 JITed bytes | `measure-stage-cost.sh`, `tests/jited_size.rs` |
| Reads its counters through a **mapped array, no syscall**: 208 µs for 50 000 slots, 0.21 % of a core at 10 Hz | `measure_batch`, before/after in one session |
| The agent tick allocates **nothing** and costs 14.5 µs over 4 096 slots | `tests/tick_budget.rs`, counting global allocator |
| Prometheus endpoint with a **compile-time bounded** series count and no attacker-chosen label | `tests/series_cap.rs` |
| One aggregate journal line per second whatever the packet rate, plus a per-tick scheduler diagnostic | `tests/log_volume.rs` |
| Unix control socket: `status`, `tiers`, `rules`, `arm`, `disarm`, `attach`, `detach` | `docs/usage.md` |
| Every rule carries a deadline on the kernel's own jiffy clock, so rules expire if the agent dies | `lorica-ctl rules` asserts no active entry lacks one |
| Persisted mitigation state, hardened once a second | `tests/store.rs` |

## Does not work yet

Three wires are open. None can be closed from the command line; each needs code.

### 1. The enforcing stages count but do not enforce

Signature matching, the leaky-bucket bank and the reverse-path check are all in the program and
all increment their counters on every packet. Whether they *act* is governed by a `.rodata`
policy word that the agent writes as `DEFAULT_SETTINGS = 0`, compiled in, with no flag and no
file to change it.

So ten amplification vectors are matched and counted, and none is refused.

**What it needs:** the settings word made a load-time parameter instead of a constant. Small.
The mechanism already exists — every other patched global uses it.

### 2. The operator blocklist is never loaded

`lorica-policy` compiles a configuration into the two flat tables, refuses what it cannot
represent, round-trips every key it inserted, and is tested doing all of that. The agent patches
neither `CLASS24` nor `OA_TABLE`; they stay zeroed, so stage 3's flat half answers "nothing
configured" for every address.

**What it needs:** the loader calling the compiler and splicing the two symbols. The symbols and
the splice mechanism are both already used by the test fixtures.

### 3. The detection ladder cannot reach a rung that refuses

Rungs 3 and 4 need a key whose *own* counter slot is rising — that is what makes a refusal
unshareable. Rungs 5 and 6 need the bucket bank's levels. The tick publishes the thirty-four
named counters and neither of those two inputs, so both vectors are empty and the ladder tops out
at **rung 1 of 7**, which does not refuse anything.

Armed or not, `written` stays at zero.

**What it needs:** the tick mapping each unified-list entry to its counter slot and publishing
both that and the bank levels into the snapshot. This is the largest of the three and the one
that turns the ladder from an observer into a system that decides.

### And: there is no configuration file

Every setting comes from the command line or from the loaded object. `lorica-ctl reload` refuses
and says so, rather than reporting a re-read that did not happen.

---

## What that means for a deployment

If you attach Lorica to an interface today and an attack arrives:

- you will **see** it — per-vector counters, per-stage counters, rung transitions, a journal line
  a second, and metrics you can graph;
- malformed and impossible traffic **is** dropped, which is a real class and includes some flood
  shapes;
- an amplification flood of well-formed packets will be **counted in detail and passed**.

That is worth deploying to measure your own traffic. It is not worth deploying as protection.

---

## Decided but not taken

Not gaps — decisions deliberately left open, with the measurement that will settle them.

| | state |
|---|---|
| **Bucketised cuckoo blocklist** behind `--features blocklist-cuckoo` | implemented, loads on 6.8, **8 387 JITed bytes against 9 995 and 315 fewer instructions**. Zero insertion failures over 2.1 billion insertions; equivalence against the shipped table verified over all 4 294 967 296 addresses. Not the default: what decides the switch is cycles per packet on traffic that reaches the table, and that campaign has not run |
| **Reducing the compiled probe count** | closed by simulation. `P(worst probe length ≥ 12) = 13.4 %` over a thousand key sets, and the hash is not keyed, so a refusal is permanent per configuration. See [Features](Features) |
| **TC clsact instead of native XDP in a VM** | open. The attach tax is an XDP-before-GRO property, so a post-GRO hook may avoid it entirely. The measurement that decides is small-packet throughput on both hooks |
| **SYN cookies** | out of scope for this program: a separate module on a higher kernel floor |

---

## How to check this page is still true

```bash
# every static budget, against the compiled object
cargo test -p lorica-dataplane --test helper_budget --test jited_size

# the whole suite, including the kernel tests, on a 6.8 host
bash scripts/lab/kernel-tests.sh

# the numbers above, regenerated
bash scripts/lab/measure-stage-cost.sh --levels 1,9
```

If one of them disagrees with this page, the page is wrong. Please open an issue.
