---
title: "Soundscape Atlas — Queensland"
date: 2026-12-18T20:00
date_precision: month
type: project-update
project: Soundscape Atlas
status: published
excerpt: Three places in south-east Queensland went up on 18 December, after I checked BirdNET's rarest and most surprising calls by ear. The atlas now has nine places and 152 hours. This week also fixed 11 bugs, and spectrograms that showed calls at the wrong pitch.
tags: [soundscape-atlas, bioacoustics, birdnet, web]
highlights:
  - "Nine places now: 152 hours of recording, 133 species and 46,565 detections"
  - "Rare and out-of-place calls checked by ear before publishing: one BirdNET 'curlew' was two other species"
  - "Every public spectrogram drawn on 27 November showed calls at the wrong pitch; all redrawn, and the script now refuses a wrong one"
  - "11 bugs fixed after a desktop and phone bug hunt"
---

On 18 December three places in south-east Queensland went up, with 20, 17 and 18 hours of recording. I chose to open a new region before adding second sessions to places already on the map. The atlas now has nine places, 152 hours, 133 species and 46,565 detections.

Before publishing, I made a listening panel of everything rare or out of place in the three sessions, plus interesting calls just below the cut-off, and checked them by ear. One bird on a threatened list was confirmed, so that place is shown only to within 10 km. BirdNET had named a curlew that doesn't occur in Australia. By ear those calls were two other species, so that name now goes on an out-of-range list for Australia instead of being renamed, which would have published the wrong bird. Each session was also checked for human voices and trimmed by ear at both ends.

The worst bug of the week was in the pictures. The version of ffmpeg on my laptop draws spectrograms at the wrong pitch, with a 1 kHz tone appearing at about 3 kHz, and every public spectrogram drawn on 27 November had it. They are redrawn with a newer version, and the script now draws a 6 kHz test tone first and refuses to run if it lands in the wrong place. Very quiet hours, about 20 dB below the others, came out nearly white. They are now lifted in the picture only, never in the audio.

A desktop and phone bug hunt found 11 more problems, now fixed. One was an ended sign-in that sent the check page into a loop, 1,305 requests in 3 seconds from one tab. Ahead of the German recordings, Germany now has its own protected-species list, taken from the bird portal ornitho.de, so those species are blurred to 10 km.
