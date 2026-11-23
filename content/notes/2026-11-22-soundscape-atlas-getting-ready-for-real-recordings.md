---
title: "Soundscape Atlas — Getting Ready for Real Recordings"
date: 2026-11-22T22:00
date_precision: month
type: project-update
project: Soundscape Atlas
status: published
excerpt: Soundscape Atlas, my map-based listening archive for long field recordings, is being prepared for its first real data. The first region is processed, BirdNET detections are in, and I checked 147 clips by ear. Nothing is public yet, and the interface is being redesigned.
tags: [soundscape-atlas, bioacoustics, birdnet, web]
highlights:
  - "First region processed: 20 recordings cut into 313 hourly segments, none published yet"
  - "BirdNET+ V3 on a 20-hour test: 8,532 detections at 25 % or more, 2,991 kept with separate cut-offs for birds (75 %) and frogs (50 %)"
  - "I checked 147 clips by ear: 125 right, 16 wrong, 6 unsure"
  - "With real data in it, I decided the whole interface needs redesigning"
---

Soundscape Atlas is a map-based listening archive for long environmental recordings. You pick a place on the map, see a night of activity with sunset and sunrise marked, and listen from any moment, with the species BirdNET detected in each hour laid out underneath. This week I started preparing it for its first real data: my own field recordings, now organised on an external drive.

A new ingest script reads the raw multi-hour recordings, recovers each recording's date from its embedded metadata, joins recordings that were split, and cuts them into hourly segments with a listening copy and a working copy of each. The first region, northern New South Wales, is processed: 20 recordings, 313 hourly segments, no errors. Queensland and Germany are next. Nothing is public. Every segment starts unpublished, only the ones I mark published reach the website, site locations are rounded when they do, and the master metadata stays on the drive and in a private repository, out of the public one. Dawn and dusk are now computed from each site's position.

For species I run BirdNET+ V3 on the working copies. On a 20-hour test recording it found 8,532 detections at 25 % confidence or more. I keep birds at 75 % or more, which leaves 2,986 detections. A flat 75 % dropped every frog call, so frogs get their own 50 % cut-off, which adds 5 frog calls from three species, 2,991 detections in all.

To see how far to trust the scores, I wrote a review page that plays random clips with the scores hidden, for the ten most frequent species. I checked 147 of its 184 clips: 125 were right, 16 wrong and 6 unsure. That isn't a precision figure, because the clips span the whole score range, but the marks will set a cut-off for each species once I have listened to enough. On the site, back-to-back detections of one species merge into a single calling bout, which turned 2,985 detections into 1,214 bars on the timeline. Bars I checked by ear are green, and the rest are labelled as BirdNET only.

Then I looked at the site with real data in it and decided the whole interface needed redoing. A redesign prototype with spectrogram strips was committed the same evening. Still to do: process the other regions, run BirdNET on everything, and decide how rare species and community checking fit in before anything is published.
