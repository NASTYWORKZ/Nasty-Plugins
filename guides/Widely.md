# Widely

Stereo width in five bands, with a phase limiter so the sides never vanish in mono.

## Quick start

1. Put Widely on a synth, a drum bus or the mix bus, before Finally.
2. Leave **Safe** on. Drag the bands in the picture outwards, or turn up **Width**.
3. Watch **Lost in mono**. With Safe on it usually stays around 2 dB or less.

**Gain match** at the bottom right is on from the start. It keeps the output as loud as the input, so you judge the width and not the volume.

## The picture

The lows are at the bottom, the highs at the top. Middle and sides are drawn over each other, the same to the left and right of the centre line. **Further out always means louder**, on one scale for everything.

| What you see | What it means |
|---|---|
| Brown | The middle (mono) is louder here than the sides |
| Pale yellow | The sides are louder here than the middle |
| Amber | Both: up to here middle and sides are equally loud |
| Orange stripes | What the limiter takes away from the sides right now |
| Dashed amber line | What Spread and Depth add |
| White line | The width you set for each band, on the scale at the top |
| Red outline | The sides of this band cancel in mono |

The picture always shows the finished sound without gain match, also during Solo, Mute and Listen. Bands you do not hear are dark. With the power off it gets darker and keeps moving; only the red outline stays bright.

**Overlap** shows all of it, **Sides** only the sides, **Apart** the middle on the left and the sides on the right. The bar below is the correlation: right is safe in mono, left cancels.

With the mouse:

- Drag a band sideways for its width. Hold Shift for small steps. Double-click sets 100 %.
- Drag a line up or down to move a split. Double-click puts it back. In Safe only the lowest one moves.
- Right-click a line to remove that split. The + on the dashed line brings it back. In Safe the lowest one stays.
- In Advanced and Expert a click chooses the band whose Gain, Width, Spread and Depth you see below.

**Full editor** has every control at once, the same on all three tabs. Undo and Redo are there too. Grey controls do nothing at the moment. They show the value in use: a band that is off reads 0 dB, 100 % width, no Spread and no Depth, and its own values come back with **On**. Time and the three modes stay grey until you turn up Spread, Delay until you turn up Make wide.

A small **x2** beside a width in the guided editor means that x2 is on for that band, so the width in use is higher than its dial says.

With the power off you hear the sound as it came in. **Listen** still works then: Hear mono and Hear sides play the middle or the sides of the original, so you can compare. Solo and Mute rest until the power is back.

## Safe

- The lowest band is mono, and never ends below 109 Hz. You can move that split up to 300 Hz.
- The other three splits are fixed at 413 Hz, 2.1 kHz and 9 kHz, because the limiter is set up for them. Turn Safe off and your own splits come back.
- The phase limiter works in every band with a stricter limit. Nothing else on the panel can loosen it. **Keeps above** shows the limit in use, never below 0.38 in Safe, and **Recovery** never goes below 80 ms.
- When the middle stops, the sides stop with it.
- A band usually loses about 2 dB or less in mono, however far you push it. Short moments can lose about 3 dB.
- **Live split in Safe** makes the sides 2 to 4 dB quieter than Sharp does. That is the price of its short delay.
- As soon as you use Spread, Depth or a band gain, Safe holds the sides back up to 1 dB more in that band and its neighbours. Plain width is not affected.
- Safe works per band, not per note. With only a few notes playing, a single quiet side note close to a split can still vanish in mono. The whole sound barely changes.
- That happens more easily in the Live split. Use Sharp when single side notes have to survive in mono.
- On sirens and lasers that glide, keep the Spread **Time** short. Long times can lose a lot in mono there. Gliding saw basses are fine.
- On a soft synth, sides near a split are turned down hard when the middle around them fades. The width of some chords then moves as they drift. Turn Safe off, or solo the bands and lower the width there, if you hear that.
- A finished track often ends up **narrower** at 100 % with Safe on, because Safe trades width for mono safety. Turn Safe off if you want the original width.
- It covers mono and phase. It does not limit loudness or stop clipping: more width can raise the peaks, and Finally deals with those.

## Controls

| Control | What it does |
|---|---|
| Gain match | In every view, at the bottom right. Play the loud part after a change: it listens, then holds one gain. The gain is saved in the project and used in exports. It pauses during Solo, Listen and bypass, and presets never switch it. |
| Width | Multiplies all five bands. 0 is mono, 200 is double. |
| Low to Top | Width of each band. |
| Phase limiter | Turns the sides down only while they are louder than the middle. The middle is never touched. |
| Keep above | Lowest correlation allowed. Higher is safer and narrower. |
| Recovery | How fast the width comes back. 250 ms to start with, at least 80 ms in Safe. |
| Make wide, Delay | Adds sides to a mono sound. They cancel cleanly in mono. Delay goes from 1 to 40 ms: short is safest on drums, and long times are heard as an echo on fast drums. |
| Flip right | Repairs a recording with one channel upside down. Widely tells you to press it only when the lows are upside down too. On a normal sound it would take the bass out in mono. |
| Listen | In the full editor: Hear all, mono, sides, what the limiter removed, or everything Widely changes (the output minus the input). It turns orange when it is not on Hear all. Exports always use Hear all. With the power off, mono and sides play the original. |
| Solo, Mute | On each band's row. For listening only: exports always play every band. |

### Per band

| Control | What it does | In Safe |
|---|---|---|
| Gain | Turns the whole band up or down, -6 to +6 dB. | Free, also on the lows |
| Spread, Time | Makes new sides from the middle. Time is 0 to 40 ms: short is tight, long is roomy. Drums can echo above 20 ms. | Not on the lows |
| Late, Copy, Blend | Late: one side comes later. Copy: a late copy on the sides. Blend: both. | Late keeps the middle as it is |
| Depth | Adds a small room at the sides, ten short reflections. Also works on a mono sound. | Not on the lows |
| x2 | Width above 100 rises to four times instead of two. | Not on the lows |
| Force | How strongly the limiter pulls the sides in. | Always 100 |
| Hard, Smooth, Auto | Hard acts only when needed. Smooth always works a little. Auto works like Hard at 100 and Force becomes its speed: low is fast, high is slow. | Always Hard |
| On | Off leaves the band as it came in. | The limiter and the mono lows stay |
| Removed split | Right-click its line in the picture: the upper band follows all settings of the lower one. The limiter still works in five bands. | The lows always stay on their own |

Late without Safe and without True Phase is the real thing: the right side comes later, and that can leave holes in mono. With either of them on, the middle stays untouched.

### All bands

| Control | What it does |
|---|---|
| Input | How loud the sound goes in, also beside the In light in the guided editor. Set it so the loudest part sits in Good. Presets leave it as you set it. |
| Colour | Warm harmonics on the sides only. Steady tones do not fold back, also when the sides are hotter than 0 dB, so there is no oversampling switch. |
| Mix | Blends in the sound without the width work. In Safe it works before the limiter, so 0 % is your sound made mono safe. |
| True Phase, Reach | Turns left and right towards each other where they cancel. It changes no levels, so panning stays. Reach is the longest left-right delay it can repair. It can change the tone of a detuned bass. Off in the live split. |
| Split type | Sharp (start setting), Soft with gentler slopes, or Live with almost no delay. |
| Side input | The limiter listens to another track sent into Widely's side input. In Safe it can only take more away. With nothing connected it does nothing and its button is orange. |
| Link bands | Turn one band and the others move by the same amount: Gain, Width, Spread, Time, Depth and Force. Each stops at its own end, and one Undo takes it all back. In Safe the lows stay out of it. It also works on the guided dials and in the picture; **Link bands is on** shows there, and a click on it switches it off. Automation moves only its own band. |

On a mono track Spread, Depth, Colour and Mix do nothing.

## Presets worth knowing

- **Tree** (Mix moves): Safe off. Low mids and high mids very wide, louder lows, a narrow top. The limiter only works on the two widened bands.
- **Master Contrast** (Master): mono lows, slightly wider low mids and top, mids left alone. Safe on.
- **Fast Bass Drums** (Drums): wide mids and high mids, mono top. For busy drums at 174.
- **Reese Solid Middle** (Bass): lows mono up to 140 Hz, a little width in the middle, narrow top.
- **Bass Wide Second Octave** (Bass): lows mono up to 170 Hz, wide right above that.
- **Closed Top** (Drums): wide mids with a narrow top, for sharp hats that stay solid.
- **Deep Master** (Master): a little Depth from the low mids to the high mids. Safe on.
- **Phase Repair** (Repair): True Phase on, for a recording whose sides cancel. Safe on.
- **Mix moves (Safe off)**: Tree and thirteen more ready-made width settings. Safe is off in them because their splits and limiter styles differ. Turn Safe on to protect them; their own splits 2 to 4 and limiter styles then wait until it is off again.

## Delay

| Split type | Delay at 44.1 kHz | At 48 kHz |
|---|---|---|
| Sharp or Soft | 165 ms (7264 samples) | 151 ms |
| Sharp or Soft with True Phase | 246 ms (10848 samples) | 226 ms |
| Live | 7.6 ms (336 samples) | 7.7 ms |

Sharp and Soft are linear phase, so they do not make peaks taller the way ordinary crossovers do. FL Studio lines everything up on playback, but they are not for playing live through. Live is for that. It keeps every level, but peaks can rise by a few dB, so use Sharp for a master. Its first split is as steep as in Sharp, so the lows stay just as mono in Safe.

Changing the split type to or from Live, or switching True Phase, makes a short gap while the delay changes. An export keeps the split it starts with; Widely does not switch Live to Sharp for you.

It runs at up to 192 kHz.

[Back to all plug-ins](../README.md)

---

<img src="../pictures/vst-compatible.png" alt="VST Compatible" width="90">

VST is a registered trademark of Steinberg Media Technologies GmbH.
