---
title: "FieldNode — Updates Through the Hub"
date: 2026-12-03T18:00
date_precision: month
type: project-update
project: FieldMesh
status: published
excerpt: Nodes can now be updated through their hub. A signed release goes to the hub, which offers it to each node in a sync, and a bad version is undone. Two V4 nodes updated on their own batteries, with power cuts on the hub's card on the way.
tags: [fieldnode, fieldhub, firmware, ota, updates]
highlights:
  - "A node installs a new version over a short-lived Wi-Fi network from its hub: one node per sync, about 11 s a turn"
  - "A bad signature and an image for the other board are refused, and a download cut by a power loss carries on"
  - "A new version is kept only once the node's next sync reaches the hub; otherwise it is undone, and given up on after three undos"
  - "Two V4 nodes updated on their own batteries, with the hub's power cut twice while the card wrote the image"
---

Hubs have updated themselves over the mobile network since 22 November. Nodes had none of that. Nothing could send them an image, they couldn't go back from a bad version although they told the hub they could, and every build called itself 0.1.0. Now a signed node release goes to the hub, which fetches it onto its SD card in 512 KiB pieces, continued across wakes, and offers it to each node in a sync.

After the radio window, the node joins a temporary Wi-Fi network the hub opens, fetches the release's description, signature and the image for its own board over plain HTTP, checks them and installs into the spare slot. I wrote a small HTTP client for it, because the standard one pulled in 178 KB of TLS. A turn takes about 11 s, and nodes take turns one per sync, so each node needs one 18-minute sync from offer to kept. The update code added about 52 KB to a node image.

A new version is kept only once the node's next sync reaches the hub. If it doesn't, or the node restarts on trial, the version is undone, tried again from the spare slot without another download, and given up on after the third undo. On the bench every case ran on both a V3 and a V4 node. A bad signature and an image for the other board were refused. With the hub's power cut 6 s into a download, the node kept its schedule. A version whose sync missed the hub was undone, tried again and kept. The bench also found a bug of mine: the hub sent the start message after it had removed its receive handler, so the node's reply was lost.

On 3 December two V4 nodes, off USB and on their own batteries, took an update while I cut the hub's power twice. The first cut came 20 s into the image's first request and the second just after the image's second request ended, around the hash check and rename. The card was clean each time. After the first cut an empty partial file was left and the image was fetched again from the start, and both nodes kept the new version, one turn per sync. Each radio was on for about 10 to 12 s, which I estimate at about 0.4 mAh of a 5,200 mAh pack. That is an estimate, not a measurement.
