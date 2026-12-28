# Casino Sampler

A tactile, zero-dependency, single-file slot-machine sample scrambler for music producers. Point it at one or more local sample folders and pull the lever to discover unexpected combinations across 6 side-by-side vertical reels.

Everything runs **strictly client-side** in your browser inside `index.html` — no build step, no external libraries, no network requests, and no file uploads. Only the 6 currently loaded lanes are decoded into RAM at a time.

## How It Works

### Folder Scanning
- Click **Manage Sample Folders** to add one or more local directories.
- Uses `window.showDirectoryPicker()` in secure contexts (`https://` or `http://localhost`) for lazy recursive indexing of `.wav`, `.mp3`, `.ogg`, and `.flac` files.
- Falls back automatically to `<input type="file" webkitdirectory>` when opened directly via `file://`. (Browsers may show a generic *"Upload X files?"* prompt for that picker, but nothing leaves your machine.)
- Scans yield periodically so large sample libraries keep the UI responsive.

### Vertical Reel Controls
Each of the 6 vertical slot-machine lanes contains:
- **Power (`ON` / `OFF`)**: Excludes the lane from spins, playback, and sync.
- **Sample Readout & Waveform**: Shows truncated filename, folder path (hover for full relative path), duration/format metadata, and a top-to-bottom HiDPI `<canvas>` waveform with a live playhead. Click the info area or waveform to audition.
- **`ROLL` / `LOCK` / `MUTE` / `LOOP`**: Reroll a single lane, lock it across master spins, silence its audio, or enable continuous looping.
- **Pitch (`-12` to `+12` st)**: Live `playbackRate` adjustment. Click the readout badge or double-click the slider to reset to `0 st`.
- **Volume (`0%`–`100%`)**: Per-lane Web Audio `GainNode` multiplier. Click the readout badge or double-click the slider to reset to `100%`.
- **`COPY` / `SAVE` / `DRAG ↗`**: Copy the relative path to the clipboard, download the file to drag from your browser's Downloads bar into a DAW like FL Studio, or drag text path data (browser security blocks direct OS OLE drag-and-drop into desktop DAWs).

### Global Controls
- **Preview Mode (`MONO` / `POLY`)**: Tape-scrubber monophonic auditioning or overlapping polyphonic layering.
- **Hover Audition**: Toggle automatic preview when hovering over a lane.
- **Crash (`ON` / `OFF`)**: Fires all enabled, unmuted, unlocked lanes simultaneously when a master spin lands.
- **Fire All / Stop All / Unlock All**: Trigger, silence, or unlock all 6 lanes at once.
- **SPIN / PULL LEVER**: Plays a stepped 1.0s vertical snap scramble across unlocked enabled lanes while decoding winners in parallel.

### Duration-Match Sync (No BPM Detection)
- Toggle **Duration Sync** in the top toolbar to align looped lanes strictly using `buffer.duration` and `playbackRate` (no BPM analysis or filename parsing).
- Click **`M`** on any lane to set it as the master reference loop (defaults to the first locked+looped enabled lane, or the first looped enabled lane).
- **`STR` (Stretch Mode)**: Overrides the follower lane's `playbackRate` using:
  `lane.duration / (masterEffectiveDuration * multiplier)`
  where `masterEffectiveDuration = master.duration / master.playbackRate`. Cycle the multiplier through **`¼×` → `½×` → `1×` → `2×` → `4×`** to match long or short loops without extreme speeds. The pitch badge shows the computed ratio (and effective semitones on hover).
- **`TRG` (One-Shot Retrigger Mode)**: Keeps short one-shots at their natural **Pitch** slider setting and retriggers them evenly **`1 / 2 / 4 / 8 / 16`** times per master loop cycle (e.g., firing a crisp 0.26s hi-hat as 8th/16th notes over a 4.00s break).

### Per-Lane Peak Normalization (Auto-Gain)
- When decoding each lane's `AudioBuffer`, Casino Sampler scans all channels for the absolute maximum PCM peak (`maxPeak`) and computes:
  `normGain = maxPeak > 0.0001 ? Math.min(0.98 / maxPeak, 10) : 1.0`
  (capped at `10×` / `+20 dB` to avoid boosting near-silent noise floors).
- Enabled by default globally (**Auto-Norm: ON**) and toggleable per lane (**`NORM`**).
- Multiplies into the lane's `GainNode` alongside the manual volume slider (`volume * normGain`) and scales the vertical waveform display so quiet samples visibly fill the reel strip.

## Keyboard Shortcuts
- **`Space`**: Spin / Pull Lever
- **`Esc`**: Stop all playback (or close the folder manager modal)
- **`1`–`6`**: Trigger / audition lanes 1–6 immediately
- **`Shift + 1`–`6`**: Toggle lanes 1–6 `ON` / `OFF`
- **Double-click Pitch / Volume slider** (or click readout badge): Reset to `0 st` / `100%`

## Running Locally or on GitHub Pages
- **GitHub Pages (Recommended)**: Host `index.html` over `https://` to enable `window.showDirectoryPicker()`.
- **Local Server**: Run `python -m http.server 8000` in this folder and open `http://localhost:8000`.
- **Direct File Open**: Double-click `index.html` to run via `file://` (uses the `webkitdirectory` fallback).
