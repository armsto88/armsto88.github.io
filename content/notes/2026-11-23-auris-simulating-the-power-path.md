---
title: "Auris — Simulating the Power Path"
date: 2026-11-23T21:00
date_precision: month
type: project-update
project: Auris
status: published
excerpt: Before ordering boards I simulated Auris's power path from the schematic files. It found three problems that datasheet arithmetic missed: a surge above a part's rating, a switch that snapped on and a modem start-up that could reset the processor. None is measured yet.
tags: [auris, hardware, power, simulation]
highlights:
  - "The simulated circuit is extracted from the schematic files, never redrawn, and the run refuses to start if the schematic has changed"
  - "A 1 kV surge on the panel input reached about 73 V at the original clamp, above its protection parts' ratings; a larger clamp holds it to about 56 V"
  - "The main power switch turned on in about a microsecond; a soft start cuts the battery's peak to 1.6 A or less"
  - "The modem's start-up reset the processor unless the battery was nearly full; two small changes bring the floor down to 3.3 V"
---

Auris's power path has to do several awkward things. It takes a 6, 9 or 12 V solar panel, charges a single lithium-ion cell safely, and then starts an LTE modem that pulls a few amps. Datasheet arithmetic can't say how those parts behave in the first millisecond, so I set up a circuit simulation (ngspice) for them. The circuit comes from the schematic files and not from a redrawn copy, and a run refuses to start if the schematic no longer matches. Every result is marked as simulated, and bench data replaces it once the first board exists.

The first problem was at the panel input. A 1 kV surge through 42 Ω while charging drove the original 200 W clamp diode to about 73 V. That is above the 60 V rating of the protection transistors and the 65 V rating of the controller behind them. A 600 W part of the same voltage class holds it at about 56 V. The clamp's model is fitted to the slower 10/1000 µs datasheet figure, so its response to a fast surge is an extrapolation.

The second was the main power switch. As drawn, it turned on in about a microsecond. The battery's ceramic capacitors shared their charge with the rest of the board through it, so the battery rail dipped to about 0.6 of the battery voltage on every wake, below the charger's under-voltage lockout, with a 37 A pulse through a transistor rated for 27 A. A soft start of a few passive parts cuts the battery's peak to 1.6 A or less and brings the rail up in 9 to 13 ms. Checking that fix found a second fault in it: the slow gate turned the switch off over about 140 ms, long enough for the processor's supply to sag and restart three times. A diode and a smaller resistor turn it off in 16 to 19 ms.

The third was the modem. Its supply converter charges about 690 µF at its full 3.5 to 4.5 A current limit and cannot be slowed. The start-up drew about 4 A for about 0.6 ms through about 0.3 Ω of pack and board, and the processor's supply dropped out unless the battery was nearly full, above 3.7 V. A diode that pre-charges the modem rail and a low-resistance polymer capacitor bring the floor to 3.3 V, or 3.2 V in the cold, and the firmware will start the modem only above 3.3 V.

None of this is measured. The simulator has no model of the charger's own start-up, so a load stands in for it. These runs are the expected waveforms for the rev A bench: when the board arrives, I will compare the measurements with them and correct the models.
