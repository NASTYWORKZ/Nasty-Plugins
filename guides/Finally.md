# Finally levels and mastering review

![First page with Input, Drive and the loudness meter](../pictures/finally.png)

![Larger page with all master controls](../pictures/finally-full.png)

## The order: glue, tone, clip

1. Loop the loudest part of the song.
2. Turn **Input** until its marker is in **Good** (-16 to -7 LUFS).
3. Set **Glue** until its meter shows 1 to 2 dB, then **Tone**. With **Gain match** on you hear if they help or hurt.
4. Turn **Drive** up until the marker under **Your real master loudness** is in **Good** (-7.5 to -4.5 LUFS). Stop earlier if you hear damage.
5. Play the loudest part once more before you export. Finally only knows what it has heard.

Nothing in Finally moves the level by itself. Input and Drive stay where you put them.

**Clipping** under Drive shows how much the clipper takes off the peaks. The bar turns amber above 6 dB: turn Drive down, or fix the drums and bass in the mix first. If it is still quiet at 4 dB or more, more Drive only adds damage: the status line then asks you to clip the drums and duck the bass first. With Hard Clip off, the card shows what the final stop still cuts. The status line says the same in words, and warns about anything that would spoil an export, such as bypass.

The zones are for the Master track. On a drum bus, set Drive by ear and by the Clipping number.

Turned the whole mix down? Click the loudness meter and play the loudest part again. Otherwise the marker reads too high for up to a minute.

## Gain match

**Gain match**, the switch at the bottom right of every page, plays the master at the same volume as your mix, so you judge the sound and not the loudness. The big number still shows the real loudness. Switch it off to hear the real level. Exports always ignore it. Recording into Edison or a mixer track is not an export, so switch it off first.

## Hear it on

**Hear it on**, beside the status line (in the header on Advanced and Expert of the full editor), plays the master the way a site or a phone plays it: **SoundCloud**, its **Weak** stream, **Spotify**, **Mono** or a **Phone speaker**. The button lights up and names what you hear.

- **Original**, **Compressed** and **What got lost** switch between your master, the result and the difference, at matched volume.
- **Its volume** also turns loud songs down as Spotify does.
- It is a close guide with real encoders, not the site itself. The phone is a rough guide.
- You hear it about 0.15 s late. The meters keep showing the real master.
- It is never in an export, and it is always off when a project or preset loads. Closing the panel or the window leaves it on.
- Recording into Edison or a mixer track is not an export: switch it off first.
- With **Gain match** off, the peaks can go over 0 dB, as they do in a player. The panel says so.

Check the finished file in Readily.

## Glue

**Groove** follows the hits and **Steady** holds the level more evenly. Both have one knob.

## The limiter is optional

Hard Clip already holds the **Ceiling**, so the limiter is off to start with. If you use it, 0.5 to 1 dB is enough: switch it on in its card at the top, then turn its knob left until the meter reaches the green mark. The ceiling starts at -0.20 dB, because phones and cheap players can distort when peaks sit right at 0.

**Peak order** only matters when both are on. **Clip, then limit** is the normal order. The two are not matched in level, so compare them at the same loudness.

## Oversampling and true peak

Clip **Oversampling** starts Off. Off keeps peaks exactly at the ceiling. 4× is smoother when you clip hard. It is a choice of sound, not a way to get louder.

**True peak** makes the limiter duck more and can soften the kick. Use it only for a site that demands it. The true peak reading is information: a loud master normally goes over 0 between samples.

## Peak to loudness

This reading is in Advanced and Expert. It is the current peak minus the short-term loudness. Small means squashed. If it falls and the mix stops getting louder, back off.

## Sub presets

**Clean Sub** is a gentle linear-phase shelf that turns the lowest sub down by about 2 dB (2 dB at 35 Hz, 0.4 dB at 80 Hz). **Sub Cleanup** is a real cut below 23 Hz. It also thins the lowest bass notes a little, so skip it if the sub is already clean.

## If a mixer track drops out

Turn off **Mono check** first. If the track still drops out, note which plug-in comes first and whether bypassing Finally restores sound. When you want Finally to control the final peak level, put the imager before it.

## Match your mix to a reference

1. Open **Full editor → Expert → Reference** and load the reference file. **Reference** plays it at its original level. The mix meters continue to measure your mix.
2. Select **Full track** for the file's integrated LUFS or **Loudest 16 s** for that excerpt's integrated LUFS. Play the corresponding part of your mix. For a whole-song match, play the whole mix. **Auto section** instead compares short-term LUFS against a similar passage.
3. Press **Match mix to reference**. With the limiter and clipper both off, a boost stops where peaks reach -0.2 dB. Finally applies the difference to your mix, returns to **Mix** and starts a fresh integrated measurement when the gain changes. The mix gain is part of project and preset recall, including offline renders. You can remove it with **Reset mix gain**.
4. Replay the same passage to verify the result. Gold is the mix, pink is the reference. Boosts feed the existing peak protection, so the actual result can fall short. Check the LU difference below the meter. Cuts lower the finished output.

## Low end, hits and sides

Under the loudness, punch and width cells, **Expert → Reference** shows three readings of the mix, beside the loaded reference. Without a reference they show a typical range for loud bass music, marked Refs. They describe the mix and do not grade it.

- **Low end**: how much of the loudness comes from the lows. Refs: 31 to 50%.
- **Hits over gaps**: how far the hits stand above the gaps between 1 and 5 kHz. Refs: 18 to 36 dB.
- **High sides**: the sides against the middle between 4 and 8 kHz. Refs: -11 to -3 dB.

They need about 8 seconds of music. The **4-8 kHz** row under Stereo Check shows what those highs lose in mono.

## Review a pass

Open **Expert → Mastering review** and play the song from start to finish. The graph records one-second points for short-term and integrated LUFS and keeps up to two hours. It retains the pass when playback stops and starts a new pass after a transport seek. **Clear history** starts a fresh measurement. **Copy report** copies the measurements and findings, including the true peak for information, loudness relative to the audition target, flattened hits (low punch), negative stereo correlation, and interior quiet passages.

**Audition** plays the mix at −14, −16, or −23 LUFS while reserving 1 dB of measured true-peak headroom. It is never in an offline render. Switch it off before a real-time export.

The review also mentions wide highs that lose level in mono, and a low end that takes up much of the loudness. Upload the WAV or FLAC, not an MP3.

**Auto section** looks for a similar recent contour, crest factor and stereo width. Width is the side-to-mid amplitude ratio and punch is the peak-to-RMS crest factor.

**EQ Phase** sits next to the EQ. **Linear** (the default) keeps low-end peaks down and adds about 0.1 s of delay, which FL Studio lines up. Very narrow bells below about 100 Hz reach the same gain but come out wider than in Minimum. **Minimum** has less delay.

Finally has no width control. Use Widely before it for that. Finally shows the mono check and what gets lost in mono.

Studio quality caps clip oversampling at 2× in Eco, applies the existing control in Standard, and raises 2× or 4× to 8× in Ultra. Off stays Off, also with Ultra export.

[Back to all plug-ins](../README.md)

---

<img src="../pictures/vst-compatible.png" alt="VST Compatible" width="90">

VST is a registered trademark of Steinberg Media Technologies GmbH.
