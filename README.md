# DarkBeet

**A dark techno groovebox for the TrimUI Brick Pro.** Two kicks, snare, hat and a drone that can be a synth, a V8, a thunderstorm or a heartbeat. Everything you hear is computed live. There are no samples.

![Drones that are machines](media/machines.gif)

[Hear it](media/machines.mp4) · **[Download](../../releases/latest)** · [Install](#install) · [Quick start](#quick-start) · [Controls](#controls)

## What it does

### Build a beat while it plays
Five tracks, 16 steps, 16 patterns. Each step has its own level, chance and repeats. Every track can have its own length and speed.

![The grid](media/grid.gif)

[With sound](media/grid.mp4)

### See what you hear
Every instrument draws its own sound. Turn a setting and the picture changes with it. 127 presets, and dice for a sound nobody has heard.

![Instruments](media/instruments.gif)

[With sound](media/instruments.mp4)

### Drones from machines and nature
Engines, a train, a fan, storms, the sea, crickets, a heart monitor, and synth chords. Each has its own moving picture.

![Drones from nature](media/nature.gif)

[With sound](media/nature.mp4)

### Throw effects with your thumb
Push the right stick: up for delay, right for reverb, down for modulation, left to loop. Let go and it falls away.

![Effects](media/fx.gif)

[With sound](media/fx.mp4)

### Make it a song
Line up patterns in a list, then export the song as a 24-bit WAV.

![The song page](media/song.gif)

[With sound](media/song.mp4)

## Install

You need a **TrimUI Brick Pro** with the firmware it comes with (tested on 1.1.2). Other firmware is not supported.

1. [Download the zip](../../releases/latest) and unzip it.
2. Connect the Brick to your computer with a USB cable and open its **USB Storage** app. The SD card shows up as a drive. (Or turn the Brick off and put the card in your computer.)
3. Copy the **DarkBeet** folder into the card's **Apps** folder.
4. Eject the drive and leave USB Storage. DarkBeet is under **Apps**.

**Updating:** the same steps. Replace the old folder in **Apps**. Your songs, presets and exports are safe: they live in their own **DarkBeet** folder at the top of the card.

## Quick start

1. Press **FN1**. You get a new beat with new sounds, already playing. Press it again for another. Hold it to go back.
2. Push the **right stick** up, then left. That's a delay throw, then a loop.
3. Pull the **left stick** left to darken everything, and let go.
4. Press **R1** until you see **GRID**. Move with the D-pad, press **A** to add a hit, and hold **A** with the D-pad to change its level.
5. Press **R1** for **INSTR** and **L2 / R2** to pick a track. Hold **A** with the D-pad to change a setting.
6. Like what you did? It's already saved.

### Get your music out
- **As a file:** on the SONG page press **L1** for the song list, then **X** and **EXPORT**. The WAV is on the SD card, in `DarkBeet/exports`. Copy it with the USB Storage app, or put the card in your computer.
- **Live:** run a cable from the headphone jack to an audio interface, mixer, camera or computer, and record what you play.

## Controls

| Button | What it does |
|---|---|
| **START** | Play / stop |
| **L1 / R1** | Page: SONG, GRID, INSTR, FX, MIX |
| **L2 / R2** | Track |
| **D-pad** | Move |
| **A** | Yes. Hold it with the D-pad to change a value |
| **B** | Back, or clear a step |
| **X** | Menu |
| **Y** | Undo. Hold it to redo |
| **Left stick** | Filter: left darker, right brighter. Up: resonance. Down: choke |
| **Right stick** | Up: delay. Right: reverb. Down: modulation. Left: loop. Press in to keep it going |
| **FN1** | A new beat with new sounds. Hold it to take it back |
| **FN2** | Record your stick and setting moves into the pattern |
| **SELECT** | Tempo: hold A with the D-pad, or tap A in time |
| **SELECT + START** | Quit |

## Questions

**Does it work on other handhelds?** Not today. It's made for the Brick Pro's screen, sticks and sound.

**Speaker or headphones?** Headphones, or a real system. The Brick's speaker can't play the low end.

**Can I sell music I make with it?** Yes. It's yours.

**Something is wrong. What now?** [Open an issue](../../issues) and say what you pressed. The file `Apps/DarkBeet/darkbeet_log.txt` helps.

## Licence

DarkBeet is free to download and use. It isn't open source: please link here instead of sharing copies. See [LICENSE](LICENSE), and [CREDITS](CREDITS.txt) for the people whose work it learned from.
