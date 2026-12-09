---
title: "Every Hypervisor Is a Leaf, Part 2: More Than One Fabric"
date: 2026-12-09
draft: true
tags: ["openstack", "neutron", "evpn", "vxlan", "ironic", "networking"]
summary: "A follow-up on modeling EVPN in Neutron with segments: what changes when a deployment has more than one VXLAN fabric."
---

In [part one]({{< ref "every-hypervisor-is-a-leaf.md" >}}) I argued that a hypervisor running
a Single VXLAN Device is a leaf in the fabric, and that Neutron should model
it the same way it models a physical leaf: a `vxlan` segment for the VNI, with
dynamic `vlan` segments under it for each leaf's local VLAN. That post assumes
a single VXLAN fabric. This one looks at what comes next.

Many real deployments have more than one VXLAN fabric: a tenant fabric and a
storage fabric, or two pools of Ironic nodes cabled to separate fabrics.
Neutron can't express that today. The tunnel type drivers reject
`provider:physical_network`
([`type_tunnel.py`](https://opendev.org/openstack/neutron/src/commit/6cd3ef4da140ea5ef35a416c5d9c132b5ee8c0f6/neutron/plugins/ml2/drivers/type_tunnel.py#L159-L163)), so every VXLAN segment belongs to one implicit,
global fabric, and every VNI is unique across all of them. My
[evpn-vxlan type spec](https://review.opendev.org/c/openstack/neutron-specs/+/952166)
proposes a way to lift that restriction. This post is about how the rest of
the model fits around it.

## A tree of segments

Once VXLAN segments carry a `physical_network` that names their fabric, the
segment model extends to a tree:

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

One thing the tree doesn't say by itself is whether `app-net` is one
broadcast domain. Two VXLAN segments on separate fabrics are one L2 network
only if something stitches them together, such as a border gateway or a DCI
gateway mapping VNI 10042 to 20042. Without that, they behave like a routed
network, with a subnet per segment. Both are real deployments. I'd like the
model to be able to describe either, and leave the stitching to the fabric,
but this is one of the questions I'd most like input on.

## VLAN pools belong to a fabric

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
- **Put the fabric on the per-leaf objects we already have.** A segment host
  mapping, the topology an agent reports or the topology Ironic reports are
  already per-leaf. Any of them could carry the fabric the leaf sits on,
  which keeps the information where the leaf is described.
- **Structured physnet names.** A naming convention such as
  `fabric-tenant.leaf-r12`. It is the simplest option, but it is a convention
  rather than a model, and conventions are hard to validate or change later.

Whichever we choose, the binder should be able to pick the right pool and
reject a binding behind a leaf that isn't on the segment's fabric. That
rejection is far better than a silent misconfiguration. My bias is toward
whatever is the most flexible for Neutron while adding the least new
concepts, and I suspect people closer to the core API will see a better
option than any of these.

## Which allocator?

Part one already has to decide who owns SVD VLANs: ML2, which since
[9bdccd93e3](https://opendev.org/openstack/neutron/commit/9bdccd93e3add56b00a94af05364298a9543fec9) derives free
IDs straight from `networksegments`, or the EVPN service plugin's
[`VNIVLANAllocator`](https://opendev.org/openstack/neutron/src/commit/6cd3ef4da140ea5ef35a416c5d9c132b5ee8c0f6/neutron/db/vni_vlan_allocator.py) tables. Multiple
fabrics make the same choice for VNIs.

- **ML2 and `networksegments`.** The table is unique on network type,
  physical network and segmentation ID. Once a VXLAN segment can carry a
  `physical_network`, VNIs are unique per fabric with no new table. The old
  `ml2_vxlan_allocations` table is no longer read, so it isn't a constraint.
- **The EVPN tables.** `vni_allocations` and `vlan_allocations` are already
  scoped by physnet
  ([models](https://opendev.org/openstack/neutron/src/commit/6cd3ef4da140ea5ef35a416c5d9c132b5ee8c0f6/neutron/db/models/vxlan_vlan_allocations.py),
  [separate VNI and VLAN scopes](https://review.opendev.org/c/openstack/neutron/+/1000485)),
  and `vni_vlan_mapping` records which VLAN carries which VNI. They'd need
  the mapping relaxed to one VLAN per leaf, and segments would be the API
  view over them.

Either way, the EVPN service plugin and `baremetal-l2vni` should end up on
the same allocation code, with one owner for every VNI and VLAN. Which one is
simpler is a question for the people who maintain ML2.

## Possible steps

As in part one, I'd like each step to be useful on its own:

1. **`physical_network` on VXLAN segments.** Name the fabric a VXLAN segment
   belongs to, and scope VNIs per fabric (the evpn-vxlan type proposal).
2. **Tie leaves to their fabric.** Pick one of the options above, or a better
   one, so the binder always draws VLANs from the right pool.
3. **One allocator.** Extend whichever owner part one settles on so VNIs are
   scoped per fabric.

None of this should be needed by a deployment with a single fabric, and it
shouldn't make that deployment any more complicated. As before, these are
starting points, and I'd much rather find the simplest approach that works
for Neutron together than push a particular design.
