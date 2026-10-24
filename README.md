# Two Hands Trainer

A browser-based practice tool for building two-hand coordination on the piano. Plug a USB-MIDI keyboard (built for a Donner DEP-10) into a computer or Android phone, open the page in Chrome, and it grades each hand separately in real time.

**Live:** enable GitHub Pages on this repo (Settings → Pages → Deploy from branch `main`, folder `/ (root)`) and it serves at `https://<user>.github.io/two-hands-trainer/`.

## What it does

- Seven original hand-independence drills, from "left hand holds a whole note" up to Alberti bass, off-beats, an arpeggio bed, dotted rhythms and 3-against-2.
- Scrolling piano roll with one lane per hand; notes turn green on a hit, red on a miss, with the timing offset in ms.
- Left / Both / Right modes to isolate the weaker hand.
- Per-hand on-time %, misses, extra notes, average offset (rushing vs dragging) and spread.
- Metronome with one-bar count-in, optional +2 BPM per clean loop.
- A coach report at the end of each session you can paste into Claude for feedback.

## Requirements

- Chrome or Edge (desktop) or Chrome for Android. Web MIDI is not available in Safari or any iOS browser.
- A USB-B cable from the keyboard: USB-A-to-B for most laptops, USB-C-to-B for a phone or USB-C-only laptop.
- No piano? `A`–`K` and `Z`–`M` on the computer keyboard stand in for the right and left hands.

## Development

Everything is in `index.html` (no build step). Open it directly in Chrome, or serve the folder with any static server.

## Roadmap

1. Song mode: load a MIDI or MusicXML file, split into LH/RH, loop a bar range at reduced tempo with the same per-hand grading.
2. Coaching loop: send session data to Claude via the API and get specific drills back.
3. Progress history across sessions.
