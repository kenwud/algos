# Casino Sampler

A tactile, zero-dependency, single-file slot-machine sample scrambler for music producers. Point it at one or more local sample folders and pull the lever to discover unexpected combinations across 6 fixed sample lanes.

Everything runs **strictly client-side** in your browser — no files are ever uploaded, and only the 6 currently loaded lanes are decoded into RAM at a time.

## Controls

### Top Bar & Global Controls
- **Manage Sample Folders**: Add or remove local sample directories (recursively indexes `.wav`, `.mp3`, `.ogg`, and `.flac`).
- **Preview Mode (`MONO` / `POLY`)**:
  - `MONO` (Tape Scrubber): Moving across lanes immediately stops the previous sample before playing the next.
  - `POLY`: Previews overlap naturally for layering and texture.
- **Hover Audition**: Toggle automatic preview playback when hovering over a lane.
- **Crash (`ON` / `OFF`)**: Automatically fires all enabled, unmuted, unlocked lanes simultaneously when a master spin completes.
- **Fire All / Stop All / Unlock All**: Trigger, silence, or unlock all lanes at once.
- **SPIN / PULL LEVER**: Runs a 1-second scramble across all enabled, unlocked lanes before locking in new random samples.

### Per-Lane Controls
- **Power (`ON` / `OFF`)**: Grays out the lane and excludes it from spins and playback.
- **Click Lane / Waveform**: Audition the loaded sample manually.
- **🎲 REROLL**: Reroll only that lane.
- **🔒 LOCK**: Keep the current sample during spins.
- **🔇 MUTE**: Silence the lane without disabling it.
- **🔁 LOOP**: Loop playback continuously.
- **Pitch Slider (`-12` to `+12` st)**: Adjusts pitch/playback speed live (`Math.pow(2, semitones / 12)`). Double-click the slider or click the semitone badge to reset to `0 st`.
- **📋 COPY PATH**: Copies the sample's relative folder path and filename to the clipboard.
- **💾 SAVE**: Downloads the file locally so you can drag it from your browser's Downloads bar into a DAW like FL Studio.
- **DRAG ↗**: Emits the relative path as text (browser security blocks direct OS OLE drag-and-drop into desktop DAWs).

### Keyboard Shortcuts
- **`Space`**: Spin / Pull Lever
- **`Esc`**: Stop all playback (or close the folder manager modal)

## Running Locally or on GitHub Pages

### GitHub Pages (Recommended)
Push `index.html` to a GitHub repository and enable **GitHub Pages** in repository settings. Because Pages serves over `https://`, browsers enable the modern `window.showDirectoryPicker()` API (which prompts to *view* files lazily rather than showing an *upload* dialog).

### Local Server (Recommended for local testing)
Run a quick static server from this folder so the browser provides a secure context for `showDirectoryPicker()`:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in Brave or Chrome.

### Direct File Open
You can also double-click `index.html` to open it via `file://`. Because Chromium disables `showDirectoryPicker()` on `file://` URLs, it falls back to `<input type="file" webkitdirectory>`. Brave displays a generic *"Upload X files?"* prompt for that picker, but nothing is actually uploaded.
