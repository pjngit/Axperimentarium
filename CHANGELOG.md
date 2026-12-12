# Changelog

## v0.2

- Rewritten from the ground up in C++. Same sound, same presets, same library folder: v0.1's presets and settings open as they are.
- About a quarter less CPU, and far fewer spikes: hard playing into the power amp and the PITCH and SYNTH pedals no longer cause dropouts at small block sizes.
- Changing preset while you play no longer pops. The rig is swapped with a short fade.
- LOOPER: a new look with a waveform per track, a metronome with count-in, loops made to the click, undo of the last overdub, tap tempo, and keys (Space, S, Z, T, C, 1 to 4, Up and Down).
- PLAY ALONG (in SETTINGS): hear what Windows is playing, a video or a backing track, through your interface together with the rig. It is added after the looper, so a loop never holds it.
- CALIBRATION: Measure now holds your highest peak, so Apply lands where your hardest chord really is. If you calibrated in v0.1, measure once more.
- The download is 12 MB instead of 51 MB, with no .NET runtime inside.
- Needs a processor with AVX2 (most PCs from 2015 on).

## v0.1 (first public release)

- Modelled preamp, power amp and speaker load, plus Neural Amp Modeler (`.nam`) captures.
- Modelled cabinets with placeable microphones; 33 bundled cabinet impulses.
- Circuit-modelled drives and fuzzes; compressor, limiter, wah, EQ, modulation, pitch, synth, delay and reverb pedals.
- 24 bundled rooms (SPACE) with input or room drift.
- Two amps in stereo or blended, looper, tuner, 100 presets.
- Import `.nam`, `.wav` and zips by drag and drop.
