---
title: "FieldNode — Two Wind Inputs"
date: 2026-12-18T19:00
date_precision: month
type: project-update
project: FieldMesh
status: published
excerpt: A Node V4 can now measure wind at two places, for example at two heights, on its two cup-anemometer inputs. The rework also fixed a counting fault that read wind 12–19 % high at 7–12 m/s. Meanwhile the demo kit is getting batteries, solar panels and pipe mounts.
tags: [fieldnode, firmware, wind, sensors]
highlights:
  - "Wind 1 and Wind 2 on one node, counted together in the same 10 s, all the way to the dashboard"
  - "Older node firmware read wind 12–19 % high at 7–12 m/s; the new counter matches the real openings within 2"
  - "Both V4 nodes and the hub now have batteries and 2 W solar panels, charging on the bench"
  - "Next: mounts on a pipe over a star picket, then the demo restart"
---

Node V4 has two reed inputs for cup anemometers, but only one was used. Now the hub's sensor selection offers Wind 1 and Wind 2, and a node can measure both, for example at two heights. Both inputs are counted over the same 10 seconds, so a node with two anemometers stays awake no longer than with one. Wind 2 travels the whole path like any other reading: node, hub, SD card, upload, server and dashboard, where each node has one wind chart with a line per input. A V3 node has no second input, so a Wind 2 picked there shows as "Not reporting".

Reworking the counting also settled an old doubt. An earlier bench run had suggested that wind read high at low speed. Slow turns turned out to count correctly, but node firmware up to v1.0.4 read wind 12 to 19 % high at 7 to 12 m/s, because the contact bouncing as it opened could count as an extra closure. The new counter follows the line's level and matched the real openings within 2 on both inputs. On 18 December I ran wind end to end on the bench with two anemometers on one node, and both showed on the dashboard.

The demo kit is coming together around it. Batteries for both V4 nodes and the hub arrived, and their 2 W, 6 V solar panels are wired. Under a bright lamp all three charge, at about 3.8 V. The 3D-printed mounting plates were corrected from the box maker's drawing after the first print's holes didn't line up. The boxes and panels will go on a 50 mm pipe that slips over a star picket, with printed clamps and a cap for the anemometer at the top. Those mounts are still being designed, and I'm wiring the sensors to their connector leads. Nothing is deployed yet; the demo restart comes next.
