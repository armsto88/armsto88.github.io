---
title: "FieldHub — 38 Hours Offline, Seven Power Cuts"
date: 2026-11-28T18:00
date_precision: month
type: project-update
project: FieldMesh
status: published
excerpt: I took the SIM out of a FieldHub with four nodes syncing and left it for 38 hours, then cut its power seven times mid-write. Nothing the hub had acknowledged was missing from the SD card, and about 9,000 queued readings reached the backend exactly once.
tags: [fieldhub, firmware, storage, uploads, testing]
highlights:
  - "38 hours without a mobile connection: about 9,000 readings queued safely on the SD card"
  - "Seven power cuts, six during sync drains and one mid-upload: the card was clean every time and no acknowledged reading was missing"
  - "After the SIM went back, the backlog uploaded in about two hours, and every reading on the card is in the backend exactly once"
  - "A cut upload carried on from the exact byte"
---

Last week the hub started uploading from its SD card. The point of that is an outage, so I tested one. Four nodes, two V4 and two V3, recorded every minute and synced with the hub every 18 minutes. At 21:22 on Thursday 26 November I took the SIM out. Every upload then failed, and each sync added its 72 or so readings to the card. I meant to leave it for 48 hours, but with 9,000 readings already waiting I put the SIM back after 38, since that already makes the catch-up run over several syncs.

On Friday morning I cut the hub's power six times, once in each of six sync windows, at points from 2 to 20 seconds into the drain. One cut came after a node's reading had arrived and before the hub had acknowledged it. The bench logger cuts the whole board's power, modem included. After each cut the card went into a PC. The file system was clean and the last row whole, every reading the hub had acknowledged was there, and each node carried on from where it had left off, with no gap and no repeat in its sequence numbers.

With the SIM back, the hub sent 49 readings per request, each taking 7 to 10 seconds, and I cut the power a seventh time 3 seconds into the third request. After the restart the upload went on from the exact byte and sent the cut request again, because the backend had not received it. Each scheduled upload stops at the wake's time limit of 268 to 285 seconds, so the 9,000 readings took seven uploads, about two hours. Counted in the backend per node, the number of readings equals the number of distinct sequence numbers and spans the card's range: every reading on the card is in the backend exactly once.

This is one hub, four nodes and one card. The test also showed something I hadn't expected: with no SIM in, the modem still reports that it is registered on the network, so the hub only learns there is no connection when the data connection fails. The readings wait on the card either way. Next is what happens with 16 nodes.
