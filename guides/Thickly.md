# Thickly

![First page with three starting sounds](../pictures/thickly.png)

![Larger page with all stages](../pictures/thickly-full.png)

Two knobs have other names on the first pages: PHAT is called **Body** there, and Mix is called **Effect blend**.

## Gain match

PHAT makes the sound thicker, not louder. **Gain match**, at the bottom right of every view, keeps the output as loud as the input, so you judge the thickness and not the volume. It is on from the start and in every factory preset.

Play the loud part after a change. The button shows what it is doing:

| Button | Meaning |
|---|---|
| **play the loud part** | Nothing loud enough has played since the last change |
| **listening** | It is measuring. The level is already close and settles while you play |
| **-15.0 dB** | Measured. This one gain now stays put through quiet and loud parts |
| **off** | No match. PHAT then adds 10 to 38 dB |

It holds after 12 to 35 seconds of the loud part, soonest on a full beat and latest on a lone kick. It matches the finished blend of dry and effect, so it holds at any **Mix**, and it takes the volume out of **Input**: turning it up drives Thickly harder, not louder. **Output** comes after it: use that to set how loud the part sits. Turning a knob by hand or choosing a preset starts a new measurement. So does a part at least 1 dB louder than the one it was measured on, so a drop after a held intro is measured again.

The one gain fits the loud part. PHAT lifts quiet material more, so quiet sections come out louder than they went in: at PHAT 80 and Mix 100, about 6 dB louder for a section 7 dB down and 13 dB for one 20 dB down.

**Host automation** starts no measurement. When PHAT is automated, the held gain is corrected by what PHAT typically adds at that loudness. That is an estimate: usually within 2 dB, up to about 4 dB on a lone sub or on a break at Mix 50. Automating other controls leaves the gain as it is, so their level changes are heard.

**Switching PHAT on or off**, or turning it to or from 0, crossfades without a click. It takes about 60 ms.

**Exports** use a held gain without moving it. While the button still says **listening** or **play the loud part**, an export goes on measuring from its first bar, as playback does, so the level can move until it settles. For an export with one constant gain, play the loud part until the dB value shows.

The output clip comes after the match, and the match makes up for up to 5 dB of what it takes away. A finished track near -4 LUFS loses more than that at PHAT 0 and ends up to 1 dB quieter. For a more driven edge, raise Output or lower Ceiling.

## Drive shape

PHAT drives the sound in three stages and blends each with the untouched sound. **Drive shape**, in Advanced and Expert, sets how they blend:

- **Original drive** is the plainest one. It dips around 1 kHz and 34 Hz.
- **Full drive** fills both dips, so it sounds fuller: at PHAT 79 about 18 dB more at 1081 Hz and 9 dB more at 33.6 Hz.
- **Full, tight sub** does the same and lets the sub arrive sooner: 40 Hz after 2 ms instead of 44 ms. Thickly starts with it, and the factory presets and the three sounds on the first page use it.

## Saturation

Open **Expert → Saturation** to assign a model and drive to the low, mid, and high bands. The Linkwitz–Riley crossovers sit at 250 Hz and 3.2 kHz. Each band offers soft clipping, wavefolding, tape, transformer, and a custom transfer curve. Tape rounds off loud parts gently. Transformer adds warmth that is strongest in the lows.

Draw the curve with the mouse and select **Custom curve** on any band that should use it. **Reset curve** restores the linear shape. **Preserve transients** blends each band's attacks toward the original signal. The **Saturation residual** spectrum shows the changes made by this stage on the left channel before the later Thickly processing, including added harmonics and changes in the input frequencies.

Higher **Studio** settings sound a little smoother and use more CPU. The bands start Off. Model, drive, curve, and transient settings are saved with the project and with user presets.

[Back to all plug-ins](../README.md)

---

<img src="../pictures/vst-compatible.png" alt="VST Compatible" width="90">

VST is a registered trademark of Steinberg Media Technologies GmbH.
