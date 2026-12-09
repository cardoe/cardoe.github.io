---
title: "Every Hypervisor Is a Leaf: Modeling EVPN in Neutron with Segments"
date: 2026-12-09
draft: true
tags: ["openstack", "neutron", "evpn", "vxlan", "ironic", "networking"]
summary: "Neutron is growing EVPN support in two places at once. They solve the same problem with the same parts. Here is how I think we can model them the same way, using segments, and build it together."
---

Neutron is gaining EVPN support from two directions right now.

The first is the in-tree **EVPN service plugin** together with the OVN agent's
EVPN extension. It started with Type-5 routes for routers
([spec](https://review.opendev.org/c/openstack/neutron-specs/+/982256)) and is now adding Type-2 routes for
networks ([spec](https://review.opendev.org/c/openstack/neutron-specs/+/1004908)). Each hypervisor runs FRR and a *Single VXLAN
Device* (SVD), and OVN hands MAC/IP bindings to the fabric through it. This
is excellent work, and the agent side in particular has been hardened a lot
over the last few months.

The second is the
[**`baremetal-l2vni`**](https://docs.openstack.org/networking-baremetal/latest/configuration/ml2/l2vni-mechanism-driver.html)
mechanism driver in networking-baremetal
([code](https://opendev.org/openstack/networking-baremetal/src/commit/077de76df258547fa9c11f9a44a5ff1e182423dd/networking_baremetal/plugins/ml2/baremetal_l2vni_mapping.py)), along with the
[Data Center Networks](https://docs.openstack.org/neutron/latest/admin/data-center-networks.html)
admin guide. It attaches Ironic servers to a VXLAN network by binding ports
hierarchically: a VXLAN segment on top, and a dynamic VLAN segment underneath
on whichever leaf switch the server is cabled to.

These look like different features, but they are the same thing. Both take a
fabric-wide VNI, map it to a locally significant VLAN on a VTEP, and let
BGP EVPN do the rest. The only difference is whether the VTEP is a switch in
a rack or a Linux bridge on a hypervisor. Every hypervisor that joins the
fabric through the EVPN agent is a leaf, and Neutron should model it as one.

This post explains why I think that matters, what a shared model could look
like, and how we could get there in small steps without throwing away any of
the work already done.

## The same parts, different names

| Concept | EVPN service plugin | `baremetal-l2vni` |
|---|---|---|
| Fabric-wide identifier (L2VNI) | `evpn_vni` attribute on the network (Type-2) | `segmentation_id` of a `vxlan` segment |
| Locally significant identifier | VLAN on the SVD bridge, in the `vni_vlan_mapping` table | dynamic `vlan` segment on the leaf's `physical_network` |
| Device doing VNI ↔ VLAN | SVD on each hypervisor (`br-evpn` + `vxlan-evpn`) | leaf / ToR switch (or MLAG pair) |
| Control plane | FRR on the hypervisor, BGP EVPN | the switch's BGP EVPN |
| L2VNI pool | `[evpn] evpn_vni_auto_ranges` in the config file (proposed) | `vxlan` network segment range (API) |
| VLAN pool | hardcoded 1–4094, one scope for the whole cloud | `vlan` network segment range per `physical_network` (API) |
| Where an operator looks | database tables, then `bridge vlan tunnelshow` on each host | `openstack network segment list` |

Every row is the same concept, but there are two implementations and two ways
of looking at it.

The comparison is with the **network** side of the EVPN work, meaning Type-2
routes and L2VNIs. The `evpn_vni` on a **router** is a different thing: it is
the L3VNI for Type-5 routes. It has no counterpart in `baremetal-l2vni`, and I
like it where it is. Its API stays exactly as it is. Routers do share the SVD
VLAN pool with networks, though, so the per-host VLAN change below applies to
router VLANs too. Routers have no segments, so in this phase their per-host
VLANs would stay internal rather than show up as segments.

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

Today the VLAN pool used by the EVPN service plugin is a single scope
([`evpn_db.py`](https://opendev.org/openstack/neutron/src/commit/6cd3ef4da140ea5ef35a416c5d9c132b5ee8c0f6/neutron/db/evpn_db.py#L34-L39)):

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
hypervisor*. A hypervisor only needs VLANs for the networks and routers
whose datapaths are local to it. In OVN that is more than the networks with a
port bound there: a network reached through a distributed router is local as
well, and so is everything on a gateway chassis. That set is still far smaller
than the whole cloud. The allocator is already most of the way there:
`VNIVLANAllocator` takes separate `ScopedRange`s for the VNI and the VLAN
([change 1000485](https://review.opendev.org/c/openstack/neutron/+/1000485)),
and the agent's `EvpnSvd` already carries an SVD `index`. A second SVD on the
same host is just a second leaf.

There is one real obstacle, and I want to be upfront about it. The server
writes the VLAN-derived interface name into the OVN logical switch
([`commands.py`](https://opendev.org/openstack/neutron/src/commit/6cd3ef4da140ea5ef35a416c5d9c132b5ee8c0f6/neutron/services/evpn/commands.py#L81-L83)):

```text
other_config:dynamic-routing-bridge-ifname=vl-$index-$VID
```

The Northbound DB is cluster-wide, so that name, and therefore the VID, has
to be the same on every chassis. I think this can be solved. For example, the
interface could be named after the SVD index and the VNI (`vl-$index-$VNI`,
for example `vl-0-10042`; even `vl-1-16777215` fits in IFNAMSIZ), and each
agent would map it to whatever VLAN its own SVD uses. The index is already
the same on every hypervisor in a deployment, so the name stays
host-independent. `loevpn-$VNI` already follows the same pattern.

This does change one thing. When a workload moves to another host, whether
by live migration or because a router moves to another gateway chassis, it
moves to a different leaf. It needs a VLAN from the destination SVD, and the
old one is released once nothing on the source still uses it. That is how a
baremetal port behaves when it binds behind a different leaf, and how a real
fabric behaves: the VNI follows the workload and the VLAN stays local.

The trigger is different from baremetal, though. Because of the datapath
locality above, a chassis can need a VLAN for a network even when no port on
that network is bound there. So allocation can't hang off port binding alone.
It has to follow the same datapath events the Type-2 agent series already
provisions from ([1018667](https://review.opendev.org/c/openstack/neutron/+/1018667)).

### Why the server, and not just the agent?

There's an obvious objection here, and it's a good one. Neutron already has a
host-local VLAN that it deliberately keeps internal: the OVS agent's local
VLANs on `br-int`. Once the NB name no longer contains the VID, the server
doesn't need to know the VID at all. The simplest design would be for each
agent to pick its VLANs locally, which gets the scale win with no segments,
no per-host physnets and no ranges.

If we only cared about scale, I'd agree. I think server-owned allocation is
worth it for three reasons:

- **One binder for VMs and baremetal.** A physical leaf's VLAN *must* be owned
  by the server, because the server is what pushes it to the switch. If the
  SVD's VLAN lives in the same model, VMs and baremetal share one binding path
  and one set of tools.
- **Visible through the API.** The `br-int` local VLAN is purely internal to
  OVS. The SVD's VLAN is the key that FRR's zebra and the kernel bridge use
  to tie a VNI to its SVI, and it differs from host to host. Answering "which
  VLAN is VNI 10042 on compute-17?" is exactly what an operator needs while
  debugging, and today that means logging in to the host.
- **Durable state.** An agent restart or a host rebuild finds its allocations
  in the server. It doesn't have to re-derive them from the kernel and hope
  nothing else changed.

Concretely, the agent would see a datapath become local, ask the server for
the VLAN for that VNI on its SVD, and get back an allocation the server has
recorded (as a dynamic segment with a host mapping). It would tell the server
when the datapath goes away. A per-chassis map in the NB DB is another
possible transport. Even if we land on local allocation, step 2 below is
worth doing on its own.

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

Neutron already stores the segment a port is bound to at each binding level
(`ml2_port_binding_levels.segment_id`), but it isn't exposed through the API.
Exposing it would show exactly which path a given port took. Without any of
this, you have to query the database or SSH to each host and read
`bridge vlan tunnelshow`.

### 3. Pools belong in the API

`evpn_vni_auto_ranges` (proposed for routers in
[1016410](https://review.opendev.org/c/openstack/neutron/+/1016410) and for networks in
[1016590](https://review.opendev.org/c/openstack/neutron/+/1016590)) is a config file option that does the same job as the
ML2 `vni_ranges` option did before
[network segment ranges](https://docs.openstack.org/neutron/latest/admin/config-network-segment-ranges.html)
existed. Network segment ranges already give us everything here:

- ranges visible and editable through the API, with no service restart;
- per-project ranges for free;
- one place to look for "what VNIs/VLANs are in use and by whom";
- the same policy and quota story as every other segmentation type.

Putting VNIs and VLANs for EVPN into network segment ranges means operators
learn one mechanism, not two.

Today `evpn_vni_auto_ranges` serves both router L3VNIs and network L2VNIs.
This post is only about the network side. Whether router L3VNIs should come
from a network segment range as well (I think they should) is a separate
discussion for a later phase.

### 4. Configure on segments, not networks

The Type-2 work adds `evpn_vni` and `evpn_rt` as attributes on the network
([spec](https://review.opendev.org/c/openstack/neutron-specs/+/1004908),
[API definition](https://review.opendev.org/c/openstack/neutron-lib/+/1013380)).
With a single fabric that works: several route targets can be handled as a
list on the network. I'd still prefer fabric-specific settings to live on the
segment that represents the fabric, because it keeps the network resource
small and matches how `provider:*` evolved into multi-segment networks.

The case where this really matters is more than one fabric, where each fabric
needs its own VNI and route targets. I'll cover that in a follow-up post.
Segments can't carry extension attributes today, so this would need a new
API extension either way.

### 5. VMs and baremetal on the same network

This is the big one for me. With one model, VMs and Ironic nodes really share
one L2 network:

```text
                    VXLAN segment, VNI 10042 (fabric-wide)
          ┌─────────────────────────┼─────────────────────────┐
          │                         │                         │
  VLAN 117 @ svd-compute-17  VLAN 117 @ svd-compute-22  VLAN 1203 @ leaf-r12
     (hypervisor SVD)          (hypervisor SVD)        (ToR switch pair)
          │                         │                         │
         VM-a                      VM-b                  baremetal-1
```

A VM port binds `vxlan → vlan@svd-<host>`, and an Ironic port binds
`vxlan → vlan@leaf-<rack>`. It is the same hierarchical binding with a
different leaf.

The fabric already joins anything that shares a VNI. What blocks this today
is that the two features store the VNI in different places. The EVPN plugin
keeps it as an `evpn_vni` attribute on an OVN network (normally Geneve), while
`baremetal-l2vni` reads it from the `segmentation_id` of a `vxlan` segment.
Neither binder can see the other's network. Storing the VNI in one place
fixes that.

## What it could look like

Here is a concrete mapping from what the EVPN service plugin stores today to
how it could be expressed with segments:

| Today | With segments |
|---|---|
| `evpn_vni` on a network (L2VNI) | a `vxlan` segment on the network. `evpn_vni` can stay as convenience API that creates and shows it |
| `evpn_vni_auto_ranges` (config), for networks | `vxlan` network segment range(s) |
| `_EVPN_VLAN_RANGE` (hardcoded, global) | `vlan` network segment range per SVD `physical_network` |
| `vni_vlan_mapping` row | dynamic `vlan` segment, mapped to its host through segment host mappings |
| `evpn_rt` on a network | attribute of the `vxlan` segment |
| `evpn_l2_instances` | port binding levels (`vxlan` → `vlan`) |
| `vl-$index-$VID` in NB | `vl-$index-$VNI` in NB, with the VID resolved per chassis by the agent |

The OVN integration, the FRR configuration and the SVD plumbing all stay
as they are. The agent changes in one respect: it learns each VNI's VID
from the server (as described above) instead of finding it in the NB DB, and
it tells the server when a datapath becomes local or goes away. Most of the
change is in where the server keeps its state and how that state is shown
through the API.

## The paper cuts

I'm not claiming this works today. Here are the gaps I've run into while
building `baremetal-l2vni`, and they are what I'd love to fix together:

- **Who owns the SVD VLANs?** A dynamic `vlan` segment is allocated by the ML2
  VLAN type driver. Since
  [9bdccd93e3](https://opendev.org/openstack/neutron/commit/9bdccd93e3add56b00a94af05364298a9543fec9),
  ML2 derives free IDs from `networksegments` itself (unique on type,
  physnet and segmentation ID), so it no longer fills
  `ml2_vlan_allocations` with rows. The EVPN plugin meanwhile has its own
  `vlan_allocations` and `vni_vlan_mapping` tables. Two owners for the same
  VLANs can hand out the same one twice, so we need exactly one. Either SVD
  VLANs become ordinary segments and ML2's allocation covers them, or a
  driver allocates from the EVPN tables and shows the result as segments.
  This is a design decision, not a paper cut, and I'd like to make it
  together.
- **A range per hypervisor.** The VLAN type driver rejects any physnet
  without a range (`physical_network '...' unknown`), so one SVD physnet per
  host means one VLAN range per host. That should be one range that applies
  to every SVD physnet, or something that removes the need for per-host
  ranges entirely.
- **The VNI-to-VLAN mapping is 1:1.** If the EVPN tables stay the owner,
  `vni_vlan_mapping` has to change: it makes both foreign keys unique, so one
  VNI gets exactly one VLAN. With per-leaf VLANs, one VNI maps to one VLAN
  *per leaf*.
- **Segment host mappings come from agent `bridge_mappings`.** The OVN agent
  would need to report its SVD physnet(s) so the segments plugin knows which
  host owns which VLAN segment.
- **The bound segment isn't exposed or used.** Neutron stores the segment at
  each binding level, but the API doesn't show it. IPAM and routed networks
  still look up the segment from the port's subnet, which stops working once
  a subnet spans several segments. That is the normal case for an EVPN L2
  network that reaches VMs and baremetal. Once VLANs are per leaf, the bound
  segment is exactly what changes when a workload migrates, so it should be
  visible through the API and used in place of the subnet lookup
  ([RFE 2114451](https://bugs.launchpad.net/neutron/+bug/2114451)).
- **Hierarchical binding for VM ports under OVN.** `baremetal-l2vni` handles
  VNIC type `baremetal`. Normal VM ports would need the same `vxlan → vlan`
  partial binding, and that code should be shared, not written twice.

## What I'm leaving for later

Some deployments have more than one VXLAN fabric, and the segment model
extends to that naturally. But it raises its own questions, so I'll write it
up separately. Everything in this post stands on its own with a single
fabric.

The same goes for router L3VNIs. The router `evpn_vni` stays as it is. I'd
like its pool to come from a network segment range eventually too, but that
can follow once we agree on the network side.

## How we could get there together

I'd like each step below to be useful on its own and to change nothing for
existing users:

1. **Agree on vocabulary.** Document that a hypervisor SVD is a leaf and that
   its VLANs are leaf-local. I'm happy to extend the data center networks guide
   with an SVD section.
2. **Decouple the NB interface name from the VID.** Derive it from the SVD
   index and the VNI, and resolve the VID on the agent. This is small, it's useful even if
   we stop here, and it unblocks everything after it.
3. **Scope VLAN allocation per SVD.** Decide who owns SVD VLANs, allocate
   them per host when a datapath becomes local, and release them when it goes
   away. The 4094 ceiling becomes per hypervisor, for networks and routers
   alike.
4. **Expose the bound segment.** Show it through the API, and use it in place
   of the subnet lookup (RFE 2114451). This helps routed
   networks, `baremetal-l2vni` and EVPN alike.
5. **Expose the allocations as segments.** Back `evpn_vni` with a `vxlan`
   segment and the per-host VLAN with dynamic `vlan` segments. Move the pools
   to network segment ranges, and keep `evpn_vni` as convenience API.
6. **Move EVPN options to the segment.** Start with the route target.
7. **Share the binding code.** One `vxlan → vlan` hierarchical binder used for
   both hypervisor SVDs and physical leaves.

I don't want to replace the EVPN service plugin with `baremetal-l2vni`, or the
other way around. I want Neutron to have one model of the fabric that both of
them, and every switch vendor driver, can plug into. The hard engineering
(OVN integration, FRR, the SVD plumbing) is already done. What's left is
mostly agreeing on the model.

The steps above are a starting point, not a finished design. What I care
about is that Neutron ends up with the best approach: one that is flexible
enough for both hypervisor SVDs and physical leaves, without piling on
complexity for operators who only have one of them. If there's a
simpler way to get there than what I've sketched here, I'd much rather we
build that.

If this resonates, or if you think I've got something wrong, I'd really like
to talk it through, whether in review, on the mailing list, at the Neutron
drivers meeting or at the next PTG.

## References

**Specs**

- [BGP EVPN Type-5 route support](https://review.opendev.org/c/openstack/neutron-specs/+/982256) (routers, L3VNI)
- [BGP EVPN Type-2 route advertisement](https://review.opendev.org/c/openstack/neutron-specs/+/1004908) (networks, L2VNI)
- [EVPN Type-5 with distributed routing](https://review.opendev.org/c/openstack/neutron-specs/+/1004590)
- [Underlay VXLAN support / evpn-vxlan type](https://review.opendev.org/c/openstack/neutron-specs/+/952166)

**EVPN Type-2 (network) series in review**

- [neutron-lib: EVPN Type-2 network API definition](https://review.opendev.org/c/openstack/neutron-lib/+/1013380)
- [Add database model for L2 EVPN instances](https://review.opendev.org/c/openstack/neutron/+/1012742)
- [Add configurable automatic VNI ranges for Type-5](https://review.opendev.org/c/openstack/neutron/+/1016410)
- [Add configurable automatic VNI range for Type-2](https://review.opendev.org/c/openstack/neutron/+/1016590)
- [Add OVN command to set Type-2 network EVPN options](https://review.opendev.org/c/openstack/neutron/+/1019532)
- [Wire Type-2 network EVPN options via ovn_client](https://review.opendev.org/c/openstack/neutron/+/1019533)
- [Provision EVPN Type-2 interfaces from datapath events](https://review.opendev.org/c/openstack/neutron/+/1018667)
- [Reconcile EVPN Type-2 route targets in FRR](https://review.opendev.org/c/openstack/neutron/+/1018668)

**Allocator and SVD**

- [Use separate VNI and VLAN ScopedRanges in VNIVLANAllocator](https://review.opendev.org/c/openstack/neutron/+/1000485) (merged)
- [`vni_vlan_allocator.py`](https://opendev.org/openstack/neutron/src/commit/6cd3ef4da140ea5ef35a416c5d9c132b5ee8c0f6/neutron/db/vni_vlan_allocator.py) and
  [`vxlan_vlan_allocations.py`](https://opendev.org/openstack/neutron/src/commit/6cd3ef4da140ea5ef35a416c5d9c132b5ee8c0f6/neutron/db/models/vxlan_vlan_allocations.py)
- [`agent/linux/svd.py`](https://opendev.org/openstack/neutron/src/commit/6cd3ef4da140ea5ef35a416c5d9c132b5ee8c0f6/neutron/agent/linux/svd.py) and
  [`agent/ovn/extensions/evpn/svd.py`](https://opendev.org/openstack/neutron/src/commit/6cd3ef4da140ea5ef35a416c5d9c132b5ee8c0f6/neutron/agent/ovn/extensions/evpn/svd.py)
- [Map L3 VNIs above 4094 to their VLAN](https://review.opendev.org/c/openstack/neutron/+/1012270)
- [Remove the VNI mapping before its VLAN on the SVD](https://review.opendev.org/c/openstack/neutron/+/1013409)

**Baremetal side**

- [Data Center Networks admin guide](https://docs.openstack.org/neutron/latest/admin/data-center-networks.html)
- [`baremetal-l2vni` driver documentation](https://docs.openstack.org/networking-baremetal/latest/configuration/ml2/l2vni-mechanism-driver.html)
- [Ironic EVPN support spec](https://review.opendev.org/c/openstack/ironic-specs/+/959401)
- [RFE 2114451: ports should reference the segment they are bound to](https://bugs.launchpad.net/neutron/+bug/2114451)
