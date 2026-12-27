# Dynamically

![First page with three starting sounds](../pictures/dynamically.png)

Loop the loudest eight bars. On the first page, choose **Even out**, **Join the mix** or **Punch forward**, then turn **Catch more** left until it says 1 to 6 dB turned down. The names below are the ones in **Full editor**.

For gain staging, choose **Clip to zero** in the preset menu. **Clean start** has the compressor on and clipping off.

## Simple

1. **Shape**. Leave a consistent hit alone. Use Punch to change the attack. If the hits vary too much, turn up Compress and compare at the same volume.
2. **Balance**. Use the kick as an anchor. Bring up the snare and bass in context, then tuck the hats underneath. Use Duck only when a routed drum needs more space. Use Tone for a quick tilt.
3. **Push**. Turn Cubic Clip up just enough to soften stray peaks. Ease back if the kick loses its attack or the bass gets gritty. Set Output to sit the part in the mix.

The marker over **In** shows how loud the part arrives, and one line at the bottom says which knob to turn and which way. Good means the loudest hits are turned down by 1 to 6 dB. The zones move with your settings. **Out** is too hot above 0 dBFS. Neither ever changes the sound.

The three sounds in the guided editor start where normal drums, peaking between -6 and 0 dBFS, are turned down by about 2 to 4 dB.

## Gain match

The switch at the bottom right is on from the start and in every view. After you change a setting or choose a preset, play the loud part. Gain match compares the output with the input there, then holds one gain, so you hear the change and not a louder signal. Quiet passages do not count, and the gain does not move again until you change something. Only a part at least 1 dB louder than what it measured, such as the drop after an intro, makes it measure again, once. For a new measurement of the same sound, switch it off and on. Host automation does not start it.

| Under the switch | Meaning |
| --- | --- |
| Play the loud part | Nothing loud enough has played since the last change |
| -3.2 dB: play loud part | The same, and the gain from before the change is still applied. An export made now uses it |
| Listening | Measuring. Eight to twenty seconds of the loud part, already matched on the way |
| -3.2 dB | Held. The value is saved with the project and used in the export |
| +1.0 dB (limit) | An exact match would need more than -18 to +12 dB or push peaks into the cubic ceiling |

**Output** comes after the match and still sets the level. Add loudness once, in Finally.

Most ducking presets keep the match on, because it leaves the dips of the **Sidechain** page alone. The same goes for a dip you set there yourself. A few presets switch it off: **Pump (kick ducks it)** and **Ring Mod Duck**, because it would lift the part between the hits, **DnB Sub Duck -20**, **Unmask / external key**, and all of **Clip to zero**, because there the ceiling is the level you want.

## Clip to zero

| Preset | Sample ceiling | Drive |
| --- | ---: | ---: |
| Kick, Bass, Reese, Sub | −6 dBFS | 0 dB |
| Snare | −6 dBFS | +0.5 dB |
| Hats | −9 dBFS | 0 dB |
| Drum bus | 0 dBFS | +2.2 dB |
| Clip | 0 dBFS | 0 dB |

These are adjustable starting points. Compression and Gain match are off in all of them. **Ceiling** turns the result down after the clipping. It never turns a quiet hit up.

Even at zero drive a cubic curve can colour a hot signal. For an already clean sub, try simple gain trim with clipping off. With clipping off the clip ceiling is inactive. Check the bus after summing and check the master separately. Later effects, faders and summing can all change the level.

## Advanced

![Larger page with compressor and clipper](../pictures/dynamically-full.png)

**Attack** shapes the leading edge. **Sustain** changes how much of the tail you hear. Shorten the tail to give the next hit more room.

Try **VCA** on a break or **Bus glue** on a group. Slow the compressor attack to let the front of the hit through. Set Release so the meter comes back before the next beat. Reduce **Mix** to bring dry sound back. **A/B Match** plays the matched original while lit, and an orange bar at the bottom says so in every view. An export always contains the processed sound: A/B Match, the difference monitors and Sidechain Listen are ignored in it, and it never changes a setting. With Auto drive the export starts from the peaks the clipper heard in playback, so its first hits are as loud as in the loop. If Output pushes the sound into the clip ceiling, the window shows how many dB are cut off there and asks you to lower it.

**Clip presets.** Snare clip / 2 dB, DnB Drum Bus Clip 2dB and DnB Sub Control have a fixed clip drive. It suits drums peaking around −3 dBFS. In the guided editor, while the clipper works and the compressor is off, Simple shows **Trim the peaks** and **Snap**, and the line at the bottom says how much is trimmed. 1 to 3 dB is good. A sound such as Join the mix adds the compressor in front of the clipper and brings its knobs back. One Undo takes it away again.

**Join the mix** and the preset **Music Bus** listen above 500 Hz only (Sidechain HP), so the kick and the sub do not pump the rest. The other two sounds listen to everything.

Set the ducking amount for each input separately. The signal indicators show which send is arriving. **Drive** pushes audio into the cubic curve. **Ceiling** caps the processed samples even if you boost Output. Inter-sample peaks can still exceed the sample ceiling. Open the analyser from the menu to check true peaks.

## Expert

The five EQ faders are relative to Simple's Tone tilt. Double-click a fader to reset it.

The menu beside **Tone** sets how the tilt and the faders work. **No phase shift** keeps the shape of the wave and makes the sound about 50 ms late, which FL Studio lines up. There is no delay until you move a tone control. After that it stays, also in the saved project, so tone automation never changes it halfway. Move a tone control once before you export automation that starts at 0. **No delay** is for playing live. Presets leave the menu as you set it.

**Adaptive** in Compressor Timing allows more of a fresh hit through and recovers more quickly after it. On sustained audio the compressor tightens its attack and recovers more slowly. Attack and Release set the starting times. Open **Analyser → Wave** to see the compressor's gain reduction in amber over five seconds of input and output.

The **Parallel** preset folder includes **Matched Drum Crush**, **Matched Vocal Lift**, and **Matched Bus Density**. Set **Mix** to blend in the compressed sound. Gain match keeps the blend at the level of the input so you can judge it fairly.

### Sidechain

![Sidechain page, showing how far the bass drops at each hit](../pictures/dynamically-sidechain.png)

Open **Sidechain** at the top. It is the same page in both editors. Put Dynamically on the bass, then connect the drums in FL Studio:

1. In the mixer, click the track with your kick and snare, or your drum bus.
2. Right-click the arrow at the bottom of the bass track and choose **Sidechain to this track**.
3. In Dynamically's window, click the gear at the top left, then **Processing**. Right-click the number under **Input 1** and pick your drums.

Play the song. The page then shows how far the bass drops at each hit. Pick a style:

- **Light dip** drops the sound by 6 dB under the kick and 4 dB under the snare. That is about what a sub compressor usually takes.
- **Clear space** drops it by 12 dB.
- **Full gap** drops it by 36 dB, which is almost silent, like volume automation drawn on a bass bus.

**How much** sets how far it drops and **How long** how slowly it comes back. The dip is the same however loud the drums arrive, and Gain match leaves it alone.

One send is enough. The low thump sets off the kick's duck and the crack the snare's. If cymbals or percussion set off the snare too, send the snare on its own to **Input 2** and switch on the light beside it, since FL can leave it off. Dynamically then uses that for the snare.

Expert has the rest: **Duck band** ducks only a part of the sound, **Trigger filter** chooses what sets off the duck, and **Auto trigger** can be switched off to set the thresholds by hand.

For master processing use Finally. For stereo width use Widely.

[Back to all plug-ins](../README.md)

---

<img src="../pictures/vst-compatible.png" alt="VST Compatible" width="90">

VST is a registered trademark of Steinberg Media Technologies GmbH.
