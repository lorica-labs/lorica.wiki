# Deployment profiles

Three profiles, and the one thing they actually decide: **how much kernel memory this deployment
is allowed to lock**. Every map size is derived from that budget rather than chosen, and a
configuration that does not fit is refused at compile time rather than at load time.

Implementation:
[`crates/lorica-policy/src/profile.rs`](https://github.com/lorica-labs/lorica/blob/main/crates/lorica-policy/src/profile.rs).

---

## Why a budget and not a size

A table dimensioned for the worst case runs to gigabytes of kernel memory. That does not fit on a
four-gigabyte VPS, and — this is the part that makes it dangerous rather than merely wasteful —
**it is invisible in the RSS of any process** while being entirely real. `top` will show you an
agent using 3 MiB while the kernel holds 200 MiB on its behalf.

So the direction is inverted: the operator names a deployment, the deployment names a budget, and
the budget derives the sizes.

| profile | memlock budget | default mitigation reserve | who it is for |
|---|---|---|---|
| `vps` | **32 MiB** | 16 384 entries | a two-to-four gigabyte VPS. A percent or so of its memory for structures it cannot see |
| `host` | **256 MiB** | 262 144 entries | a dedicated host, with room for a real blocklist |
| `gateway` | **1024 MiB** | 1 048 576 entries | sized for somebody else's traffic, and expected to be provisioned for it |

These are **choices, not measurements**, and the reasoning is the whole content of the number.

## The mitigation reserve

Room left in the unified list for entries the mitigation adds *while running*. A list sized
exactly for the operator's rules would have nowhere to put a blocked source, which is the entire
point of having a list.

It is also what sizes the counter map: the named counters come first, then **one slot per entry
the list can hold**, so that a per-entry counter exists for every entry that could ever be
written. That per-entry slot is what makes a refusal confirmable — see
[Response ladder](Response-ladder).

---

## The cost model

```
memlock =  unified_list_entries × 208
         + counter_entries      × 8 × possible_cpus
         + bank_buckets         × 64
```

**The list charges the slab, not the kernel's own figure.** Filling a million prefixes moved
`SUnreclaim` by 203 112 KiB — 208 bytes an entry — while the map reported 104 through `memlock`.
The kernel counts the nodes it allocated at their nominal size; the slab rounds every one of them
up, and the trie also allocates intermediate nodes `memlock` never reports. The ratio came out at
1.999. The previous estimate of 192 bytes undercharged by 8 %, which is the dangerous direction: a
configuration that fits the model and not the slab is refused by the machine rather than by the
compiler.

**The counter map charges `8 × cpus`**, and it charged eight more until recently. It was a
`PERCPU_ARRAY`, which holds one eight-byte value per possible processor *and* one pointer per
entry in the `pptrs` table that finds them — measured at 40 bytes an entry on four processors,
where the values alone account for 32. It is now one flat `ARRAY` striped by processor, which has
no `pptrs`, so the pointer is gone. What replaces it — at most seven slots of stripe padding per
processor, one page of rounding — does not scale with the entry count and is under a percent at
any size a profile asks for. Both are in the *un*charged direction, so the model stays
conservative.

Measured, on a four-processor target:

| counter slots | per-CPU array | flat striped array |
|---|---|---|
| 4 096 | 164 224 B | 135 168 B (−17.7 %) |
| 50 000 | 2 000 384 B | 1 605 632 B (−19.7 %) |

**The bank is not per-CPU**, so no processor count multiplies it: 1 024 buckets × 64 bytes = 64
KiB, the same on every profile. It is in the model anyway — a map the budget does not know about
is kernel memory nobody counted, and a profile then passes its own audit while overrunning its
limit.

The model is stated for **8 possible processors** and the loader recomputes it from the machine it
is on.

## Not in the budget: the two flat tables

`CLASS24` and `OA_TABLE` are `.bss` globals, 4 MiB and 16 MiB, **20 MiB fixed on every profile**.
They do not scale with the configuration — that is the whole reason they exist — so they are a
constant a reader adds rather than a term in the formula.

The bucketised cuckoo alternative is the same 16 MiB under a different name, and
`CUCKOO_BYTES == OA_BYTES` is asserted at compile time so the budget cannot drift between the two.

---

## What refusal looks like

```
this configuration needs 41943040 bytes and the vps profile allows 33554432
```

The snapshot is not published and the previous one stays in place. Every refusal in this builder
is a **whole-snapshot** refusal: there is no partial publication and no truncation, so the caller
keeps the older answer rather than a wrong one.

Two other refusals are worth recognising because they are about representability rather than
size:

- **A prefix at or shorter than `/24` carrying `Continue`, `RateLimit` or `Mark`.** Two bits spell
  four codes and all four are taken. Rounding to the nearest verdict would silently change what
  the rule does. The same verdicts on a `/25` to `/32` are fine — the tag has three bits for them.
- **An expansion past the bound.** A `/25` is 128 keys and a mistyped prefix length is the
  cheapest way to ask for a million. One exception inside a short prefix also costs a full block
  of up to 255 filling keys, and those count against the same bound.

---

## Product tiers, and how they map

The profiles above are a *sizing* concept. They are not the same thing as the product tiers the
project is aiming at, which are:

| tier | what it is | state |
|---|---|---|
| **open source, one host** | this repository. `vps` and `host` profiles, one agent, one interface | in progress — see [Status](Status) |
| **managed / upstream filtering** | filtering in front of the customer, the shape TCPShield occupies | not started, not in this repository |

Rung 6 (`Rtbh`) is the only place the two touch: it asks an upstream to blackhole a prefix, which
is the boundary between what one host can do and what it can only request. It is opt-in and
disabled by default.
