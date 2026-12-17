<p align="center"><img src="media/ozma-readme-banner-2560x800.jpg" alt="OZMA, a pocket groovebox for TrimUI Brick, running on the device" width="100%"></p>

<div align="center">

**OZMA is a groovebox for handheld consoles.**
Write, jam and mix full songs on a handheld: no computer, no cables.

[![Download on itch.io](https://img.shields.io/badge/download-itch.io-fa5c5c?style=for-the-badge&logo=itchdotio&logoColor=white)](https://orumet.itch.io/ozma)
[![Latest release](https://img.shields.io/github/v/release/Manticorees/OZMA?include_prereleases&style=for-the-badge&label=release&color=e8a33d)](https://github.com/Manticorees/OZMA/releases)
[![Discord](https://img.shields.io/badge/discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/uX7gvn2Ary)
[![Manual](https://img.shields.io/badge/manual-read-f2e6cf?style=for-the-badge)](https://orumet.com/manual)

<img src="media/screenshots/live.png" alt="OZMA LIVE screen playing the DEEP FIELD demo" width="720">

</div>

> **[OZMA 0.9.7 is out](https://github.com/Manticorees/OZMA/releases/tag/v0.9.7).** Build a kit of eight drums on one track with DRUM RACK, design your own sounds with DRUM SYNTH and play them live in DRUM JAM. Six new lessons walk you through it. This update is free.

## Features

- **8 tracks and a step sequencer.** STEP and LOOP tracks, a LIVE and SONG grid of clips, trig conditions,
  probability, micro timing, retrigs, slides, parameter and sound locks.
- **Instruments built in.** ATLAS, KEPLER, ORBIT, CLUSTER and LUNA synths, a SAMPLER with slices, warp and
  TO SAMPLER chops, MORPH (any sound becomes a playable instrument, also as a MORPH LOOP), and MIDI OUT.
- **MAKE LOOP.** X on a playing clip: everything you hear becomes one loop on the next bar, the music never stops.
- **Mix on the device.** An EFFECTS route map with two groups, delay, reverb, MOD FX, DUCK MATTER sidechain pumping,
  master OTT, EQ, DJ filter and limiter; SCENES, PERFORM and QUICK MIX.
- **Play it live.** JAM plays the notes of a scale from the buttons; MOTION adds automation lanes to your clips.
- **BOUNCE.** Print a row to audio and keep playing it as a LOOP clip.
- **Two USB ports, two jobs.** Top port: plug in a MIDI keyboard, or a groovebox like the Elektron Tonverk and send
  it OZMA's sound and tempo over one cable. Bottom USB-C: the Brick becomes a sound card + MIDI port for your
  computer or iPad, no driver needed.
- **Update over Wi-Fi.** PROJECT > UPDATE checks, downloads and installs new versions on the Brick. Every download
  is signed and checked first, and your songs stay.
- **Learn it inside OZMA.** Open MENU > LESSONS for 42 hands-on lessons, including six on drums.
- **Demos and sounds.** Explore the built-in songs and use the sounds from OZMA PACK in your own music.

<table>
<tr>
<td><img src="media/screenshots/clip.png" alt="CLIP: step editor with note, velocity, probability and micro timing"></td>
<td><img src="media/screenshots/sampler.png" alt="SAMPLER instrument with a kick from OZMA KIT"></td>
</tr>
<tr>
<td align="center"><b>CLIP</b>: steps, trigs and locks</td>
<td align="center"><b>SAMPLER</b>: slices, chops, warp</td>
</tr>
<tr>
<td><img src="media/screenshots/song.png" alt="SONG arrangement screen"></td>
<td><img src="media/screenshots/mixer.png" alt="MIXER screen"></td>
</tr>
<tr>
<td align="center"><b>SONG</b>: arrange your clips</td>
<td align="center"><b>MIXER</b>: levels, sends, master OTT</td>
</tr>
<tr>
<td><img src="media/screenshots/effects.png" alt="EFFECTS: chorus, delay and reverb"></td>
<td><img src="media/screenshots/motion.png" alt="MOTION automation lanes with recipes"></td>
</tr>
<tr>
<td align="center"><b>EFFECTS</b>: chorus, delay, reverb</td>
<td align="center"><b>MOTION</b>: automation lanes</td>
</tr>
</table>

<sub>Screenshots from OZMA 0.8-beta.1 (1024×768, the Brick's screen).</sub>

## Quick start

| System | Installation |
|---|---|
| spruce | Use the standard Brick download |
| Stock TrimUI OS, CrossMix | Experimental: please tell us how it works |
| Knulli | Use the separate [Knulli](#knulli) download |
| NextUI / MinUI | Experimental: OZMA shows up in Tools |
| muOS | Open `OZMA-0.9.7-muos.muxapp` in Archive Manager from ARCHIVE |
| ROCKNIX, AmberELEC, ArkOS, dArkOS and other Ports systems | Unzip `OZMA-0.9.7-ports.zip` into the ports folder |
| sndStation | Install and update OZMA through sndStation |

For spruce, stock TrimUI OS, CrossMix, NextUI and MinUI

1. Download `OZMA-0.9.7.zip` from [itch.io](https://orumet.itch.io/ozma) or [Releases](https://github.com/Manticorees/OZMA/releases).
2. Turn the Brick off and put its SD card in your computer.
3. Unzip the file into the **root** of the card and allow it to merge folders.
   You get `App/OZMA` (the app and your data) and `Apps/OZMA` (the menu entry for the stock OS).
4. Put the card back, turn the Brick on and open **OZMA** from the Apps menu.
5. Press **MENU** for HELP, then RIGHT for **DEMOS** to hear what it can do.

The full guide is the [OZMA manual](https://orumet.com/manual): every screen, every button, every setting.

## Knulli

For a Brick running Knulli, download `OZMA-0.9.7-knulli.zip` and follow README-KNULLI.txt.

1. Turn the Brick off and put its SD card in your computer (or connect the Brick by USB in MTP mode).
2. Open the SHARE drive (the one with the `roms` folder) and copy **both** folders from the zip onto it, merging
   folders: `OZMA/` (the app and your songs, next to `roms`) and `roms/ports/OZMA.sh`.
3. Start the Brick and open **Ports > OZMA**. If it is missing: START > Game settings > Update gamelists.

Your songs are in `OZMA/data/` on the SHARE drive. Coming from the 0.9 Knulli build (`roms/ports/.data/OZMA`): copy
the new zip the same way; on its first start OZMA copies your songs, samples and settings over and leaves the old
folder as it was. From 0.9.6 you can also use **PROJECT > UPDATE** on Knulli.

## Your files

Everything lives in `App/OZMA/data` on the SD card, shared by spruce and the stock OS.

| Folder | What's in it |
|---|---|
| `data/Songs` | Your songs (`.ozm`). Back this up now and then. |
| `data/Samples` | Your samples: **WAV only**, subfolders welcome. OZMA only looks here. |
| `data/Samples/OZMA KIT` | OZMA's own drums and FX, free to use in your music (not as a sample pack). |
| `data/Demos` | The demo songs. If you change one, SAVE writes your version to `Songs`. |

## Updating

From 0.9.6, turn on Wi-Fi and open **PROJECT > UPDATE**. Choose CHECK, DOWNLOAD, then hold A on INSTALL.
On MinUI, install by hand. On sndStation, use its own updater.

If you are offline, use the matching package above and merge folders. Back up your data first.
For muOS, reinstall the 0.9.7 package through Archive Manager to add the separate folder for user samples.

**Check a download (optional):** each release has `OZMA-<version>.zip.sha256`.
Windows: `certutil -hashfile OZMA-0.9.7.zip SHA256` · macOS / Linux: `shasum -a 256 OZMA-0.9.7.zip`.
The result must match the `.sha256` file.

## Help and bug reports

- **Something broke?** Post in `#bugs` on [Discord](https://discord.gg/uX7gvn2Ary), one bug per post, with
  the OZMA version (`App/OZMA/VERSION.txt`), your Brick OS, what happened, and the files
  `App/OZMA/log.txt` and `App/OZMA/studio.log` (quit OZMA first, then take the SD card out).
- **Wi-Fi sync or file sharing stopped?** OZMA pauses them while it runs ("studio mode") and brings them back
  when you quit. After a crash, open and quit OZMA once more, or restart the Brick.
- See the [troubleshooting section](https://orumet.com/manual) of the manual for more.

## License

OZMA is free, closed-source software. You may download and use the released builds, and use OZMA KIT sounds in
your music, also commercially. You may not redistribute, modify or reverse-engineer OZMA. The full terms are in
`LICENSE.txt` inside the zip; open-source parts and fonts are listed in `THIRD_PARTY_NOTICES.txt`. The USB drivers in
`usb/` are Linux kernel modules under GPL-2.0; their source is `OZMA-<version>-usb-gpl-source.zip` on each release.

This repository holds releases and documentation only. OZMA's source code is not published.
