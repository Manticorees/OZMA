# Changelog

All public OZMA releases are listed here, newest first.
Each release is on the [OZMA page on itch.io](https://orumet.itch.io/ozma) and on the [Releases](https://github.com/Manticorees/OZMA/releases)
page here, as `OZMA-<version>.zip` with its `.sha256`
(the 0.9.7 Knulli download is `OZMA-0.9.7-knulli.zip`).

## 0.9.7 (2026-12-17): drums. DRUM RACK, DRUM SYNTH, a beat maker, DRUM JAM, six drum lessons, HOLIDAY wallpaper

- **DRUM RACK, a kit of 8 drums on one track.** INSTR > TYPE > DRUM RACK. Each drum is a WAV or a DRUM SYNTH;
  KIT LOAD (your kits, * FIRST KIT, six synth kits), NEW KIT by style, KIT SAVE, KIT TUNE / DECAY / FX, MATCH LEVEL.
- **DRUM SYNTH, OZMA's own drum engine:** 16 models from KICK to FM PERC, its own hangar bay, 24 ready sounds,
  PRINT DRUM turns a synth drum into a sample. Every value works with step locks and MOTION.
- **Write beats:** the drum CLIP shows 8 lanes; hold A + d-pad for louder, softer, earlier, later; FLAM and 2-4 hits
  per step, chance, conditions, SWING and FEEL per drum, CHOKE, PUNCH. MAKE A BEAT by style, VARY, DRUM FILL.
- **Play drums:** DRUM JAM (R1+Y on a rack), hold FN1 for the fill, KICK ON on PERFORM keeps the kick pounding,
  QUICK MIX opens a rack's drums, CHOP a break into a BREAK KIT.
- **Six new drum lessons** in MENU > LESSONS > DEEPER (42 lessons now). **HOLIDAY wallpaper**, the new idle screen.
- **Steadier on every console:** the CPU no longer slows down under a playing song on Knulli (other consoles than
  the Brick), ROCKNIX, Batocera, AmberELEC and stock Anbernic / Miyoo; muOS set to Performance.
- Mic in headphones no longer records the music leaking into the jack; USB IN says why it cannot record; consoles
  without a MENU key reach every action; MIDI mutes silence MIDI OUT; safer autosave, ROLLBACK, demos, lesson
  bounces and MIDI maps.
- UPDATE from 0.9.6 over Wi-Fi on every system OZMA knows (MinUI: by hand). Every 0.9.6 song opens and sounds as
  before. Your songs, samples and settings stay.

`OZMA-0.9.7.zip` sha256: `b77d2ffa772d59cc4210c3eaf7cde04e668a8811368a1658077ca71fa7c342ea`
`OZMA-0.9.7-usb-gpl-source.zip` sha256: `e7e295430ff1c952a5eada2164d366dc481073e85387b6f8813e34a202976da5`
`OZMA-0.9.7-knulli.zip` sha256: `e7f703433cf6404359b23abcf5d5b824f7aafddbaa71a5a15173eab53a6496f7`
`OZMA-0.9.7-muos.muxapp` sha256: `c495d83db535f06b4d120001ae950fc95816db1c4748baca1e479ec76275d1ed`
`OZMA-0.9.7-ports.zip` sha256: `d0eb4b868a4fa3461028456e950c355c88a71828efaf87761da63c35574c9182`

## 0.9.6 (2026-12-04): BEATBOX, OZMA PACK, three new demos, copy and paste everywhere, pitch bend, Wi-Fi update everywhere

- **BEATBOX, a new instrument.** INSTR > TYPE > BEATBOX: record a mouth beat with the mic, KEEP it, and the dials
  (BOOM, CRACK, FIZZ, BONK, CONTOUR, MATTER) turn it into drums. IS / LIKE IT name the hits, up to 4 layers,
  TO CLIP, CHOPS TO SAMPLER, HIT TO SAMPLER.
- **OZMA PACK**, a sample pack made for OZMA, and three new demos made only from it and TITAN: STATIC PULSE,
  SOFT MACHINE, SLOW TAPE (they replace DEEP FIELD, REDSHIFT, ION DRIVE in a fresh install; an update deletes no demo).
- **Copy and paste everywhere:** MOTION lanes, SONG > ROW > PASTE SAME CLIPS, ARRANGE parts, MIXER / EFFECTS / MODS,
  QUICK MIX > COPY B TO A; CLIP and LIST share one clipboard; R1+A on CLIP merges.
- **MIDI keyboards:** pitch bend and mod wheel with no setup (TITAN too, and out on MIDI OUT tracks); two-port
  controllers such as Launchpad Mini MK3 play; drum pads 36-51 play CHOP slices.
- **LATENCY** AUTO (the old SAFE), LOW, 10 / 20 / 40 / 80 MS. **AUTOSTART** on NextUI, MinUI, Knulli (off by default).
- **UPDATE** installs over Wi-Fi on every system OZMA knows (MinUI: off). On systems other than spruce and the stock
  TrimUI OS, install 0.9.6 by hand once.
- Fixes: CHOP slice order and 0.9.5 chopped songs, WARP BEATS CPU on 88.2/96 kHz, REC ARM in noisy rooms, CPU meters
  0-100 % (GAPS), Knulli clicks / USB / mic, muOS buttons, POWER hold on NextUI / MinUI / Anbernic stock.
- Every 0.9.5 song opens. Your songs, samples and settings stay.

`OZMA-0.9.6.zip` sha256: `d131b49ac375b6a733fda57acb42f27fbf8b1d426f4a92202c3749577ca290f7`
`OZMA-0.9.6-usb-gpl-source.zip` sha256: `4cef5eae87e6b559fc85458bb4e5342b7541244f56c81db7f47acbd9dbe5a887`
`OZMA-0.9.6-knulli.zip` sha256: `533fbf5a44ebdfcdeb08b027f1b4f7b3577a9ef571e2299b98acb0a0d65e1e66`
`OZMA-0.9.6-muos.muxapp` sha256: `2ce40e3b56d49275b255c12b89fd0e6f49ba48d85d47b1d472ee5ebaa5a681d9`
`OZMA-0.9.6-ports.zip` sha256: `8d69bbb965e6be430991e3a44edc52e08262361c6e6feb209c41781a2fce4eeb`

## 0.9.5 (2026-11-25): TITAN bass synth, ARP, MIDI MAP, one MENU for everything

- **TITAN, a new bass synth.** INSTR > TYPE > TITAN: 300 factory sounds on 8 shelves, four dials (TONE, TIME, MOVE,
  DIRT), NEW SOUND / NUDGE, DEEP with 15 more dials, SAVE to Instruments/TITAN/MY. Works with step locks, MOTION and
  MIDI MAP. About 15 % of one core per TITAN on the Brick.
- **ARP** on CLIP: the track's arpeggiator, also for the JAM keys and a MIDI keyboard; ARP TO NOTES.
- **One MENU:** ACTIONS, LESSONS, KEYS, JAM, SYSTEM. Hold MENU then START (or SELECT + START) to save and quit.
  CONTROLS (TEACH PAD, REMAP, KEEP? 10) and STATUS in MENU > SYSTEM.
- **MIDI MAP**, one JAM REC recorder with MOTION lanes, chord step input, MIDI OUT PORT / SEND NOW / CC slots.
- **LIVE** ROW column, PICK and GO; **RADAR** extra sample folders and TRASH; per-lane MOTION fields; one letter grid
  for names; TAP TEMPO; idle screen (PROJECT > WALLPAPER); power-cut-safe SAVE.
- **Changed on purpose:** step-command effect amounts glide (demos sound slightly different); WARP BEATS uses DEGRADE,
  BITS and START..LENGTH; MENU acts on release, R1+A merges a block, L2 held repeats slowly, MOTION is now ANIMATION.
- **UPDATE** installs over Wi-Fi only on the Brick with spruce or the stock TrimUI OS; elsewhere it only tells you.
- Every 0.9.2 song opens. Your songs, samples and settings stay.

`OZMA-0.9.5.zip` sha256: `ae3faa1bdd4e723632fde7b12ef60ada32e84ec4e56cc90fa6da7de8d4d50dc8`
`OZMA-0.9.5-usb-gpl-source.zip` sha256: `9e4907f7aa29227fed85628903f346ff01a5e15761f14f79f3e30a4f26fdfc7a`
`OZMA-0.9.5-knulli.zip` sha256: `8844c8c999ea0b1d4292de33d3b773fd1e1a019677a477a31fe7826358788d41`
`OZMA-0.9.5-muos.muxapp` sha256: `1b27e98d7e9360e25ee53a5024d3aecdd68e38ee77675b536c37805c574274e4`
`OZMA-0.9.5-ports.zip` sha256: `7a58637ce0d5de5a24a811d5d259ad0d2a8118c3deaae9b95355eb5e1b70bc1c`

## 0.9.1 (2026-11-13): the Wi-Fi update says what is wrong, USB audio with an iPad, steadier MIDI clock

- **Wi-Fi UPDATE says what is really wrong.** On some systems UPDATE said "SECURE CONNECTION FAILED (CLOCK WRONG?)"
  when the real problem was a missing list of trusted certificates. OZMA now brings its own list and its own
  downloader, and names the real reason when a secure connection fails. If 0.9 showed you that message, install
  0.9.1 by hand once (unzip over the old one, merge folders).
- **USB audio with an iPad.** On the bottom USB-C port the Brick now shows up on an iPad as a sound input and output
  (USB AUDIO = OUT or IN). An iPhone with USB-C should work the same way; we have not tested it yet. With a computer
  it is the same USB device as in 0.9.
- **MIDI clock:** OZMA follows clock and Start / Stop from one port only, so a second clock source no longer doubles
  the tempo, and it never sends its clock back to the port it follows. A computer plugged into the bottom USB-C port
  mid-song now gets Start and the song position.
- **Starts, or says why.** OZMA starts even when the SD card was mounted read-only. If it cannot start at all, it
  shows the reason on the screen and in `App/OZMA/START_FAILED.txt`.
- **NextUI / MinUI (experimental):** OZMA now shows up in Tools.
- **Knulli (experimental):** `OZMA-0.9.1-knulli-experimental.zip`, installed by hand, with a new layout that macOS
  does not hide (`OZMA/` next to `roms`); songs from the 0.9 Knulli build are copied over on the first start.
- **Other handhelds (experimental, not tested, not supported):** entries in `App/OZMA/other-devices/` and `Tools/`.
  On a pad OZMA does not know, it asks you to press each button once.
- **Sound:** the same as 0.9, bit for bit.

`OZMA-0.9.1.zip` sha256: `e4ac5089f79fadd5dc081209ef2b341b8179ddaaa6ead3acdc9bc9556ac1b1f7`
`OZMA-0.9.1-usb-gpl-source.zip` sha256: `300e7a1b41b446e0bbd92693aab9fabc065891036b9d68551ab2763e477f1662`
`OZMA-0.9.1-knulli-experimental.zip` sha256: `8b3168f82a78070e388e60d098cf1055168239d6e9a3fbdf4bcb677b09245ba5`

## 0.9 (2026-11-12): any sound becomes an instrument, what you hear becomes a loop

- **MORPH, a new instrument.** Put in any sound (a file, your voice from the mic, your computer over USB, a loop)
  and play it on the keys. WEIRD turns it into a ringing object (MATERIAL, BODY, ROLL for a new object on every
  press); PLAY AS HIT, TUNE, HOLD or **LOOP**. A second layer B can follow A's level, talk with its rhythm, take turns,
  jump in or scratch along. TO SAMPLER prints a MORPH as a SAMPLER instrument.
- **MORPH LOOP.** A loop fitted to 1, 2 or 4 bars of your tempo where every key plays a piece of it. It follows the
  tempo the song plays at (TEMPO, TPO steps, MIDI clock in). On the Brick a new loop takes a second or two to get ready
  after a song opens.
- **MAKE LOOP.** On LIVE, X on a playing clip: everything you hear, including what you played by hand, becomes one
  loop in a new row on the next bar. The music never stops; B, L2 or B+A takes it back.
- **LOAD LOOP and smarter WARP.** X on an empty LIVE cell > LOAD LOOP: a library loop lands following your tempo. Drum
  loops are cut at their hits, the rest is stretched; x2 / ÷2 on BPM and BARS.
- **EFFECTS is a route map** with two groups (six one-knob effects: SQUEEZE, DRIVE, CRUSH, SMACK, GROWL, DUST), new
  DELAY ECHO, REVERB ROOM / HALL / PLATE / GATED, MOD FX ENSEMBLE / WIDE / VIBE, and a MASTER card.
- **DUCK MATTER:** sidechain pumping in one press, eight styles, a live picture of the dip.
- **Record from your computer.** With USB AUDIO = IN, Y on the REC card switches MIC / USB IN (up to 30 s, the mic
  10 s), saved as `Recordings/USB_nnn.wav`.
- **CLIP:** hold A + arrows for pitch, add R1 for length (LEFT / RIGHT) and loudness (UP / DOWN). The grid shows your
  notes. R1 + B picks a step, a row or the clip; FILL and DOUBLE in a few moves.
- **SAMPLER v4:** a new screen with a wave box and four tabs, no scrolling; the REGION screen is shared with MORPH.
- **LUNA DEEP SKY:** four new dials on the LUNA piano (CORE, EMBER, TIDE, AURORA).
- **BALANCE LEARN:** the mix balancer listens to your song once and keeps what it learned.
- **PERFORM:** hold L2 for DUCK pads; L2 + LEFT = CHAOS, A keeps a run you like.
- **A new hangar** (the engine picker), and **25 lessons plus 7 DEEPER** inside the app (MENU).
- **Fixes:** sound comes back after the Brick sleeps and wakes; saves are remembered at once (no duplicate after a
  power cut); ECHO past 100 % no longer grows into a drone; SAMPLER slices play right on any SCALE; a damaged WAV
  header no longer crashes OZMA at start; many screen and wording fixes.
- **Updates keep your changes:** from 0.9 on, an update never replaces a demo song or OZMA KIT sample you changed.
- **Songs:** 0.9 opens your 0.8.2 songs. A song that uses MORPH opens only in 0.9 and later (0.8.2 says LOAD:
  UNSUPPORTED INSTRUMENT and leaves it closed, nothing is deleted).
- **Knulli (experimental):** a separate download, `OZMA-0.9-knulli-experimental.zip`, installed by hand.
  Install new Knulli builds by hand (not with PROJECT > UPDATE).

`OZMA-0.9.zip` sha256: `bd1145a32636b75ffc86e40056349971a2e6963fa5dbc2de3f73144272559abb`
`OZMA-0.9-usb-gpl-source.zip` sha256: `38e2a306d29d07a88c0372f40e167c0b341ac8665e9e394a2a1fa0a7e1d00cf2`
`OZMA-0.9-knulli-experimental.zip` sha256: `380eccf50269b40a04cdb006849ebc36bf2a887d72efdef3753060f7b3b0e1fc`

## 0.8.2 (2026-11-09): plug in your other gear, update over Wi-Fi, learn OZMA inside OZMA

- **Update over Wi-Fi.** PROJECT > UPDATE: CHECK, DOWNLOAD, then hold A on INSTALL. Every download is signed and
  checked (signature, size, SHA-256) before anything changes; your songs, samples, recordings and settings stay. If the
  new version does not start, the old one comes back by itself; hold A on ROLLBACK to go back by hand. AUTO CHECK looks
  once a day (Wi-Fi on, music stopped) and never downloads by itself. From now on you don't need to unzip by hand.
- **Top USB port: OZMA is the host.** Plug in a MIDI keyboard or controller, or a groovebox / sound card that needs no
  driver (tested: Elektron Tonverk). A groovebox gets OZMA's sound and tempo over one cable. Plugging
  it in mid-song, or again after a replug, starts it on the right step.
- **Bottom USB-C port: OZMA is the device.** The Brick becomes a sound card + MIDI port called OZMA for a computer
  (tested on Windows) or a phone or tablet, no driver needed, and it charges over the same cable.
- **Settings** (PROJECT screen):
  - AUDIO > OUTPUT: AUTO, a sound card on the top port takes over the sound; SPEAKER, the sound stays on the Brick.
  - AUDIO > USB AUDIO (bottom port): OUT, the Brick plays into the computer; IN, the computer plays into the Brick;
    OFF as usual. Takes effect the next time you start OZMA.
  - MIDI > CLOCK OUT ON: other gear follows OZMA's tempo and start/stop. MIDI > CLOCK IN AUTO: OZMA follows a clock.
  - Groovebox: OUTPUT AUTO and CLOCK OUT ON on OZMA; clock receive and transport receive on the groovebox.
- **Lessons.** MENU opens 19 short hands-on lessons, basics first. A coach line shows each step and its buttons and
  ticks it off when you do it. The lessons build their own song (MYTRACK), so yours stays safe. The first launch
  offers the course: A LET'S GO, B LATER, X NEVER.
- **The hangar says what each engine is** (wavetable synth, FM bass and drum synth, chord and supersaw synth...) and
  its key limits, like how many voices it plays.
- **Smoother controls.** In JAM, R1+L2 undoes and R1+R2 redoes, while you play and on the JAM card. A quick tap on R1
  alone no longer jumps to another screen (hold R1 for the map, R1 + d-pad for screens). CLIP LIST always shows
  R1+X GRID.
- The zip has a `usb/` folder with OZMA's two USB drivers (Linux kernel modules, GPL-2.0). Their source is
  `OZMA-0.8.2-usb-gpl-source.zip` on the release page.

`OZMA-0.8.2.zip` sha256: `6efc1a45540aff0087766e7df30e37fb522ee5ccfdbc84972b7e9d411cd54f57`
`OZMA-0.8.2-usb-gpl-source.zip` sha256: `a53595cdb4f20bea8549ad3fff0d6e21e414a9696c3719cda8ba69ceecc9d4fc`

## 0.8-beta.1 (2026-11-07): first open beta

- A standalone music tracker that runs on the TrimUI Brick itself: 8 tracks, STEP and LOOP tracks, a LIVE and
  SONG grid of clips, trig conditions, probability, micro timing, retrigs, slides, parameter and sound locks.
- Instruments: ATLAS, KEPLER, ORBIT, CLUSTER, LUNA, SAMPLER (slices, warp, TO SAMPLER chops) and MIDI OUT.
- Mixer and effects: chorus, delay, reverb, master OTT, EQ, DJ filter and limiter; SCENES, PERFORM, QUICK MIX.
- JAM: play the notes of a scale live.
- BOUNCE: print a row to audio and keep playing it as a LOOP clip.
- Three demo songs made only with OZMA's instruments (DEEP FIELD, REDSHIFT, ION DRIVE) and OZMA KIT, a set of
  drum and FX sounds free to use in your music.
- Runs on spruce; stock TrimUI OS and CrossMix are experimental.
- Not in this beta: USB audio to a computer.

`OZMA-0.8-beta.1.zip` sha256: `28c6b61ccd78657cb6188f06fda1d68c6fc1bdb0631f842a917a28f445b299da`
