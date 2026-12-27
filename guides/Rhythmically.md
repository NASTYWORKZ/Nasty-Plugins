# Rhythmically

![First page with the steps](../pictures/rhythmically.png)

![Larger page with the bands](../pictures/rhythmically-full.png)

**Input** sets how loud the sound goes in, **Output** how loud it comes out. On every guided page they sit beside the In and Out lights: set both so the loudest part reads Good. Presets leave Input as you set it, and bypass passes the original sound.

The presets in **Duck, no routing** make room for the drums without a sidechain. **Kick and snare gaps** turns the bass down by about 8 dB where a two-step beat has its kick and snare, **Kick and snare gaps, light** by about 3.7 dB. For another beat, move the low steps.

Open **Expert → Pattern tools** to edit playback rules without leaving the pattern. **Probability** sets how often a step plays. **Cycle condition** counts from the start of the pattern, with the Fill condition playing on the fourth cycle of each group.

Select a lane and set its **Length** to make it wrap independently. Zero follows the main **Steps** value. A three-step Body lane against a four-step pattern returns to the same alignment after twelve steps. **Humanise** shifts individual hits and varies how strongly they act. **Variation** changes their movement from cycle to cycle.

**Import loop** reads the timing of nearby hits in an audio file into the Timing lane. Use a trimmed loop whose duration spans that lane's full length. Adjust the extracted offsets in the Timing lane if the loop contains busy fills.

Draw and edit in pattern **A**. Select **B**, **C** or **D** and click **Capture** to store A's lane values in that slot. **Edit snapshot** copies a stored pattern back into A. Use **Play** to select a slot without editing it, or set a **Pattern MIDI root**. The root note plays A, and the next three semitones play B, C and D. Snapshots persist with the project and user preset.

[Back to all plug-ins](../README.md)

---

<img src="../pictures/vst-compatible.png" alt="VST Compatible" width="90">

VST is a registered trademark of Steinberg Media Technologies GmbH.
