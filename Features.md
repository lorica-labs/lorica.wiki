# Features

One section per pipeline stage: what it decides, what it costs, and whether it acts today. The
order is the order a packet meets them.

Legend: **enforced** — acts with no configuration · **behind a policy bit** — counts, and would
act if the bit were set, which nothing can currently do (see [Status](Status)).

---

## Parsing — enforced

Ethernet, VLAN, IPv4/IPv6, TCP/UDP/ICMP, with a bounded encapsulation depth. Every refusal is a
distinct counter, and five of the seven are drops.

| refusal | counter | verdict |
|---|---|---|
| header shorter than the frame claims | `parse_truncated` | drop |
| encapsulation deeper than the bound | `parse_depth_exceeded` | drop |
| IP total length inconsistent with what arrived | `sanity_ip_length` | drop |
| L4 length inconsistent with the IP payload | `sanity_l4_length` | drop |
| impossible TCP flag combination | `sanity_tcp_flags` | drop |
| IP options present, and not accepted | `sanity_ip_options_refused` | drop |
| an encapsulation this program does not know | `parse_unknown_encap` | **pass** |

The last one passes on purpose: an unknown encapsulation is this program's ignorance, not the
packet's fault, and dropping on ignorance is how a filter breaks a protocol its author had not
heard of.

The IPv4 option chain is deliberately not walked. Walking an attacker-controlled option list is
the loop the verifier refuses, and options are refused wholesale instead.

**Cost:** 546 instructions per packet, the largest single item in the pipeline and the one that
was optimised hardest — inlining the parsers took the whole path from 243 ns to 70 ns, and
removing a 60-byte zeroing memset that was 15.8 % of all cycles took most of that.

---

## Stage 2 — ICMP — behind a policy bit

Path-MTU discovery and neighbour discovery **always pass**, unconditionally, and are counted
(`icmp_path_mtu_passed`, `icmp_neighbor_passed`). Dropping path-MTU messages is how a filter
silently breaks every connection that needs to fragment, and it is a mistake common enough to be
worth a hard rule rather than a default.

Echo and everything else are counted and pass unless their bits are set:
`icmp_echo_dropped`, `icmp_other_dropped`.

---

## Stage 3 — the source list — enforced, but empty

Two structures behind one stage, consulted in precedence order.

**The flat tables** answer every IPv4 prefix at or shorter than `/24` in *one memory access*, and
`/25` to `/32` in one more:

```
CLASS24   2^24 × 2 bits =  4 MiB   00 nothing · 01 deny · 10 allow · 11 consult the table
OA_TABLE  2^21 × 8 B    = 16 MiB   u32 key + u32 tag, Robin Hood open addressing
```

They are `.bss` globals rather than maps, which is the whole lever: a global is one `LDX` off a
pointer the verifier materialises, so this stage adds **zero helper calls** to the packet path.
They replaced an `LPM_TRIE` walk that cost 116 ns at one entry and **414 ns at one million**, for
198 MiB of kernel memory; these cost the same at one entry as at ten million, for 20 MiB fixed.

**The trie survives** for what the tables cannot hold: IPv6, and the exact keys the detection loop
writes with a per-entry deadline. The split is by lifetime, not by address family — operator
blocklists are large, static and rebuilt whole; detection entries are few, short-lived and expire
on their own.

Counters: `lpm_allow_exit`, `lpm_drop_hit`, `lpm_scope_miss`, `lpm_expired`, `bogon_refused`.

> **Today both structures are empty**: the agent never loads a compiled blocklist, and the ladder
> never writes a detection entry. The stage runs and answers "nothing configured" for every
> address.

### Why sixteen probes, and why not twelve

The probe sequence is written out sixteen times rather than looped, because a loop bounded by an
attacker-influenced index is what the verifier refuses. Shortening it was the obvious saving and
simulation closed the question:

```
worst probe length      8    9   10   11   12   13   14   15   16
scattered /32           5  170  438  253   92   26   14    2    -
whole /24 blocks        2  162  441  258   99   26    9    1    2
```

A thousand key sets per shape at the maximum permitted load. `P(worst ≥ 12)` is 13.4 %, so K=12
would refuse roughly one configuration in seven to save ~34 instructions — and the hash is not
keyed, so that refusal is **permanent for that operator**, with no re-seed to try.

The same table shows the current constant is not a bound either: `P(worst ≥ 16)` is 0.2 % on the
block shape the builder actually emits. "Robin Hood insertion cannot fail" is true of the
algorithm and false of the algorithm under a compiled bound.

A **bucketised cuckoo** alternative removes the cliff — two buckets of eight lanes, eight-bit
signatures compared eight at a time, zero insertion failures over 2.1 billion insertions, worst
displacement chain 6. It is implemented behind `--features blocklist-cuckoo` and measures 1 608
fewer JITed bytes and 315 fewer instructions. It is not the default; see [Status](Status).

### The self-validating slot

Publishing a snapshot is one copy over a live 20 MiB value, and the packet path can read it
halfway through. Eight bits of every tag hold a fingerprint of the key it was written with, so a
slot torn between two snapshots is *detected* with probability 255/256 and read as holding
somebody else. **The failure direction inverts: a wrongly dropped packet becomes a wrongly passed
one**, which is the direction this design accepts everywhere else.

---

## Stage 4 — fragments — enforced

The first fragment carries the transport header and is checked like any packet, then counted
(`fragment_first_passed`). Later fragments carry no header, so there is nothing to be coherent
about: they are dropped (`fragment_later_dropped`) unless the policy bit allows them
(`fragment_later_allowed`).

---

## Stage 5 — reverse path — behind a policy bit

`bpf_fib_lookup` against the ingress interface. Three outcomes are counted separately because the
policy differs between them: no route at all (`urpf_no_route`) is what a convergence window looks
like; a route out of the wrong interface (`urpf_wrong_interface`) is what a spoofed source looks
like; and `urpf_lookup_unsupported` is every frame on a host that does not forward.

**It is the most expensive call in the program by a factor of five** — 48 ns against 9 ns for an
LPM lookup — which is why it has a counter kind of its own in the instrumented build rather than
being folded into the map-lookup total.

---

## Stage 6 — signatures — counted, not enforced

Ten vectors, matched on the parsed view with no additional packet access.

| vector | counter |
|---|---|
| DNS amplification | `signature_amp_dns` |
| NTP amplification | `signature_amp_ntp` |
| SSDP amplification | `signature_amp_ssdp` |
| memcached amplification | `signature_amp_memcached` |
| RakNet amplification | `signature_amp_raknet` |
| source port equal to destination port | `signature_loopy_port_pair` |
| fragmentation abuse | `signature_frag_abuse` |
| impossible TCP flags | `signature_impossible_tcp_flags` |
| length inconsistent with the claimed protocol | `signature_length_mismatch` |

**The counter is bumped before the policy is consulted**, deliberately: the count is what an
operator reads to decide whether arming the stage is safe, so it has to move in the mode where
nothing is armed. That is the only way the decision is informed.

The catalogue is a load-time word, one bit per vector. The verifier reads `.rodata` as constant
and **removes an unarmed vector from the program before it is JITed** — so the size of the object
is a function of the configuration, not of the catalogue. A six-of-ten game host is 7 235 JITed
bytes where the whole catalogue is 7 572.

A signature match is a **candidate**, never a ground for a refusal on its own. It can raise the
ladder to rung 1 or 2, and no further.

---

## Stage 7 — leaky buckets — counted, not enforced

1 024 buckets, each on a 64-byte cache line of its own, indexed by a keyed multiply-shift hash of
the source address. The key is drawn from `/dev/urandom` at every load, so two sources that
collide on one host do not collide on another or after a restart.

**Shared and lock-free**, and the measurement that chose it:

| layout | uncontended | under a concentrated attack |
|---|---|---|
| per-CPU | 85 ns, scales 3.83× | dilutes enforcement to exactly 1/N — a flood across source ports collects 4× the budget for free |
| shared, `bpf_spin_lock` | 107 ns | **1 988 ns and 0.24× of one core** — it collapses under the attack it exists to handle |
| shared, lock-free | 84 ns | 250 ns |

The retained layout tolerates lost updates, and the direction of the error is why that is
defensible: **a lost update runs the level low**, so the ceiling arrives later and enforcement
comes out more permissive. The error is always non-detection, never a conformant flow refused.

Counters: `bucket_over_budget`, `bucket_marked`.

Like signatures, bucket pressure is a **candidate**. Two sources necessarily share a bucket — that
is the pigeonhole principle, not a hashing weakness — so a full bucket names no one.

---

## Not in this program

- **SYN cookies.** A separate module on a higher kernel floor.
- **Anything above one host.** No BGP announcement is made by this program; rung 6 asks an
  upstream and refuses nothing itself.
- **IPv6 in the flat tables.** `CLASS24` indexes 24 bits of a 32-bit address and a slot key is a
  `u32`; IPv6 falls through to the trie, which is now most of what the trie is for.
- **Rate limiting or marking on a prefix at or shorter than `/24`.** Two bits spell four codes and
  all four are taken. The builder refuses those rules rather than rounding them to the nearest
  verdict.
