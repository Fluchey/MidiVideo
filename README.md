# MIDI Piano Overlay

Turn a MIDI recording into a falling-notes video, on its own or laid over footage of you playing. It is one HTML file that runs in your browser: nothing to install, and your files never leave your computer.

**[Open the app](https://fluchey.github.io/MidiVideo/)**

**Works best in Chrome or Edge on a computer.** Other browsers may not support every feature, especially video export. The layout adapts to phones and tablets, but long videos and exports are best done on a computer.

![Animated demo: colored notes fall onto a virtual piano, and the keys light up as they land](images/demo.gif)

## Screenshots

**Everything on one page.** Open your files, line up the keys, sync, trim, loop and export.

![The app, with falling notes on the left and the settings panel on the right](images/app.png)

**Light up the keys in your video.** The notes land on the keyboard in your footage, and the pressed keys glow. This example uses a rendered keyboard in place of real footage.

![Falling notes over a video of a keyboard, with the pressed keys glowing](images/keys.png)

**See every pitch bend.** Bent notes lean sideways, and the key they are heading for fills with color.

![Close-up of a bent note leaning toward the next key, which is partly filled in pink](images/bend.png)

## Usage

[Open the app](https://fluchey.github.io/MidiVideo/) in Chrome or Edge, or download `index.html` and open it to work offline.

1. **Open your files.** Choose a `.mid` file and, if you like, a video of the performance and a separate audio recording. You can also drag and drop them.
2. **Set the keys and look.** Drag the two round handles to the ends of the keyboard in the video, then drag the key names below it to set the lowest and highest key in view. Then choose the colors, background, pitch bend range and note speed.
3. **Sync.** Pause the video when you strike the first note and press **First note is here**. Do the same for the last note to correct the tempo.
4. **Export.** Exporting runs in real time, so keep the tab visible until it finishes.

## Features

- Falling notes over video, a dark background, a green screen or transparency
- See the lowest and highest note in your MIDI file
- Virtual piano, or a glow on the real keys in your footage
- Pitch bends drawn as leaning ribbons, with the target key highlighted
- Sustain pedal support and a built-in piano sound for playback without a video
- One note color, or a second color for the low keys, with a split point you can drag along the keyboard
- Replace the video's sound with a separate audio recording, synced automatically or by hand
- Loop playback, of the whole video or just the trimmed part
- Trim the start and end by dragging; your original file is not changed
- Automatic trimming of black bars
- Export up to 4K when the video's resolution allows it

## Keyboard shortcuts

| Key | Action |
|---|---|
| Space | Play or pause |
| `L` | Turn looping on or off |
| Left / Right | Move 1 second (5 with Shift) |
| `,` / `.` | Move 1/30 second |
| `I` / `O` | Mark the trim start / end |

## Good to know

- With a video loaded, you hear the video's own sound instead of the built-in piano. To use a better recording, open it under **Files**. It syncs to the video by itself.
- Automatic audio sync compares the two recordings, so the video needs sound from the same performance. If it finds no clear match, turn on **Sync audio by hand** in step 3 and line them up with the waveform.
- If the MIDI file has no tempo, enter the BPM yourself in step 3.
- MIDI channel 10 (drums) is ignored.
- Exports are MP4 where the browser supports it, otherwise WebM. Transparent exports are always WebM.
- Some browsers and computers cannot play HEVC (H.265) video, the iPhone default. If yours cannot, the page detects it and gives you a ready-made [ffmpeg](https://ffmpeg.org) command to convert the file. [HandBrake](https://handbrake.fr) works too.

## Privacy

Your videos, audio and MIDI files are processed in your browser and are never uploaded.

The published page uses [GoatCounter](https://www.goatcounter.com/help/privacy) to count visits and finished exports, without cookies. File names and content are never sent. Copies you download and open yourself send nothing.

## License

[MIT](LICENSE)
