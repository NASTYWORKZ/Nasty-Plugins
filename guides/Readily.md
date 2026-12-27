# Readily

![After making four versions of a master](../pictures/readily.png)

![The Hear it on page](../pictures/readily-hear.png)

Turns one finished master into the files you hand out. Every version is the master itself, turned up or down by one
fixed amount and converted. There is no limiter and no clipping.

| Version | File | Peak | Ticked |
|---|---|---|---|
| Main | WAV 24-bit, same rate as the song | -0.20 dBFS | yes |
| Download 16-bit | WAV 16-bit 44.1 kHz, TPDF dither | -0.20 dBFS | yes |
| FLAC | FLAC 16-bit 44.1 kHz, the same samples as Download 16-bit | -0.20 dBFS | yes |
| MP3 | 320 kbps, 44.1 or 48 kHz, always two channels | -0.20 dBFS going into the encoder | yes |
| Minus 1 dB | WAV 24-bit, same rate as the song | -1.00 dBFS | no, only if a label or store asks for it |

Peaks are normal sample peaks. Everything goes out at -0.20 so cheap phone converters do not distort. A very loud
master can go several dB over 0 when a site or MP3 player converts it: *Hear it on* shows how far. Lower the number if you
hear crackle.

Export 32-bit float WAV from FL Studio, drop it on the window, tick versions, press **Make versions**. Files go to
`<song> - Versions` beside the song and are read back and measured before they get their final name. Nothing is ever
overwritten. Vinyl needs its own master, so it is not made here.

The FLAC is the one for your distributor. It is mono when the song is mono. Every sample is compared with what was meant before
the file gets its name.

The MP3 is for sending to people, never for a distributor. It uses the encoder built into Windows and gets the gain that puts the peak going into it at
-0.20, after any sample-rate change. The finished MP3 is decoded to check its length and level. Its
peaks can land above 0, which is normal. MP3s start a few hundredths of a second late and run slightly longer than
the master: use a WAV for loops, gapless albums or anything that must line up with a grid.

An MP3 is not accepted as a master. Nothing is made from a damaged file, one that holds less audio than its header says, or
one that is completely silent. The other songs still finish. A song of 30 seconds or more that is still loud in its last 5 ms
gets a warning that its end may be cut off. That check can miss a cut that falls between two notes.

When the versions are made, **SoundCloud: show this WAV** and **Distributor: show this FLAC** open the folder with that new file selected.

## Hear it on

The second step at the top of the window plays the song the way people will get it. It starts by itself when you open it, runs in the
background and can be cancelled. Nothing is written to disk and nothing leaves this PC.

| Choice | What it does | How close |
|---|---|---|
| SoundCloud | real AAC-LC at 160 kbps, the stream its site played on 24 Dec 2026 | Close guide. SoundCloud doesn't say which encoder it uses. |
| SoundCloud, weak connection | real AAC-LC at 96 kbps, its second listed stream | Close guide. When the site switches to it isn't known. |
| Spotify app, about 96, 160 or 320 kbps | real Vorbis | Close guide. Spotify doesn't name the codec; Vorbis is widely reported. |
| Spotify web player, 128 or 256 kbps | real AAC-LC | Close guide, encoder not named. Spotify's lossless stream isn't here: it changes nothing. |
| MP3 uploaded by mistake | a real 320 kbps MP3, then AAC 160 on top | Close guide |
| Mono | left and right added together | Exact |
| Phone speaker | nothing below about 400 Hz or above 12 kHz, in mono | Rough guide: a generic small speaker, not a real phone |

- **Original / Compressed / What got lost.** The first two play equally loud: the louder one is turned down. *What got lost* is the
  original minus the compressed sound, at its real level, so it is often quiet.
- **Spotify's volume** turns loud songs down to -14 LUFS, its default. It never turns a song up here.
- **Most changed moments** are the five places at most where the change rises furthest above what the music covers, compared with the
  rest of the same song. It is a simple model of hearing. It is not a grade, it can't compare two songs, and nobody has checked it
  against a panel of listeners. An empty list means that no moment stands out, not that nothing changed.
- **Mono** also says how much quieter the song gets, or that nothing is left because one channel looks upside down.
- **Peak** is what comes out of the decoder, before any player cuts it off. Whether that is heard depends on the player and sound card.
  Readily plays these peaks as they are, so Windows or your sound card may cut or duck them here too.
- The song is checked with its peak where the Main version has it (step 1), so you hear what you will upload.
- Everything is encoded at 44.1 kHz. That the services do the same is an assumption. No file downloaded from them was compared.
- It works at 44.1, 48, 88.2, 96, 176.4 and 192 kHz. Any other file only plays as it is. AAC and MP3 need Windows' Media Feature Pack on "N" editions.

## Command line

    Readily.exe --convert <file> [--out <folder>] [--only main,download,flac,mp3,minus1]
    Readily.exe --hear <file> [--on soundcloud,soundcloud-weak,spotify-low,spotify-normal,spotify-high,spotify-web,spotify-web-premium,mp3,mono,phone]

`--hear` prints the peaks and the most changed moments (neither for `phone`, a rough guide) and writes no file. `spotify-low`, `-normal` and `-high` are 96, 160 and 320 kbps.
Without `--on` it checks SoundCloud.

Exit code 0: all made and checked. 1: something failed. 2: wrong command. Without `--only` it makes the four
ticked above. It uses the standard peaks, not the window's. It is a window program, so `cmd` and PowerShell only wait for it with `start /wait` or `Start-Process -Wait`.

[Back to all plug-ins](../README.md)

---

<img src="../pictures/vst-compatible.png" alt="VST Compatible" width="90">

VST is a registered trademark of Steinberg Media Technologies GmbH.
