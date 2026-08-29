# Response ladder

Seven rungs. What raises each one, what it does, and — the part worth reading — what a rung is
*not allowed* to rest on.

Implementation: [`crates/lorica-detect/src/tier/ladder.rs`](https://github.com/lorica-labs/lorica/blob/main/crates/lorica-detect/src/tier/ladder.rs)
and `tier/mod.rs`. The crate does **no I/O at all**: it takes a snapshot and returns a decision,
which is what makes every rung testable without a kernel.

```
0 Observe → 1 Mark → 2 Limit → 3 DropSurgical → 4 DropBroad → 5 Escalate → 6 Rtbh
                               └──────── these refuse packets ────────┘
```

---

## The rule that shapes all of it

**A rung that refuses packets cannot be constructed without naming the exact key it refuses.**

`Decision::new` returns `None` otherwise. This is not a convention or a review checklist: the
fields are public to read, the struct is `#[non_exhaustive]` so it cannot be built by literal from
outside the crate, and the constructor is the only way in. There is a test that tries to route
around it from outside the crate, and a second that tries from the agent.

The reason is the pigeonhole principle. With 1 024 buckets and any realistic number of active
sources, two sources necessarily share a bucket — no quality of hashing changes that. A full
bucket therefore names nobody, and a signature match is a probabilistic classification of a
packet, not an identification of a sender. Both are **candidates**.

A refusal has to rest on one of exactly two grounds:

| ground | why it is unshareable |
|---|---|
| `ExactKey` | the key is an entry of the unified list and *its own* counter slot is rising. No other source can increment that slot |
| `InvalidPacket(counter)` | objectively invalid packets are being counted while this key takes the hits. The ground is the invalidity; the key only says whom to apply it to |

A third ground — a bit of the policy word — is deliberately *absent* from the enum, because the
policy word is not in the snapshot: this engine cannot observe it, so it cannot claim it.

---

## The rungs

| # | rung | raised by | what it does | needs a key |
|---|---|---|---|---|
| 0 | `Observe` | nothing | counts | no |
| 1 | `Mark` | loaded share of the bank ≥ 5 %, **or** a sub-second burst | marks over-budget packets for the stack | no |
| 2 | `Limit` | loaded share ≥ 25 % | rate-limits against the suspect budget | no |
| 3 | `DropSurgical` | a key above 1 000 hits/s **and** the rung below measured insufficient for 3 ticks | refuses that exact key | **yes** |
| 4 | `DropBroad` | rung 3 already in force and insufficiency doubled | widens the refusal to the containing `/24` | **yes** |
| 5 | `Escalate` | arrivals exceeding the provisioned drain for 3 ticks | asks an upstream. Refuses nothing here | no |
| 6 | `Rtbh` | rung 5 in force, doubled, and a blackhole prefix configured | announces a blackhole for that prefix | **yes** — the announced prefix |

`Escalate` is the one rung above 2 that does not need a key, and that is why `drops()` excludes
it: asking someone else to act is not refusing traffic. `Rtbh` is included, because a blackhole
route *is* a refusal — of the announced prefix, which therefore has to be named like any other.

### Rungs 3 and 4 need three things at once

> a key, a rate on that key, and the rung below measured insufficient

Any two are not enough, and that is the whole difference between this and a threshold. A key with
a high rate while rate limiting is coping is a busy legitimate source. Insufficiency without a key
is a link problem, which is what rungs 5 and 6 are for.

### Rungs 5 and 6 override

No amount of surgical refusal helps once arrivals exceed what the link can pass, so saturation
takes precedence over whatever rung 3 or 4 had reached.

---

## Two cadences, and why

The engine is driven at 10 Hz but evaluates most of its logic on a slower cadence. The fast one
exists for exactly one thing: **a sub-second burst that a one-second window averages away**. A
burst crossing 500 000 packets/s raises rung 1 at 100 ms and could not raise it at 1 s.

`Metrics::bursts` is the number that distinguishes the two, and it is exported so the choice can
be audited rather than believed.

---

## Hysteresis, and the descent

A rung is *demanded* by one tick and *comes into force* through hysteresis: 2 ticks to rise, 2 to
hold, 5 to fall. The ladder is walked **one rung at a time in both directions** — the comparison
between what is demanded and what is in force is the walk itself, so a spike cannot jump from 0 to
4 and a lull cannot drop from 4 to 0.

The descent matters as much as the climb. When the ladder comes down, the agent **withdraws what
it wrote** rather than waiting for the deadline. An operator watching traffic still being dropped
for the rest of a ten-minute TTL after the agent said it had stood down has been told the system
is off while it is not.

`lorica-ctl tiers` lists the rungs this agent has stood on and the number of transitions.

---

## Every decision expires on its own

`ttl_secs` defaults to **600**, and it is the net under the whole ladder, not the mechanism.
Deadlines are on the kernel's own jiffy clock — measured at startup through a probe map, because
`CONFIG_HZ` has no userspace interface — so a rule written by an agent that then dies expires
without anyone noticing it needed to.

`lorica-ctl rules` exists to establish exactly one property: **no active entry lacks a deadline.**

---

## Defaults

| parameter | default | what it is |
|---|---|---|
| `ttl_secs` | 600 | how long a decision stands without renewal |
| `loaded_level_units` | 16 KiB of backlog | level above which a bucket counts as loaded |
| `mark_share` | 5 % of the bank | rung 1 |
| `limit_share` | 25 % of the bank | rung 2 |
| `burst_per_sec` | 500 000 | fast-cadence burst threshold |
| `entry_per_sec` | 1 000 | rate on a key that makes it confirmable |
| `invalid_per_sec` | 10 000 | above this, the ground becomes `InvalidPacket` rather than `ExactKey` |
| `insufficient_ticks` | 3 | ticks the rung below must be measured insufficient |
| `saturation_ticks` | 3 | ticks of excess before rung 5 |
| `broad_prefix_len` | `/24` | what rung 4 widens to |
| `link_bps` | 1 Gb/s | the drain rungs 5 and 6 compare against |
| `rtbh_enabled` | `false` | rung 6 is opt-in |
| rise / hold / fall | 2 / 2 / 5 ticks | hysteresis |

These are parameters, not measurements. Several — `loaded_level_units` in particular — would be
re-baselined against the burst the bank is actually provisioned with, and the source says so where
each is declared.

---

## What actually happens today

The ladder **tops out at rung 1**. Rungs 3 and 4 need a key whose own counter slot is rising and
rungs 5 and 6 need the bucket bank, and the agent's tick publishes the thirty-four named counters
and neither of those inputs. So both vectors reach the engine empty, no candidate is ever
confirmable, and `written` stays at zero whether the agent is armed or not.

The engine itself is complete and tested — including the refusal to construct a keyless drop, the
descent, and the two cadences. What is missing is upstream of it, in the agent's snapshot. See
[Status](Status).
