---
title: "An SVD Is a Leaf: One Model for EVPN in Neutron"
date: 2026-12-09
draft: true
tags: ["openstack", "neutron", "evpn", "vxlan", "ironic", "networking"]
summary: "Neutron is growing EVPN support in two places at once. They solve the same problem with the same parts. Here is how I think we can model them the same way, using segments, and build it together."
---

Neutron is gaining EVPN support from two directions right now.

The first is the in-tree **EVPN service plugin** together with the OVN agent's
EVPN extension. It started with Type-5 routes for routers and is now adding
Type-2 routes for networks. Each hypervisor runs FRR and a *Single VXLAN
Device* (SVD), and OVN hands MAC/IP bindings to the fabric through it. This
is excellent work, and the agent side in particular has been hardened a lot
over the last few months.

The second is the **`baremetal-l2vni`** mechanism driver in
networking-baremetal, which I wrote, along with the
[Data Center Networks](https://docs.openstack.org/neutron/latest/admin/data-center-networks.html)
admin guide. It attaches Ironic servers to a VXLAN network by binding ports
hierarchically: a VXLAN segment on top, and a dynamic VLAN segment underneath
on whichever leaf switch the server is cabled to.

These look like different features, but they are the same thing. Both take a
fabric-wide VNI, map it to a locally significant VLAN on a VTEP, and let
BGP EVPN do the rest. The only difference is whether the VTEP is a switch in
a rack or a Linux bridge on a hypervisor.

This post explains why I think that matters, what a shared model could look
like, and how we could get there in small steps without throwing away any of
the work already done.

## The same parts, different names

| Concept | EVPN service plugin | `baremetal-l2vni` |
|---|---|---|
| Fabric-wide identifier | `evpn_vni` attribute on the router or network | `segmentation_id` of a `vxlan` segment |
| Locally significant identifier | VLAN on the SVD bridge, in the `vni_vlan_mapping` table | dynamic `vlan` segment on the leaf's `physical_network` |
| Device doing VNI ↔ VLAN | SVD on each hypervisor (`br-evpn` + `vxlan-evpn`) | leaf / ToR switch (or MLAG pair) |
| Control plane | FRR on the hypervisor, BGP EVPN | the switch's BGP EVPN |
| VNI pool | `[evpn] evpn_vni_auto_ranges` in the config file | `vxlan` network segment range (API) |
| VLAN pool | hardcoded 1–4094, one scope for the whole cloud | `vlan` network segment range per `physical_network` (API) |
| Where an operator looks | database tables, then `bridge vlan tunnelshow` on each host | `openstack network segment list` and port binding levels |

Every row is the same concept, but there are two implementations and two ways
of looking at it.

## An SVD is a leaf

A Single VXLAN Device is one VLAN-aware Linux bridge plus one VXLAN device
with `vlan_tunnel` enabled. Each VNI is attached by mapping it to a VLAN on
that bridge:

```text
bridge vlan add dev vxlan-evpn vid 117 tunnel_info id 10042
```

That is exactly how a modern EVPN leaf is built. FRR-based NOSes model a leaf
this way, and vendor leaves do the same thing under their own syntax
(`vlan 117` / `vn-segment 10042`, `interface vlan 117` / `vxlan vni 10042`).
The VLAN is a handle that exists only inside that one device. VLAN 117 on one
leaf has nothing to do with VLAN 117 on the next leaf.

So a hypervisor running an SVD **is a leaf in the fabric**. It peers with BGP
EVPN, it originates Type-2/3/5 routes, and it has its own private 4094-entry
VLAN space. The data center networks guide already describes this model for
switches. The SVD is the same model running on a server.

It is reasonable to see the SVD VLAN as an internal implementation detail.
For one host and one feature, it is. I want to make the case that once you
treat the hypervisor as a leaf, that VLAN becomes something the API should
own and show, just like we already do for leaf switches.

## Why it matters

### 1. VLAN scale

Today the VLAN pool used by the EVPN service plugin is a single scope:

```python
# neutron/db/evpn_db.py
_EVPN_VLAN_RANGE = vni_vlan_allocator.ScopedRange(
    min_val=n_const.MIN_VLAN_TAG, max_val=n_const.MAX_VLAN_TAG,
    physnet='ovn-evpn')
```

Every Type-5 router and every Type-2 network in the whole cloud draws from
that one pool. So a deployment can have at most about 4094 EVPN instances in
total, even though each hypervisor has its own bridge and its own 4094 VLANs.

If each SVD is treated as its own leaf, the limit becomes 4094 *per
hypervisor*, and a hypervisor only needs VLANs for the networks and routers
it actually hosts. The allocator is already most of the way there:
`VNIVLANAllocator` takes separate `ScopedRange`s for the VNI and the VLAN
([change 1000485](https://review.opendev.org/c/openstack/neutron/+/1000485)),
and the agent's `EvpnSvd` already carries an SVD `index`. A second SVD on the
same host is just a second leaf.

There is one real obstacle, and I want to be upfront about it. The server
writes the VLAN-derived interface name into the OVN logical switch:

```text
other_config:dynamic-routing-bridge-ifname=vl-$index-$VID
```

The Northbound DB is cluster-wide, so that name, and therefore the VID, has
to be the same on every chassis. I think this can be solved. For example, the
interface could be named after the VNI (`vl-10042`, which fits easily in
IFNAMSIZ), and each agent would map it to whatever VLAN its own SVD uses.
`loevpn-$VNI` already follows that pattern.

This does change one thing. When a port moves to another host, whether by
live migration or because a router moves to another gateway chassis, it moves
to a different leaf. So it needs a VLAN from the destination SVD, and the old
one is released once nothing on the source still uses it. That is not a new
problem to solve. It is how a baremetal port behaves when it binds behind a
different leaf, and how a real fabric behaves: the VNI follows the workload
and the VLAN stays local. Dynamic segments already handle allocating on bind
and releasing on unbind.

### 2. Visibility and troubleshooting

When a tenant reports "my VM on compute-17 can't reach the baremetal box,"
the first questions are always: which VNI, which VLAN on which device, and is
the mapping actually there?

With segments, the API answers all three:

```console
$ openstack network segment list --network app-net
+---------+--------------+------------------+------------+
| ID      | Network Type | Physical Network | Segment ID |
+---------+--------------+------------------+------------+
| 6f0c... | vxlan        | None             | 10042      |
| 1a9e... | vlan         | svd-compute-17   | 117        |
| 3b44... | vlan         | svd-compute-22   | 117        |
| 9d21... | vlan         | leaf-r12         | 1203       |
+---------+--------------+------------------+------------+
```

Port binding levels then show exactly which path a given port took. Without
segments, you have to query the database or SSH to each host and read
`bridge vlan tunnelshow`.

### 3. Pools belong in the API

`evpn_vni_auto_ranges` is a config file option that does the same job as the
ML2 `vni_ranges` option did before
[network segment ranges](https://docs.openstack.org/neutron/latest/admin/config-network-segment-ranges.html)
existed. Network segment ranges already give us everything here:

- ranges visible and editable through the API, with no service restart;
- per-project ranges for free;
- one place to look for "what VNIs/VLANs are in use and by whom";
- the same policy and quota story as every other segmentation type.

Putting VNIs and VLANs for EVPN into network segment ranges means operators
learn one mechanism, not two.

### 4. Attach behavior to segments, not networks

The Type-2 work adds `evpn_vni` and `evpn_rt` as attributes on the network.
That works for one EVPN attachment per network. But a network can reasonably
participate in more than one: two fabrics, a DCI stretch, or a different
route target per fabric. Segment attributes allow that. Network attributes
allow only one attachment.

Keeping the network resource small and putting fabric-specific properties on
the segment that represents that fabric also matches how `provider:*` already
evolved into multi-segment networks.

### 5. VMs and baremetal on the same network

This is the big one for me. With one model, VMs and Ironic nodes really share
one L2 network:

```text
                    VXLAN segment, VNI 10042 (fabric-wide)
             ┌──────────────────┼───────────────────┐
             │                  │                   │
   VLAN 117 @ svd-compute-17  VLAN 117 @ svd-compute-22  VLAN 1203 @ leaf-r12
     (hypervisor SVD)        (hypervisor SVD)        (ToR switch pair)
             │                  │                   │
            VM-a               VM-b             baremetal-1
```

A VM port binds `vxlan → vlan@svd-<host>`, and an Ironic port binds
`vxlan → vlan@leaf-<rack>`. It is the same hierarchical binding with a
different leaf. Today each of the two efforts covers only half of this
picture.

## What it could look like

Here is a concrete mapping from what the EVPN service plugin stores today to
how it could be expressed with segments:

| Today | With segments |
|---|---|
| `evpn_vni` on a network | a `vxlan` segment on the network. `evpn_vni` can stay as convenience API that creates and shows it |
| `evpn_vni_auto_ranges` (config) | `vxlan` network segment range(s) |
| `_EVPN_VLAN_RANGE` (hardcoded, global) | `vlan` network segment range per SVD `physical_network` |
| `vni_vlan_mapping` row | dynamic `vlan` segment, mapped to its host through segment host mappings |
| `evpn_rt` on a network | attribute of the `vxlan` segment |
| `evpn_l2_instances` | port binding levels (`vxlan` → `vlan`) |
| `vl-$index-$VID` in NB | VNI-derived name in NB, with the VID resolved per chassis by the agent |

None of the OVN, FRR or agent work changes. The OVN options, the agent's
datapath event handling, the SVD plumbing and the Type-5 router path all stay
exactly as they are. What changes is where the server keeps its state and how
that state is shown through the API.

## The paper cuts

I'm not claiming this works today. Here are the gaps I've run into while
building `baremetal-l2vni`, and they are what I'd love to fix together:

- **VXLAN has no `physical_network`.** The tunnel type drivers reject
  `provider:physical_network`, so a deployment can model exactly one VXLAN
  fabric. My
  [evpn-vxlan type spec](https://review.opendev.org/c/openstack/neutron-specs/+/952166)
  proposes a fix.
- **Per-hypervisor physnets mean many ranges.** With one SVD physnet per host,
  creating one VLAN segment range per host is tedious. We need either a range
  that applies to a group of physnets or a default range for SVD physnets.
- **Segment host mappings come from agent `bridge_mappings`.** The OVN agent
  would need to report its SVD physnet(s) so the segments plugin knows which
  host owns which VLAN segment.
- **Ports don't record the segment they're bound to.** Neutron infers the
  segment from the port's subnet, which stops working as soon as a subnet
  spans several segments. That is the normal case for an EVPN L2 network that
  reaches VMs and baremetal. Once VLANs are per leaf, the bound segment is
  exactly what changes when a port migrates, so it should be stored with the
  binding in the database. Ideally it should also be visible through the API,
  so users and operators can see which leaf and VLAN a port is on
  ([RFE 2114451](https://bugs.launchpad.net/neutron/+bug/2114451)).
- **Hierarchical binding for VM ports under OVN.** `baremetal-l2vni` handles
  VNIC type `baremetal`. Normal VM ports would need the same `vxlan → vlan`
  partial binding, and that code should be shared, not written twice.

## Where this goes next: more than one fabric

Many real deployments have more than one VXLAN fabric: a tenant fabric and a
storage fabric, or two pools of Ironic nodes on separate fabrics. Once VXLAN
segments carry a `physical_network` (naming the fabric), the model extends
naturally to a tree of segments:

```text
app-net
├── vxlan  VNI 10042  @ fabric-tenant
│   ├── vlan 117  @ svd-compute-17
│   ├── vlan 117  @ svd-compute-22
│   └── vlan 1203 @ leaf-r12
└── vxlan  VNI 20042  @ fabric-storage
    ├── vlan 310  @ leaf-s01
    └── vlan 310  @ leaf-s02
```

Each fabric gets its own VNI space and its own route targets, and each leaf
gets its own VLAN space. Today the parent/child relationship exists only
implicitly in binding levels. Making it explicit is worth a separate
discussion, but it falls out of the same model rather than needing new
network-level API for every fabric.

### VLAN pools belong to a fabric

With two fabrics, it isn't enough for a leaf to have a VLAN range. Neutron
has to know which fabric each leaf belongs to, so a port bound under
`fabric-storage` only ever draws from the VLAN ranges of leaves on
`fabric-storage`. Today nothing records that relationship. The
`physical_network` names of the VXLAN side and the VLAN side are unrelated
strings.

I don't have a settled answer here, and I'd really welcome ideas from the
Neutron team. Here are the options I can see so far:

- **A parent fabric on the `vlan` network segment range.** An optional
  attribute naming the VXLAN `physical_network` that the range's leaf sits
  under. This reuses an existing API resource and is visible to operators.
  Its cost is that the relationship lives on the range, not on the leaf
  itself.
- **A physnet-to-fabric map.** A small mapping, from config or a new
  lightweight resource, that says which fabric each leaf physnet belongs to.
  It keeps the relationship in one place. But if it lives in config, it has
  the same visibility problem as `evpn_vni_auto_ranges`, and a new resource
  means new API.
- **Let the port tell us.** Ironic already sends the leaf's
  `physical_network` in the binding profile. It could also send the fabric,
  either through the Ironic port's `category` field or through a
  `fabric:leaf` form of the physnet. Hypervisor SVDs would report theirs
  through the agent. This needs no new Neutron data model, but it puts
  topology knowledge in each client.
- **Structured physnet names.** A naming convention such as
  `fabric-tenant.leaf-r12`. It is the simplest option, but it is a convention
  rather than a model, and conventions are hard to validate or change later.

Whichever we choose, the binder should be able to pick the right pool and
reject a binding behind a leaf that isn't on the segment's fabric. That
rejection is far better than a silent misconfiguration. My bias is toward
whatever is the most flexible for Neutron while adding the least new
concepts, and I suspect people closer to the core API will see a better
option than any of these.

### The allocator the EVPN work built is the right foundation

The EVPN service plugin's `VNIVLANAllocator` is a better base for this than
the ML2 type driver tables. `ml2_vxlan_allocations` has no notion of
`physical_network`, so every VNI is global. The new tables already have what
we need:

- `vni_allocations` is scoped by `physnet`, meaning VNIs are unique **per
  fabric**;
- `vlan_allocations` is scoped by `physnet`, meaning VLANs are unique **per
  leaf**;
- `vni_vlan_mapping` records which VLAN carries which VNI, the very thing an
  operator wants to see.

Long term, I'd like a VXLAN-with-fabric type (the evpn-vxlan type proposal)
to allocate from these tables instead of `ml2_vxlan_allocations`, with
segments and network segment ranges as the API view over them. Then the EVPN
service plugin and `baremetal-l2vni` share not just a model but the same
allocation code.

Two things would need to change for that:

- **The mapping has to be 1:N.** `vni_vlan_mapping` currently makes both
  foreign keys unique, so one VNI gets exactly one VLAN. With per-leaf VLANs,
  one VNI maps to one VLAN *per leaf*. The constraint would become "one
  mapping per VNI allocation per VLAN physnet."
- **One owner per VLAN physnet.** `vlan_allocations` and
  `ml2_vlan_allocations` are separate tables. If a leaf's physnet is used by
  both the VLAN type driver and the EVPN binder, they could hand out the same
  VLAN twice. Either a physnet belongs to exactly one of them, or the two
  converge on one table.

## How we could get there together

I'd like each step below to be useful on its own and to change nothing for
existing users:

1. **Agree on vocabulary.** Document that a hypervisor SVD is a leaf and that
   its VLANs are leaf-local. I'm happy to extend the data center networks guide
   with an SVD section.
2. **Decouple the NB interface name from the VID.** Derive it from the VNI and
   resolve the VID on the agent. This is small, and it unblocks everything
   after it.
3. **Scope VLAN allocation per SVD.** Use the existing `ScopedRange` support
   with a per-host scope. The 4094 ceiling becomes per hypervisor. A port
   that migrates takes a VLAN on the destination and releases the old one.
4. **Record the bound segment on the port.** Store it with the binding, and
   optionally expose it through the API (RFE 2114451). This helps routed
   networks, `baremetal-l2vni` and EVPN alike.
5. **Expose the allocations as segments.** Back `evpn_vni` with a `vxlan`
   segment and the per-host VLAN with dynamic `vlan` segments. Move the pools
   to network segment ranges, and keep `evpn_vni` as convenience API.
6. **Move EVPN options to the segment.** Start with the route target.
7. **Share the binding code.** One `vxlan → vlan` hierarchical binder used for
   both hypervisor SVDs and physical leaves.
8. **Multiple fabrics.** `physical_network` on VXLAN segments, building on the
   evpn-vxlan type proposal. Tie each leaf's VLAN ranges to its fabric, and
   back the type with `vni_allocations` / `vlan_allocations` /
   `vni_vlan_mapping` (made 1:N) instead of `ml2_vxlan_allocations`.

I don't want to replace the EVPN service plugin with `baremetal-l2vni`, or the
other way around. I want Neutron to have one model of the fabric that both of
them, and every switch vendor driver, can plug into. The hard engineering
(OVN integration, FRR, the SVD plumbing) is already done. What's left is
mostly agreeing on the model.

The steps above are a starting point, not a finished design. What I care
about is that Neutron ends up with the best approach: one that is flexible
enough for hypervisor SVDs, physical leaves and multiple fabrics, without
piling on complexity for operators who have just one of them. If there's a
simpler way to get there than what I've sketched here, I'd much rather we
build that.

If this resonates, or if you think I've got something wrong, I'd really like
to talk it through, whether in review, on the mailing list, at the Neutron
drivers meeting or at the next PTG.
