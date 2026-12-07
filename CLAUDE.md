# Two Hands Trainer — project notes for Claude Code

## Purpose
Shan is learning piano on a Donner DEP-10 (88 keys, USB-B MIDI out) and struggles most with playing both hands together. This app grades each hand separately so the weak hand is visible, and produces a report Claude can coach from. Target pieces (user-supplied files only, never transcribed here): Aerith's Theme, To Zanarkand, Tifa's Theme, Theme of Love.

## Constraints
- Single `index.html` (plus `manifest.json` and two PNG icons for Add-to-Home-screen), no build step, no frameworks. Served from GitHub Pages and opened on a Pixel phone (Chrome for Android) or a laptop. Must stay usable at phone width, and in phone landscape (`@media (orientation: landscape) and (max-height: 520px)` collapses the settings behind the ⚙ button and shrinks the side column; ⛶ requests fullscreen and locks landscape).
- Web MIDI is the input. Do not add audio pitch detection or webcam tracking.
- Never embed note data for copyrighted songs. Song mode loads the user's own MIDI/MusicXML files.
- Drill patterns in `DRILLS` are original exercises; keep new ones original.
- Timing: MIDI event `timeStamp` and `performance.now()` share a clock; the metronome is scheduled on the AudioContext clock via `perfToAudio`.

## Architecture (index.html)
- `DRILLS`: array of `{ lh: [{b, len, note}], rh: [...] }`, beat positions 0-based within a 2-bar loop.
- `state`: transport (`t0`, `loop`, `instances` = expected notes spawned per loop), per-hand `stats`, held notes.
- `noteOn()` matches an incoming pitch to the nearest unmatched expected note of the same hand within `windowMs`; otherwise counts an extra note. `frame()` marks notes missed once the window closes and schedules clicks.
- `closeLoop()` records per-loop hit ratios and handles auto-tempo.
- Wait mode (`state.mode === 'wait'`, the default): `buildSteps()` groups the drill's notes by beat position; `waitNote()` matches presses against the current step, counts wrong presses as `extra`, and advances when the step is complete. No metronome, no timing grade; the report measures right-key % and recommends Timed mode at 50 BPM once a hand is ≥95% over 3 loops. Timed mode is the original clock-driven path.
- `finishReport()` builds the plain-text coach report and appends to a localStorage history.
- Latency: `state.latencyMs` (set by the Calibrate button: 8 clicks at 80 BPM, median tap offset) is subtracted from every incoming note time. Unmatched notes record the offset to the nearest same-pitch expected note in `nearOffsets`, so a systematic lag shows up even when everything misses; `wrongPitch` counts notes with no expected note of that pitch within 2 beats (octave mismatch signal).

## Next steps
1. Song mode: parse MIDI (write a small parser, or load a pinned UMD build of a MIDI library from cdnjs), assign hands by track or by split point, loop a bar range, slow tempo, same grading.
2. Coaching: a "Ask the coach" button that posts the report to a small endpoint calling the Claude API (keep the key server-side).
3. Progress view across sessions from the localStorage log.
