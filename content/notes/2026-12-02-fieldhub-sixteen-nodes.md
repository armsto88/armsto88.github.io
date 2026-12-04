---
title: "FieldHub — Sixteen Nodes"
date: 2026-12-02T20:00
date_precision: month
type: project-update
project: FieldMesh
status: published
excerpt: A FieldHub now holds 16 nodes and refuses a 17th. Getting there meant moving the node list out of the settings storage, which would have filled at about five nodes. An acceptance run with 16 nodes, 11 of them real radios, ran for about 16 hours and every reading arrived once.
tags: [fieldhub, fieldnode, firmware, scaling]
highlights:
  - "A hub refuses a 17th node with 'Hub full (16 nodes)', and removing a node frees its place"
  - "The node list would have filled the settings storage at about five nodes; it now has its own flash partition, 71 % free at 16 nodes"
  - "Acceptance run: 16 nodes on one hub, 11 with radios, about 16 hours and 54 syncs, and every reading arrived exactly once"
  - "Not yet with 16 real radios: the drain for 16 is projected at about 85 s at most"
---

I set 16 nodes as the most one hub takes, and the hub didn't hold that limit. The 17th node ever set up was refused with only "Failed / not saved", even after others had been removed, because a removed node's slot was never freed. A hub now refuses a 17th with "Hub full (16 nodes)", and removing a node frees its place.

Measuring first found a bigger problem. A node costs about 31 entries of the hub's settings storage, which holds 630, and the hub's own settings take about 322. Four nodes already used 451 entries, so today's firmware held about five nodes and a 16-node run was impossible. The node list now has its own 64 KB flash partition, and the hub moves its list across once at its first start on the new firmware. Each hub needs one cable flash to get the new table. With 16 nodes the new partition is still 71 % free.

Two more things changed to make 16 realistic. The sync drain now runs until every node is empty, one short turn each and then one node after another, with the order rotating from sync to sync. I measured 0.29 s a reading with four nodes and 0.18 s with eleven, so 16 nodes with 18 readings each should take at most about 85 s. And each node now keeps its readings in a file in its own flash area, which holds at least two full syncs, where the old store held only about three readings more than one sync brings.

For the acceptance run I put 16 nodes on one hub. Eleven were real radios: eight real nodes, two V4 and six V3, and three stand-in boards running the real firmware with made-up readings. The other five were made-up entries written into the node list by a bench-only build. The radios recorded every minute and synced every 18 minutes. It ran for about 16 hours and 54 syncs, until the batteries went flat, instead of the planned 24. Every sequence number arrived in the backend once, with no skip or repeat. Five V3 nodes missed 50 recording minutes between them as their batteries ran low, with no gap in their sequence numbers; both V4s took every minute.

Eleven radios are not sixteen. The nodes' listening time per sync wasn't measured, and the 16-node drain time is a projection from the measured rate. A run with 16 real radios is still to do.
