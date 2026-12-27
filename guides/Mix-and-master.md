# Mix and master, step by step

Loud and clean is won in the mix. Finally only finishes it. Do the steps in order, always while the loudest part plays, and leave **Gain match** on so you hear the change and not the volume.

## The mix

| | Where | What to do | Why it helps |
|---|---|---|---|
| **1. One clean sub** | Bass track: **Deeply** | Press **Solid sine**. Play one note at a time and wait for **Locked**. | Too much low end eats the most headroom. |
| **2. Cut the rumble** | Everything that is not kick or bass, on one bus: **Tonally** | Load **Master Low Cut**, then turn **Low cut** right until you just miss something, and back a little. | Lows you cannot hear still take up level. |
| **3. Clip the drums a little** | Snare: **Dynamically**, preset **Snare clip / 2 dB**. Drum bus: preset **DnB Drum Bus Clip 2dB** | Play the loudest part. Turn **Trim the peaks** until the line at the bottom says **Good** (1 to 3 dB). If the kick loses its punch, turn it left. | Small bites in two places are cleaner than one big bite on the master. |
| **4. Bass out of the way** | Bass bus: **Dynamically**, preset **DnB Reese Duck** | Open **Sidechain**, press **How to connect**, then **Clear space**. For a sub on its own track use **Light dip**. Stuck on the routing? **Rhythmically**, preset **Kick and snare gaps**, does a simpler version for a normal two-step beat. | Kick and sub at the same moment can add up to 6 dB. |
| **5. No bass in the reverb** | **Verbally**: press a room button. **Eventually**: press an echo button | Both cut the lows for you. On a send track, turn **Original sound** to 0 in Verbally and **Echo level** to 100 % in Eventually. | Keeps the low end clear. |

**Bass still weak when the kick hits?** They may be cancelling each other. On the bass, after Deeply: **Harmonically**, preset **Init**, then Full editor, Expert, **Bass lab**. Connect the kick (press **i** for the steps), play both, and press **Apply alignment** when the reading holds still.

**Check before you go on:** turn the whole mix down until its loudest part peaks near -6 dB on the Master.

## The master

Load these three on the Master, in this order. Nothing after Finally.

1. **Tonally.** Press one button at most, and only if you hear that problem. Then turn **Amount** down to about 40 %. Leave it on **Linear phase**.
2. **Widely.** Leave **Safe** on. It makes the lows mono. That is enough for most songs. Press **A bit wider** only if the song sounds narrow.
3. **Finally.** Turn **Input** until its light says **Good**. Then turn **Drive** up until the loudness says **Good**. Stop earlier if you hear damage.
   - **Listen** plays only what gets cut off. Clicks are fine. If you hear the tune, use less Drive.
   - **Hear it on** plays SoundCloud. It is never in the export.

## The export

1. FL Studio: WAV, 32-bit float, 44.1 kHz, dither off.
2. Drop it in **Readily** and press **Make versions**. Then press **SoundCloud: show this WAV** and upload that file. Press **Distributor: show this FLAC** and give that one to your distributor.

## If it is still not loud enough

Go back, do not push Drive further. Finally says so too: "Quiet, but already clipping". Try them in this order: less sub (1), more duck (4), a little more clipping on the drums (3), fewer sounds at once.

## Good to know

- Tonally's three buttons load a whole new EQ. If that switches off your low cut, Tonally says so. Press **Undo** and use a second Tonally.
- Linear phase matters on the master: a steep low cut after clipping raised the peaks by 3 to 4 dB with a normal EQ, and by 0.1 to 0.3 dB with a linear one. On single sounds the difference is small, so **Zero delay** is fine there.

[Back to all plug-ins](../README.md)

---

<img src="../pictures/vst-compatible.png" alt="VST Compatible" width="90">

VST is a registered trademark of Steinberg Media Technologies GmbH.
