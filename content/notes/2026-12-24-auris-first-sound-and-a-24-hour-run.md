---
title: "Auris — First Sound and a 24-Hour Run"
date: 2026-12-24T20:00
date_precision: month
type: project-update
project: Auris
status: published
excerpt: Auris board 1 heard its first microphones this week, and its new recorder firmware made 1,440 scheduled recordings in 24 hours on battery, every one on time, complete and intact. A phone then set the board up from start to finish over its own Wi-Fi.
tags: [auris, firmware, audio, testing]
highlights:
  - "Four capsules on board 1: speech about 45 dB above the quiet floor, channels matched within 0.4 dB"
  - "24-hour run on battery: 1,440 of 1,440 recordings on the second, no lost samples, every file checked"
  - "An iPhone ran a whole setup visit on the recorder's own Wi-Fi page, with two faults fixed on the way"
  - "Not shown yet: charging from the solar panel"
---

After last week's bring-up, the microphone leads arrived. I tested one capsule first, then four, in a room on board 1. Every channel works. Speech rises about 45 dB above the quiet floor, the 50 Hz mains hum is only 2 to 5 µV, and the channels match within 0.4 dB. One capsule reads 3 dB hotter than the other three, which is spread between capsules rather than the board. A clap clipped at the gains I had planned, so the default gain for this capsule is now 8 dB lower.

The recorder firmware is written with ESP-IDF, Espressif's own framework, rather than the Arduino core I used for bring-up. Its first milestone is the recorder core: scheduled FLAC recordings, settings checked before they are used, a recovery path at boot, wakes from the real-time clock, and a daily health record. The milestone's exit test was 24 hours on battery with the USB cable out: a 20-second recording every minute, with the board powering off completely between them. All 1,440 recordings are on the card. Each started on its scheduled second, none lost a sample, and every file matched its checksum and decoded on a PC. The board woke by alarm 1,440 times with no crash or brownout, and its clock was within a second afterwards.

The check found one surprise, and it wasn't the board. The PC's card reader handed back wrong data six times in 4,320 file reads, without reporting an error. Each file read correctly the next time, and the checking tool now reads a file again before calling it damaged.

Then a phone. The recorder serves its own setup page over Wi-Fi, and an iPhone ran a whole visit on it: setting the clock, deploying, a four-microphone test, starting, ending and finishing. Two firmware faults were fixed along the way. The phone also didn't reconnect after the Wi-Fi paused for a recording, so the Wi-Fi now stays on through recordings during a visit. A first try of the solar input passed the panel's voltage through to the charger with no faults, but it didn't charge from a panel indoors. Too little light or too much resistance in the path could explain that, and I haven't found out which yet.
