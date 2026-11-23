---
title: "Auris — Two Reviews and a Frozen Schematic"
date: 2026-11-19T20:00
date_precision: month
type: project-update
project: Auris
status: published
excerpt: The Auris schematic is now captured in EasyEDA Pro, checked twice against the datasheets and frozen for PCB layout. The first review found two blockers. The second, independent one found none. Nothing is built or measured yet.
tags: [auris, acoustics, hardware, schematic]
highlights:
  - "All four sheets (power, audio, LTE, MCU) captured in EasyEDA Pro and checked part by part against the design files"
  - "First review: 2 blockers, 9 must-fix, 33 should-fix. Second, independent review: no blockers, 2 must-fix"
  - "Schematic frozen at 346 parts and tagged, so layout starts from a fixed baseline"
  - "Still nothing built or measured: every number so far is from a datasheet or a calculation"
---

Until this week the Auris design lived as parts lists and netlists in CSV files and an HTML build guide, with only some of it drawn in EasyEDA. I wrote scripts that capture those into EasyEDA Pro one sheet at a time, and a check that compares every part and pin in the project with the files. At the freeze it reports every part matching on all four sheets: 115 audio, 130 power, 53 LTE and 48 MCU, with no mismatches.

On 17 November all four sheets went through a first review, part by part against the manufacturers' datasheets. It found two blockers, nine must-fix items, 33 should-fix items and 18 notes. One blocker was that the LTE modem I had chosen could not be ordered, so I moved to a part with the same footprint that can be. The other was a USB data line that back-fed power and kept the board switched on. Fixes and my decisions on the open items went into the design files, and the schematic was re-captured.

Two days later a second review checked everything again, forming its findings without seeing the first. It found no blockers and two must-fix items, both cheap to fix now. The battery's temperature cut-out read its trip-point resistors once, at a power-on reset that happens below its rated supply voltage on a slow dawn ramp. And switching on the microSD supply could dip the 3.3 V rail far enough to reset the processor and power the board off. I approved the fixes, and the schematic was frozen that afternoon and tagged in the repository.

I decided each open item. The reviews are a second look and a written record, not a test. Nothing has been built or measured: every number in them comes from a datasheet or a calculation, and the first real check is the first board. Layout starts from the frozen schematic.
