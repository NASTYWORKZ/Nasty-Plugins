# NASTY Audio

Fifteen free VST® plug-ins and two free Windows apps for clean, loud mixes in FL Studio on Windows. They are made for jump-up and minimal drum and bass, but nothing limits them to it.

![The first page of all fifteen plug-ins and Readily](pictures/suite.png)

## Download

**[NASTY Audio Setup.exe](https://github.com/NASTYWORKZ/Nasty-Plugins/releases/download/2026.12.27/NASTY.Audio.Setup.exe)** installs all fifteen plug-ins and both apps, Readily and Accurately. It needs 64-bit Windows 10 or 11 and a music program that loads VST3 plug-ins. They are made for FL Studio and only tested there. The file is about 51 MB.

1. Save your song and close FL Studio.
2. Run the file. Windows may show a blue "Windows protected your PC" note, because the file has no paid signature. Click **More info**, then **Run anyway**.
3. Click **INSTALL** and say **Yes** when Windows asks.
4. Open FL Studio. If a plug-in is new to you: **Options > Manage plugins > Find installed plugins**. Readily and Accurately are in the Windows Start menu.

To remove it: Windows **Settings**, **Installed apps**. If Accurately runs inside your sound devices, open it first and choose **Settings > Remove from devices**.

Already use Accurately? The installer sees it and leaves your copy and its settings alone.

## What is in it

| Name | What it does | Where it goes |
|---|---|---|
| [Finally](#finally) | Makes the finished song loud, and shows when to stop | Last on the master |
| [Widely](#widely) | Stereo width that keeps working in mono | Synth, drum bus, or master before Finally |
| [Tonally](#tonally) | EQ, and taming of harsh or ringing sounds | Early on a track, or first on the master |
| [Dynamically](#dynamically) | Punch, compression, peak clipping and sidechain ducking | Single tracks, drum bus, bass bus |
| [Thickly](#thickly) | Makes thin sounds fuller | Bass, synth, drum bus |
| [Harmonically](#harmonically) | Makes bass easier to hear on small speakers | Bass or 808 |
| [Deeply](#deeply) | Puts a clean, steady sub under a bass | First on a bass track |
| [Vocally](#vocally) | Turns a bass into a talking womp, yoi or growl | Bass, early in the chain |
| [Viciously](#viciously) | Distortion, rough highs and hiss | Bass or breaks |
| [Destructively](#destructively) | Eight creative effects and a bitcrusher | Bass, drums, effects tracks |
| [Rhythmically](#rhythmically) | Cuts a rhythm into a held sound | Chords, pads, bass, loops |
| [Eventually](#eventually) | Delay | A track or a send |
| [Verbally](#verbally) | Reverb | Best on a send |
| [Machinery](#machinery) | Drum machine for samples, synth drums and breaks | Instrument, to a drum track |
| [Texturally](#texturally) | Sampler and texture maker | Instrument, to its own track |
| [Readily](#readily) | Turns one finished master into the files you upload | Windows app, after the export |
| [Accurately](#accurately) | EQ, mixer and voice effects for everything your PC plays | Windows app |

## From mix to upload

Loop the loudest part and leave **Gain match** on, so you hear the change and not the volume.

1. **Bass:** in Deeply, press **Solid sine** and play one note at a time until it says **Locked**.
2. **Everything that is not kick or bass:** in Tonally, load **Master Low Cut**. Turn **Low cut** right until you miss something, then back a little.
3. **Drum bus:** in Dynamically, load **DnB Drum Bus Clip 2dB**. Turn **Trim the peaks** until the line at the bottom says **Good**.
4. **Bass bus:** in Dynamically, load **DnB Reese Duck**, open **Sidechain**, connect the drums and press **Clear space**.
5. **Whole mix:** turn it down until its loudest part peaks near -6 dB.
6. **Master, in this order:** Tonally (one button at most, **Amount** near 40 %), Widely (leave **Safe** on), Finally (**Input** to Good, then **Drive** up until the loudness says Good).
7. **Export** from FL Studio: WAV, 32-bit float, 44.1 kHz, dither off.
8. **Readily:** drop the file in and press **Make versions**. Upload the WAV to SoundCloud and give the FLAC to your distributor.

[The full guide](guides/Mix-and-master.md) has the reasons, and what to try when it is still not loud enough.

## The same in every plug-in

- **Three short steps** tell you what to do, and one line tells you what is happening now. Finally has meters instead of the steps.
- **In and Out lights.** In every effect except Finally, In shows Too low, Good or Too hot, and Out shows Good or Too hot. They only show. They never change the sound. Instruments have no In light.
- **Input and Output knobs** sit beside those lights. Finally has its own order: Input, then Drive.
- **Gain match**, at the bottom right, keeps the volume the same so you judge the sound. It is on in new copies. The two instruments and Rhythmically do not have it, and a few Dynamically presets, such as **Clip to zero**, switch it off.
- **The i button** has short reminders: what to do, what to watch out for, where it goes.
- **Knobs click in round steps**, such as 1 dB or 5 %. Hold **Shift** to go in between. Double-click puts a knob back.
- **Simple, Advanced and Expert** show more controls each time and leave your sound alone. **Full editor** has the rest. Machinery has its own pages instead.

---

## Finally

![Finally, first page with Input, Drive and the loudness meter](pictures/finally.png)
![Finally, larger page with all master controls](pictures/finally-full.png)

Brings the finished mix up to loudness and shows when you have gone far enough.

- Start: loop the loudest part and turn **Input** to Good. Then turn **Drive** up until the loudness says Good (-7.5 to -4.5 LUFS). Stop earlier if you hear damage.
- **Listen** plays only what gets cut off. Clicks are fine. If you hear the tune, use less Drive.
- **Hear it on** plays the master the way SoundCloud, Spotify, mono or a phone speaker does. It is a close guide, about 0.15 s late, and never in the export.
- **Glue** holds the mix together and **Tone** makes it warmer or brighter. On the first page they are called **Bring together** and **Warm to bright**.
- The ceiling starts at -0.20 dB. Hard Clip holds it, so the limiter is optional and starts off.
- In the full editor, **Expert** can match your mix to a reference song and review the whole song. [More about Finally](guides/Finally.md)

## Widely

![Widely, first page with Safe on](pictures/widely.png)
![Widely, full editor with all five bands](pictures/widely-full.png)

Sets the stereo width in five bands and holds back sides that would vanish in mono.

- Start: leave **Safe** on, then press **A bit wider** or drag a band outwards in the picture.
- Safe makes the lows mono and limits the sides in every band. A finished song can come out a little narrower with it.
- The picture shows middle and sides over each other. A red outline means that band cancels in mono.
- **Make wide** adds sides to a mono sound. **Spread** makes new sides from the middle, and **Depth** adds a small room.
- For playing live, choose **Live split** in the full editor. It has almost no delay, but peaks can rise. [More about Widely](guides/Widely.md)

## Tonally

![Tonally, first page with three buttons and the Amount knob](pictures/tonally.png)
![Tonally, larger EQ page](pictures/tonally-full.png)
![Tonally Tame, showing what it turns down](pictures/tonally-tame.png)

An EQ that can also calm harsh and ringing sounds.

- Start: press **More weight**, **Less mud** or **More treble**, then turn **Amount** down if it is too much. On a master, try 40 %.
- The buttons load a whole new EQ. **Undo** brings yours back.
- Use the graphic EQ with 5 or 10 bands, or up to 24 bands of your own on the graph.
- **Tame** turns down ringing as it happens. Raise **Depth** slowly. **Hear removed** plays only what is cut. **EQ + Tame** runs both.
- New copies use **Linear phase**, which keeps low cuts from making peaks taller. It adds about 0.26 s of delay at 44.1 kHz, and FL Studio lines the tracks up. Use **Zero delay** to play live.

## Dynamically

![Dynamically, first page with three starting sounds](pictures/dynamically.png)
![Dynamically, larger page with compressor and clipper](pictures/dynamically-full.png)
![Dynamically Sidechain page, showing how far the bass drops at each hit](pictures/dynamically-sidechain.png)

Evens out levels, brings hits forward, trims peaks and makes room for the drums.

- Start: choose **Even out**, **Join the mix** or **Punch forward**, then turn **Catch more** left until it says 1 to 6 dB turned down.
- For drums, load **Snare clip / 2 dB** or **DnB Drum Bus Clip 2dB**. The knob **Trim the peaks** then appears. The line at the bottom says Good at 1 to 3 dB.
- **Sidechain** makes the bass dip for the drums. Press **How to connect**, then **Light dip**, **Clear space** or **Full gap**. It finds kick and snare by itself, so one send is enough.
- The compressor has seven styles: Clean, VCA, FET, Optical, Bus glue, Doom and OTT.
- For the whole mix, use Finally instead. [More about Dynamically](guides/Dynamically.md)

## Thickly

![Thickly, first page with three starting sounds](pictures/thickly.png)
![Thickly, larger page with all stages](pictures/thickly-full.png)

Makes a thin bass, synth or drum bus fuller.

- Start with **A little body**, **Firm and punchy** or **Big and dense**.
- Turn **Body** up too far on purpose, then lower **Effect blend** until the punch comes back.
- **Rough edge**, in Advanced, adds bite. Keep **Stereo spread** low on bass.
- **Saturation**, in Expert of the full editor, gives low, mid and high their own type of distortion.
- Keep it off the master. [More about Thickly](guides/Thickly.md)

## Harmonically

![Harmonically, first page with three starting sounds](pictures/harmonically.png)
![Harmonically, larger page with the bass and the added tones](pictures/harmonically-full.png)

Adds higher tones to a bass so you can still hear it on a phone or laptop.

- Start with **Small speaker lift** and set **Added bass sound**. If it buzzes, turn **Brightness** down.
- **Hear added tones** plays only what was added. Press **Back to full sound** when you are done.
- **Octave warmth** and **Higher bite**, in Expert, set the balance between warm and edgy.
- **Bass lab**, in Expert of the full editor, compares the bass with your kick. Connect the kick first: the **i** button shows how. If they cancel each other, **Apply alignment** can delay or flip the bass to fix it.
- For a clean sub on every note, use Deeply.

## Deeply

![Deeply, first page with the note it hears](pictures/deeply.png)
![Deeply, larger page with all sub controls](pictures/deeply-full.png)

Follows the notes of your bass, removes its old lows and plays a clean sub instead.

- Start: press **Solid sine**, or **Warm sub** for small speakers. Play one note at a time until it says **Locked**.
- Set **Sub level** with the kick playing. Raise **Cut below** if you still hear the old lows.
- **Kick duck** dips the sub when the kick hits. The **i** button explains how to connect the kick.
- **Follow** can take the notes from MIDI instead of the sound. Chords confuse it when it listens.
- Turn off the sub in your synth first. Two subs fight each other.

## Vocally

![Vocally, first page with Say yoi, Womp and Growl](pictures/vocally.png)
![Vocally, Expert page with the word menu and voice controls](pictures/vocally-full.png)

Makes any bass talk, even a plain sub.

- Start with **Say yoi**, **Womp** or **Growl**. The full editor has eight words, from Yoi and Wow to one you draw yourself.
- **Word length**: short for stabs, long for held notes.
- **Rebuild**: high swaps the top of the bass for a new tone, low keeps your own.
- **Mouth** and **Movement**, in Advanced, change how the word sounds.
- Comes with 34 presets. Play one note at a time.

## Viciously

![Viciously, first page with three starting sounds](pictures/viciously.png)
![Viciously, larger page with drive, erosion and hiss](pictures/viciously-full.png)

Makes bass and breaks dirty while the low bass stays clean.

- Start with **Warm it up**, **Tear it up** or **Add hiss**, then turn **Drive**.
- Seven types of distortion: Tape, Tube, Clip, Fold, Rectify, Fuzz and Crush.
- **Erode** roughens the highs. **Hiss** lays noise on top and stops when the sound stops.
- **Keep sub clean**, in Expert of the full editor, leaves the bass below that point alone. It starts at 90 Hz.

## Destructively

![Destructively, first page with three starting sounds](pictures/destructively.png)
![Destructively, Expert page with the two modulation patterns and band protection](pictures/destructively-full.png)

Bends a sound into something new, for bass movement, drums and transitions.

- Start with **Rounded grit**, **Steel ring** or **Sampler dust** and set **Effect blend**. On drums, under 20 % is often enough.
- Eight engines: Metallic, Alien, Destroy, Scatter, Hollow, Stretch, Dub and Freeze. Try the preset **Reese Collider** for metallic movement.
- **Clean bass**, in Advanced, keeps the low end solid.
- **Chain + XY**, in the full editor, runs the engines one after another and records your movements.
- It can get loud quickly, so turn your speakers down first. [More about Destructively](guides/Destructively.md)

## Rhythmically

![Rhythmically, first page with the steps](pictures/rhythmically.png)
![Rhythmically, larger page with the bands](pictures/rhythmically-full.png)

Cuts gaps and movement into a long sound, in time with the song.

- Start: play a steady sound with FL Studio running. Choose **Offbeat bounce**, **Fast chops** or **Slow pulse**.
- **Rhythm strength** sets how quiet the gaps get, and **Repeat speed** how fast it moves. If you hear clicks, turn up **Soft edges**.
- Drag the steps to draw your own rhythm.
- No sidechain? The preset **Kick and snare gaps** makes room for a normal two-step beat with nothing to connect.
- Low, body and high have their own steps. Filter, pitch, pan and timing can move too. [More about Rhythmically](guides/Rhythmically.md)

## Eventually

![Eventually, first page with three echoes](pictures/eventually.png)
![Eventually, larger page with the delay controls](pictures/eventually-full.png)

A delay with normal echoes, reversed and pitched echoes, and small bright spaces for drums.

- Start with **Quick bounce**, **On the beat** or **Side to side**. They keep the bass out of the echoes.
- Set **Repeat timing**, **More repeats** and **Echo level**. On a send track, Echo level goes to 100 %.
- The full editor has three modes: **Echo**, **Crystal** and **Space**.
- **Ducking**, in Expert, makes the echoes wait for gaps.
- **Taps & MIDI**, in the full editor, sets up to four single repeats, or lets MIDI notes throw the echo. [More about Eventually](guides/Eventually.md)

## Verbally

![Verbally, first page with three rooms](pictures/verbally.png)
![Verbally, larger page with the decay picture](pictures/verbally-full.png)

A reverb with 18 room types, from small rooms to long, moving halls.

- Start with **Close room**, **Smooth plate** or **Big hall**. They keep the lowest lows out of the reverb.
- Set **Tail length** so the reverb fades before the next hit. Bring **Reverb level** up until you hear it, then back a little.
- On a send track, turn **Original sound** to 0.
- For a recording of a real space, press **Load a real room**. Then **Load IR** opens your own file and **Online IR** lets you browse.
- **Freeze** holds the tail. **Bass Mono**, in Expert of the full editor, keeps its lows in the middle.

## Machinery

![Machinery, Cards page with ten drum lanes](pictures/machinery.png)
![Machinery, larger page with a lane open for editing](pictures/machinery-full.png)
![Machinery Sequencer page with a pattern on the grid](pictures/machinery-sequencer.png)
![Machinery Synth page with twelve drum pads](pictures/machinery-synth.png)

A drum machine that sorts your samples, makes its own drums, plays patterns and cuts up breaks.

- Start: press **Load Folder** to sort your samples onto ten lanes, or open **Kits** and choose a kit. The synth kits need no samples.
- Pick a groove and press play in FL Studio. There are 312 original patterns in nine genres. **Drag MIDI** puts one in your project.
- **Sequencer** lets you draw your own pattern. **Synth** makes drum sounds, alone or layered with a sample.
- **Loops** plays up to eight breaks in time with the song. **Swap snares** plays your own snare in place of the ones in the break.
- **Outputs > Split all lanes** gives every lane its own output. Kits point to your sample files, so do not move those. [More about Machinery](guides/Machinery.md)

## Texturally

![Texturally, first page with a sound loaded](pictures/texturally.png)
![Texturally, larger page with the four sources](pictures/texturally-full.png)

Plays any sound as an instrument, or stretches it into a texture.

- Start: drop a sound on the window. Click **Mode: Texture** or **Mode: Sampler** to switch.
- In Texture, try **Pluck**, **Soft pad** or **Slow swell** and hold a key.
- In Sampler, choose **Play once**, **Hold to play** or **Backwards**. **Detect**, in the full editor, finds the pitch so it plays in tune.
- Up to four sources read different places in the sound, each as Granular, Additive or Spectral.
- **Mono bass** keeps everything below 120 Hz in the middle.
- It plays your files from where they are, so do not move them.

## Readily

![Readily, after making four versions of a master](pictures/readily.png)
![Readily Hear it on page, playing a song as SoundCloud would](pictures/readily-hear.png)

A Windows app that turns one finished master into the files you hand out. It adds no limiting and no clipping.

- Start: drop in a WAV, AIFF or FLAC and press **Make versions**. Your master stays as it is.
- It makes a 24-bit WAV, a 16-bit WAV, a FLAC and a 320 kbps MP3, all peaking at -0.20 dB before MP3 encoding, and checks each one.
- **SoundCloud: show this WAV** and **Distributor: show this FLAC** open the folder with the right file selected.
- **Hear it on** plays the song as SoundCloud, Spotify, mono or a phone speaker would, and lists the moments that change most. It is a guide, and nothing leaves your PC.
- It warns about problems, such as an end that may be cut off. [More about Readily](guides/Readily.md)

## Accurately

![Accurately](pictures/accurately.png)

A system-wide EQ, mixer and voice effects for Windows 10 and 11. It works on every app at once, games, browsers and Discord included.

1. Open **Accurately** from the Windows Start menu, after running the installer above. To use it without installing, there is a [portable zip](https://github.com/NASTYWORKZ/Nasty-Plugins/releases/download/2026.12.27/Accurately-portable-Windows-x64.zip): unzip it anywhere and run **Accurately.exe**. The portable one keeps its settings in the `Accurately Data` folder next to it.
2. On first launch it offers to run inside your devices (headphones, speakers and mic). Choose **Install** and accept the Windows admin prompt. Sound drops out for a few seconds while Windows audio restarts.
3. Pick a preset on an output's strip. **EDIT** opens the EQ; you can import Equalizer APO and AutoEQ presets there.
4. On the mic strip, **VOICE FX** adds effects that every app hears.

![Accurately EQ](pictures/accurately-eq.png)

**The EQ page** (EQ at the top, or EDIT on a strip) edits one output at a time. **Parametric** gives you bands you drag on the graph (scroll to change a band's width, double-click to add one), with matching faders below; **Graphic 10-band** is a classic fixed-band EQ. **Preamp** with **AUTO** keeps the boosted bands from clipping, and **Level Match** keeps the volume the same when you switch the EQ on and off, so you hear the change in tone rather than in loudness.

- **DEFAULT** makes that output the one Windows plays to. **MIRROR** plays the same sound on another output too, with that output's own EQ.
- A strip's light is green when it is working. **NOT INSTALLED** (red): click it to install into that device. **NOT ACTIVE** (amber): hover it for what to try.
- It sits in the tray and starts with Windows if you turn that on in Settings. If it is closed by a crash (for example a graphics driver reset) it starts itself again.
- To undo everything: **Settings > Remove from devices** puts your devices back exactly as they were. Do this first, then uninstall NASTY Audio in Windows **Settings**, **Installed apps** (or delete the portable folder).
- Something wrong? **Settings > Save diagnostics report** puts `Accurately report.txt` on your desktop.

## Help

Something wrong or not clear? Write it in [Issues](https://github.com/NASTYWORKZ/Nasty-Plugins/issues): which plug-in, what you did and what happened. If the installer had a problem, its log is `%TEMP%\NASTY Audio Setup.log`. Look through it first, because it can contain your Windows user name.

## Licence

Free to use, also for music you sell. What you make with it is yours. Please share the link to this page and not the files. The full text is in [LICENSE.txt](LICENSE.txt).

Parts made by others and their licences are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). The plug-ins are built with JUCE. The windows use Nasty Sans, adapted from [Inter](https://github.com/rsms/inter) under the SIL Open Font License.

FL Studio, SoundCloud, Spotify, Discord, Windows and other names belong to their owners. NASTY Audio is not connected to them.

---

<img src="pictures/vst-compatible.png" alt="VST Compatible" width="90">

VST is a registered trademark of Steinberg Media Technologies GmbH.
