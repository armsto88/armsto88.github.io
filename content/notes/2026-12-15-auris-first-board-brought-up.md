---
title: "Auris — First Board Brought Up"
date: 2026-12-15T21:00
date_precision: month
type: project-update
project: Auris
status: published
excerpt: The first Auris rev A boards arrived on 15 December, and board 1 passed every bring-up test the same day, from programming over its own USB port to LTE. Without microphones yet, the audio front end measured at or inside its estimates.
tags: [auris, hardware, bring-up, audio]
highlights:
  - "Programmed over its own USB port first time, with automatic reset and no boot button"
  - "All seven bring-up tests pass, including LTE registration in 9 s and a wake from the real-time clock"
  - "Audio front end noise: 3.92 µV A-weighted at the input setting TI doesn't specify, inside my 2.5–4 µV estimate"
  - "Not tested yet: board 2, microphones, sleep current"
---

The first two rev A boards arrived on 15 December. The part I was least sure of was programming: the board uses the ESP32-S3's built-in USB instead of a separate programmer, and that interface hadn't had much review. It worked first time. The board came up as a USB serial device and took firmware at 1.46 Mbit/s with automatic reset, without the boot button. I have no bench supply, scope or meter, so every number below comes from the board's own converters: the audio converter, the charger and the ESP32.

Board 1 passed all seven bring-up tests. The processor and Wi-Fi work. The charger reports a 3.77 V battery with no faults. The real-time clock started, and the microSD card wrote, read back and verified at 20 and 40 MHz. The LTE modem registered on its network in 9 s, and the switched battery rail stayed above 3.68 V while it did. The power latch holds the board on, and the clock's alarm switched it on on time. One test needed a fix: the audio converter changed its data on the same clock edge the ESP32 samples on, so the four-channel frames were misaligned. Flipping the bit-clock polarity fixed it.

Then the audio front end, still with no microphones. At the 20 kΩ input setting, whose noise TI doesn't publish, the input-referred noise is 3.92 µV A-weighted at +30 dB gain, inside my estimate of 2.5 to 4 µV. The four channels agree within 2 %, the bias switches each drive only their own channel with steps matching within 0.4 dB, and there was no measurable interference from the processor, the SD card, Wi-Fi or LTE. With the microphone's datasheet figures, that points to about 19 dBA of system self-noise on the direct path and about 15 dBA through the preamp. Those are estimates until microphones are on. One finding contradicts the datasheet: the converter's digital high-pass isn't off by default as documented but a 12 Hz filter. Recordings use that 12 Hz setting anyway, so nothing changes for them.

Two small annoyances. The battery pack's plug had the opposite polarity to the board's connector, again, so I re-pinned it. And there are no microphones yet because I don't have the mating connectors; they are on order, and a more common connector is on the list for rev B. Board 2, recording with microphones, sleep current and rail ripple are still to test.
