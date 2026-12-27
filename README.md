<p align="center"><img src="media/beet.gif" width="480" alt="The dark beet, sending out a wave on every beat"></p>

<h1 align="center">DarkBeet</h1>

<p align="center"><b>A dark techno groovebox for the TrimUI Brick Pro.</b></p>

<p align="center">An app by <a href="https://github.com/danwadeGitHub">Dan Wade</a></p>

**[Download](../../releases/latest)** · [Install](#install) · [Your first five minutes](#your-first-five-minutes) · **[The full guide](GUIDE.md)**

## What is it?

DarkBeet turns the TrimUI Brick Pro (a pocket game handheld device) into a musical instrument. You build a beat from two kicks, a snare and a hat, lay a drone under it, and play the whole thing live with the two thumbsticks. The drone is where it gets strange: it can be a synth chord, but also a V8 engine, a night train, a thunderstorm, waves breaking on a beach, or a cicada on a tree. Every sound is computed as you play, with no samples, and every sound has its own moving picture, so you see what you hear. You don't need to know any music theory or to have used a groovebox before. If you're not sure where to begin, DarkBeet gives you ideas: press **FN1** and it writes a whole new beat with new sounds, already playing. Or roll the **dice** for just one track, for a new rhythm or a new sound. Keep what you like, change the rest, and make it yours.

<p align="center"><img src="media/brick.jpg" width="420" alt="DarkBeet on a TrimUI Brick Pro, held in two hands: a cicada on the screen"><br><sub>DarkBeet on a TrimUI Brick Pro</sub></p>

https://github.com/user-attachments/assets/a6b73c9a-277a-448e-be66-60c54661af3a

**The trailer**, 40 seconds. It starts silent: turn the sound on in the player. ([Open it on its own](media/trailer.mp4))

**New to this kind of thing?** A *groovebox* is a drum machine and a synthesizer in one box. You don't play it note by note. You set up a short loop, it goes round and round, and you change it while it plays.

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
Crickets, a cicada, waves, the open ocean, a storm, a heart monitor. Engines, a train and a fan too, and synth chords. Each has its own moving picture.

![Drones from nature](media/nature.gif)

[With sound](media/nature.mp4)

![Drones that are machines](media/machines.gif)

[With sound](media/machines.mp4)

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

## Your first five minutes

**1. Press FN1.** A new beat with new sounds starts playing. Press it again for another one. Hold it to go back to the one before.

![FN1 makes a beat](media/guide/generate.gif)

**2. Push the right stick.** Up is echoes, right is a big space, down is a swirl, left is a loop. Let go and it falls away.

![What the sticks do](media/guide/sticks.gif)

**3. Change the beat.** Press **R1** or **L1** until **GRID** is lit at the top. Each column is a sound and each row is a moment in time.
Move with the **D-pad** and press **A** to add a hit. The number that appears is how hard it hits. Hold **A** and press up or down to change it.
**B** takes a hit away. **Y** undoes whatever you did last.

![Add, change, clear and undo a hit](media/guide/step.gif)

**4. That's it.** What you made is saved by itself. The two lines at the bottom of the screen always say where you are and what the buttons do there.

**[The full guide](GUIDE.md)** explains every page, with a clip for each thing you can do.

### Get your music out
- **As a file:** on the SONG page press **L1** for the song list, then **X** and **EXPORT**. The WAV is on the SD card, in `DarkBeet/exports`. Copy it with the USB Storage app, or put the card in your computer.
- **Live:** run a cable from the headphone jack to an audio interface, mixer, camera or computer, and record what you play.

## Controls at a glance

| Button | What it does |
|---|---|
| **START** | Play / stop |
| **L1 / R1** | Page: SONG, GRID, INSTR, FX, MIX |
| **L2 / R2** | Track |
| **D-pad** | Move |
| **A** | Yes, or add a hit. Hold it and press the D-pad to change a number |
| **B** | Back. On the grid: take a hit away |
| **X** | Menu |
| **Y** | Undo your last change. Hold it to redo |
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

DarkBeet is an independent project. It is not made or endorsed by TrimUI.
