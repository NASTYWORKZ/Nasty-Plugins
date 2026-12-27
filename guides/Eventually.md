# Eventually

![First page with three echoes](../pictures/eventually.png)

![Larger page with the delay controls](../pictures/eventually-full.png)

Simple has the two main knobs of the sound in use (Echo, Crystal, Space or Multi-tap) and **Echo level**. Open **Full editor → Taps & MIDI** for individual repeats, direction changes, diffusion and MIDI throws.

**Input** sets how loud the sound goes in, from -24 to +24 dB. It sits beside the In light on the guided pages, and at the bottom of the full editor. With Gain match on it changes how hard Ducking and the tape work, not how loud the plug-in is. On a send track, with Mix at 100 %, it does set the volume. **Output**, beside it, sets how loud the finished sound goes out. Gain match leaves it alone, so turn it down when Out says Too hot. Presets leave both as they are, and bypass passes the original sound.

**Soft clip loud peaks**, at the bottom of the preset menu, rounds off everything over about -1 dBFS, your drums too. It starts off, so nothing touches the original sound.

In **Echo**, turn on **Multi-tap** to play up to four repeats. Each row has its own time in milliseconds, pitch in semitones, pan, level and low-pass cutoff. Set a row's level to zero to mute it. The display shows where the active repeats land.

In **Crystal**, enable **Reverse**, then raise **Reverse to forward**. The percentage sets where each slice starts to turn forward. At zero the slice plays entirely in reverse.

Raise **Diffusion** to spread the wet repeats into a denser tail. To make a MIDI throw, route MIDI notes to Eventually and turn on **MIDI throw**. A note opens the delay input for **Throw length** at the note's velocity. The dry signal and any existing repeats continue while the input is closed.

Higher **Studio** settings sound a little smoother and use more CPU. **NASTY Link** can turn the echoes down from another NASTY plug-in, but only in playback. For an export use **Ducking** instead.

[Back to all plug-ins](../README.md)

---

<img src="../pictures/vst-compatible.png" alt="VST Compatible" width="90">

VST is a registered trademark of Steinberg Media Technologies GmbH.
