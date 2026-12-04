---
title: "Auris — Routed, Reviewed and Out for Assembly"
date: 2026-12-04T12:00
date_precision: month
type: project-update
project: Auris
status: published
excerpt: The Auris rev A board is fully routed with a clean design-rule check, two independent reviews of its critical areas are behind it, and its fabrication files and assembly order are with JLCPCB. Nothing has been built or measured yet.
tags: [auris, hardware, pcb, layout]
highlights:
  - "Routed on four layers: 376 parts, 2,415 tracks and 579 vias, with a clean design-rule check"
  - "Two independent reviews of the antenna feed, converters, battery path and audio: one copper-only change before ordering"
  - "Gerbers, assembly parts list and pick-and-place file made and sent to JLCPCB: 310 parts to be placed by machine"
  - "Nothing built or measured yet: the first boards have not arrived"
---

Routing went block by block. The microSD and the modem came first, then the power and the charger, and then the audio front end in seven batches on 27 November. Layer 2 stays an unbroken ground plane, the tracks are on the outer layers, and layer 3 carries only power pours. By the end of 27 November the board was routed on four layers and the design-rule check reported nothing. The final board has 376 parts, 2,415 tracks and 579 vias.

Before ordering, two independent reviews went through the four areas that need a layout engineer's eye: the antenna feed, the switching converters, the battery's current path and the analog audio. The first found no blockers, four medium findings and eight low ones. The second was written without opening the first, and it said the board could be ordered after one copper-only change. The charger's ground pin was a thin track to a copper island with one via 3 mm away, and now connects properly to the ground plane. I also added three vias under the modem supply converter's exposed pad. The antenna line computes to about 52 Ω as poured, over an unbroken ground plane with a via fence, which is a field-solver figure and not a measurement. The remaining findings, such as lower-resistance switch transistors and a couple of capacitors closer to their pins, are on the list for rev B.

On 29 November I exported the Gerbers, the assembly parts list and the pick-and-place file. They cover 310 parts for machine placement, with the 50 test pads and 16 not-fitted parts left out. A script checks every part code against the schematic's lists and JLCPCB's stock, and JLCPCB's own match found every line. I added an AURIS wordmark on both sides, and a V1 mark. The order went to JLCPCB with assembly. This week their engineer asked me to confirm the USB-C connector's polarity before starting. Its pin 1 sits on the right pad in their picture, and the board wires the connector's two rows symmetrically, so even a half-turn would still work.

The boards haven't arrived, so nothing has been built or measured. The first board is where I will measure the audio noise, and where the simulated power-path waveforms get compared with real ones.
