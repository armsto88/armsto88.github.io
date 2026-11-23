---
title: "Auris — Layout Begins, and the Front End Changes"
date: 2026-11-22T21:00
date_precision: month
type: project-update
project: Auris
status: published
excerpt: PCB layout for Auris rev A has started on an 80 × 105 mm board, serviced with the lid off. The audio front end also changed: one four-channel converter now serves up to four matched microphones, replacing the two-channel part I chose last month.
tags: [auris, acoustics, audio, hardware, pcb]
highlights:
  - "Rev A board: 80 × 105 mm, four layers, every part on the top side, serviced with the lid off"
  - "Scripted placement took eight passes, then I switched to placing the parts by hand"
  - "Audio front end: one TLV320ADC5140 for up to four matched microphones, replacing the PCM1863"
  - "Not measured yet: the converter's noise at the input setting I use"
---

With the schematic frozen, layout has started. Rev A is an 80 × 105 mm four-layer board with all parts on the top side, mounted by four M3 screws onto a 3D-printed plate, so the board does not depend on the enclosure's bosses. Servicing is done with the lid off: the USB-C connector and the microSD holder face up, with no sealed ports or buttons. A cut-out at one corner leaves the ESP32's antenna in free air.

I first let a script plan the placement. After six passes, a second opinion on the arrangement found the SIM holder 71 mm from its pins and four long SIM lines crossing the board, and pass seven moved 55 parts. But after eight passes the result was still hard to route, so I am now placing the parts by hand in a second EasyEDA project.

The bigger change is the audio front end. In October I chose a two-channel converter, the PCM1863. Then I decided Auris should record arrays, with up to four microphones whose channels are matched well enough for localisation. That needs four identical inputs sampled together, so the design now uses one four-channel TLV320ADC5140. All four microphones get the same direct channel. A preamp can be switched in on microphones 1 and 2 only, never on all four, and each microphone's bias switches off at power-up. Recordings default to FLAC, and 24/7 recording is only ever mono at 24 kHz, with the four-channel modes running in scheduled windows.

This is a design decision, not a measurement. TI publishes the converter's noise only at two input settings and not at the one I use, so I will measure it on the first board. The charger is under review next, because the new modes change how much battery and panel a deployment needs.
