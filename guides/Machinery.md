# Machinery (by NASTY)

![Cards page with ten drum lanes](../pictures/machinery.png)

![Synth page with twelve drum pads](../pictures/machinery-synth.png)

A drum machine for samples, synth drums and breaks. It is a VST®3 plug-in for FL Studio on Windows.

## Drum synthesizer

1. Open **Kits** and choose a synth kit, for example **Pocket**. The Synth page opens and switches the unlocked lanes to Synth.
2. Select **Closed hat** and try Silk, Scissor, Sand or Chrome. Drag the points on **Pitch** and **Volume** or adjust Alloy, Tone, Noise and Length. **Vary** gives the selected sound a different starting point. **Undo** restores the last edit.
3. Pick a groove and press play in FL Studio. **Drag MIDI** puts the pattern on the Machinery track.
4. Use **Drag WAV** or **Export WAV** for a single 48 kHz, 24-bit stereo hit. The main **Save** button stores the entire kit, including samples, source switches and synth edits.

There are 14 synth kits. All voices use oscillators, filtered noise, resonators and envelopes, so they need no sample files. A new Machinery starts with every lane on Sample.

| Pad | MIDI | Machinery lane |
| --- | ---: | --- |
| Kick | 36 | Kick |
| Snare | 38 | Snare |
| Closed / open hat | 42 / 46 | Closed hat / Open hat |
| Rim / Clap | 37 / 39 | Rim/Clap |
| Sub | 48 | 808/Sub |
| Perc / Shaker | 75 / 82 | Foley/Perc |
| Crash | 49 | Crash |
| Ride | 51 | Ride |
| Tom | 45 | Tom/Extra |

**Sample** plays the existing sample. **Synth** uses only the selected model. **Layer** plays both. Click any pad to hear the synth alone while editing. Choose **All lane sources** to change the whole kit. Rim and Clap share a source, gain, mute and output, as do Perc and Shaker. They have separate synthesis controls and notes. Notes 60 to 69 play the Machinery lanes in their original order.

## Sampler and mixer

- 10 fixed drum lanes: kick, snare, closed hat, open hat, rim/clap, 808/sub, foley/perc, crash, ride, tom/extra.
- Drag and drop audio files or folders onto lanes.
- Drag a `.fst` preset onto the plugin to extract referenced audio paths.
- Each lane has its own sample picker, Hit level, gain, attack, sustain and preview, and says when a file is missing.
- Each lane and loop row can go to its own mixer track. Switch it with **To: Main**, or split all of them at once in the **Outputs** menu. OUT 1 is the main output, 2 to 11 are the lanes and 12 to 19 the loop rows.
- Attack up keeps the peak of the hit at Hit level and lowers the body instead, so the snap survives the safety clip.
- Samples loaded onto a lane that plays only the synth switch it back to Sample. A sorted folder leaves locked lanes alone.
- The foot of Cards shows three steps, one sentence that says what to do next, and an output marker. Too hot begins where the safety clip takes off more than 0.5 dB. Its tooltip lists the keyboard shortcuts.
- The **Output** knob sits beside the Out light at the bottom of every page. It sets the level of every output, before the safety clip. Kits leave it as you set it.
- Plays the MIDI grooves that come with FL Studio's FPC and your own MIDI files too.

## Cards and Lanes

Both show the same ten lanes. Cards shows a five-by-two selector grid with the sample editor underneath; Lanes shows ten compact strips with the same editor on the right. Click a lane or its Edit button to select it. Switching views changes nothing in the sound. A locked lane keeps its sample and settings through Randomise (one lane or all) and kit loading. **Safety clip** (on from the start) comes last: it leaves everything below -1.5 dBFS alone, rounds off what is above, and never goes over -0.1 dBFS. Hit level applies only while Normalize is on. It is greyed out otherwise and, with Length and Normalize, on a lane that plays only the synth.

Attack and Sustain go from -100 % to +100 %. 0 % is off.

## Loop mode

The **Loops** view (fourth button at the top) holds up to eight breaks or loops that play in time with the host, alongside the one-shot lanes.

- Drop a break or loop on a row. Its tempo comes from the file name (`172BPM`, `_174_`), then the folder name, then from where its hits fall. A half-time name (`_86_` in a 172 project) is doubled. BPM and bar count can be edited on the row.
- Every hit becomes a block on the row, labelled kick, snare, hat or other by its sound. Only blocks that are on are heard. **K / S / H** keep just that type (Ctrl- or Shift-click adds a type), **All / None** switch everything, click or drag across blocks to switch single hits, right-click a block to relabel it.
- **Slice** places every hit on its beat at original speed (punchy; a much slower project leaves gaps). **Stretch** keeps each attack and stretches the tail to fill the gap (for tops, rides, shakers).
- Each row has volume, pitch (semitones), mute and **Remove**. **Loops on** switches the whole loop side. **Drag stems** drops every loop row into the DAW as its own WAV at the project tempo.
- Loops follow the host song position and are silent while the host is stopped. The first sample of a file is taken as bar 1, beat 1.
- Rows are saved with the project (file paths, hits, labels, on/off). Kits do not hold loops.

The labels are a best guess: sub-heavy jungle loops and lo-fi breaks need the odd block relabelled by hand.

## Original MIDI bank

312 original patterns are in the plug-in: Jungle 56, Drum & Bass 72, Breakbeat 32, UK Garage 28, Dubstep 28; House, Techno, Hip-Hop and Trap 24 each. Many come as a set: Main, Breakdown, Build and Turnaround. The sequencer groups hits into sixteenth-note cells for display and keeps the original swing, triplets and rolls when you edit a different cell. Accenting a group changes its velocities together. Clearing it removes every hit in that cell. There are nine simple starter grooves as well.

The last 40 patterns (Drum & Bass 24, Jungle 8, UK Garage 4, Dubstep 4) feel more like a played break. Kicks and main snares sit exactly on the grid at full level. Odd sixteenth hats are about 8 to 14 dB quieter than the eighths and up to 22 ms late in Drum & Bass. Ghost snares sit about 13 to 17 dB under the main snare. In the UK Garage patterns the odd-step kicks are late too.

The pattern menu groups starter, original and imported grooves under one heading per genre with a count. Choose a genre next to the pattern dropdown. Previous/next pattern navigation stays in that genre. Your own MIDI files are sorted by their folder or file name. Playback follows the song's tempo.

Percussion uses MIDI note 75 and Sub/808 note 48.

[Back to all plug-ins](../README.md)

---

<img src="../pictures/vst-compatible.png" alt="VST Compatible" width="90">

VST is a registered trademark of Steinberg Media Technologies GmbH.
