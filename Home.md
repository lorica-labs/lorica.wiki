# Lorica wiki

An XDP packet filter for a single Linux host. This wiki carries the parts that do **not** version
with the code — concepts, budgets, method, project state. Anything that has to match the binary
you are running lives in the repository instead, next to the code that would break it.

## Where things are

| you want | here or in the repo |
|---|---|
| what runs today and what does not | **[Status](Status)** |
| what each pipeline stage does | **[Features](Features)** |
| the seven rungs and what confirms a refusal | **[Response ladder](Response-ladder)** |
| memlock budgets and how map sizes are derived | **[Deployment profiles](Deployment-profiles)** |
| why a figure is in instructions and not nanoseconds | **[Measurement method](Measurement-method)** |
| install, run, options, failure modes | [docs/install.md](https://github.com/lorica-labs/lorica/blob/main/docs/install.md) |
| day-two operation | [docs/usage.md](https://github.com/lorica-labs/lorica/blob/main/docs/usage.md) |
| what it costs and cannot hold | [docs/limits.md](https://github.com/lorica-labs/lorica/blob/main/docs/limits.md) |
| how it is built and why | [docs/architecture.md](https://github.com/lorica-labs/lorica/blob/main/docs/architecture.md) |
| reproducing any published number | [bench/README.md](https://github.com/lorica-labs/lorica/blob/main/bench/README.md) |
| the provenance of every number | [bench/results/INDEX.md](https://github.com/lorica-labs/lorica/blob/main/bench/results/INDEX.md) |

## The short version

Seven stages in the kernel, one agent in userspace. The kernel decides nothing it cannot decide
from the packet in front of it; anything needing history, aggregation or policy happens in the
agent and comes back as a map write.

**Today it enforces what you tell it to and nothing it decided on its own.** It drops malformed
and impossible packets unconditionally, refuses the sources a configuration names, and arms the
amplification catalogue and the leaky buckets when you ask it to. What it cannot yet do is find
an attacker for you: the detection ladder tops out at the rung below its first refusal, and the
reverse-path check counts without enforcing. [Status](Status) has the detail and the reason for
each.

## Two rules the design is built on

**A drop can never rest on state another source can move.** With 1 024 buckets and any realistic
number of sources, two sources necessarily share a bucket — pigeonhole, not hashing quality. So
buckets and probabilistic signatures produce *candidates*; every refusal is confirmed by an exact
key or by a packet that is objectively invalid. It is enforced by the type system, not by review:
a decision that refuses traffic cannot be constructed without naming the key it refuses.

**No metric carries a label an attacker chooses.** No source IP, port, flow id or ASN. An
adversary rotating sources would otherwise grow your time-series database at will, turning your
monitoring into an amplifier. The series count is fixed at compile time and a test fails past a
checked-in ceiling.

## For readers coming from research

The measurement discipline is probably the most transferable part of this repository, and it is
written down rather than implied: the unit of record on the packet path is the **instruction**,
because cycles on this guest drift 6.5 % between runs while instruction counts reproduce to
0.06 %. Baselines are kept beside the measurements that subtract them. Ceilings are asserted
against the compiled object so growth breaks a build. See [Measurement method](Measurement-method).

Where a design choice was made against a measured alternative, the alternative and its number are
in the module header that made the choice — that convention is enforced in review and is what
`CONTRIBUTING.md` asks for.

Licensed Apache-2.0 or MIT, at your option.
