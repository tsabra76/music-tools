# Music Tools

Browser-based music production utilities for dark industrial, techno, and MIDI workflow generation. These are single-file HTML tools that run locally in any modern browser — no build step or server required.

## Tools

- **Dark Atmosphere Generator** (`dark-atmosphere-generator.html`) — layered dark ambient pads and evolving textures.
- **Dark Industrial Texture Generator** (`dark-industrial-texture-generator.html`) — industrial noise, metallic drones, and dense soundscapes.
- **Dark Techno Rhythm Generator** (`dark-techno-rhythm-generator.html`) — percussive techno grooves and rhythmic patterns.
- **MIDI Pattern Generator** (`midi-pattern-generator.html`) — chords, bass, and arpeggios with in-browser preview and Standard MIDI File export.
- **Sample Element Synthesizer** (`sample-synth.html`) — synthesized sample elements and sound design snippets.
- **Techno Hat Machine** (`techno-hat-machine.html`) — 16-step closed/open hi-hat sequencer with rolls, ghost hats, swing, presets, synthesized preview, and MIDI export.
- **Techno Hat Loop Generator** (`techno-hat-loop-generator.html`) — 50 pre-programmed open/closed hat loops (1–4 bars) with WAV 24-bit 48kHz export and ZIP packaging.
- **Techno Percussion Machine** (`techno-percussion-machine.html`) — 8-track percussion sequencer (clap, rim, shaker, toms, conga, cowbell, metallic) with presets, synthesized preview, and MIDI export.
- **Techno Drum Kit Synth** (`techno-drum-kit-synth.html`) — synthesize individual techno kit elements (kick, clap, hats, ride, toms, rim, shaker, cowbell, metallic hit) with pitch/decay/tone/drive and 16-bit WAV export.


## Usage

Open any `.html` file directly in a browser, or serve the folder locally:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Note

- All generator tools run fully client-side.