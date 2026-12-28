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
- **Sample Readout & Waveform**: Truncated filename, folder path (hover for full relative path), duration/format metadata (`*` indicates trimmed duration), and a top-to-bottom HiDPI `<canvas>` waveform with a live playhead. Click the info area or waveform to audition.
- **Trim Bars & `✂ TRIM`**: Drag the top/bottom cyan handles directly on the waveform to trim `START`/`END` (outside regions dim; double-click waveform or click the `0–100%` readout to reset). Click **`✂ TRIM`** to auto-trim leading/trailing silence (threshold `0.015`, ~1.5 ms pad).
- **`ROLL` / `LOCK` / `MUTE` / `LOOP`**: Reroll a single lane, lock it across master spins, silence its audio, or start/stop live looping immediately (toggling `LOOP` ON starts playback right away; toggling OFF lets the current pass finish).
- **Pitch (`-12` to `+12` st)**: Live `playbackRate` adjustment. Click the badge or double-click the slider to reset to `0 st`.
- **Volume (`0%`–`100%`)**: Per-lane Web Audio `GainNode` multiplier. Click the badge or double-click the slider to reset to `100%`.
- **`COPY` / `SAVE` / `DRAG ↗`**: Copy the relative path to the clipboard, download the file to drag from your browser's Downloads bar into a DAW like FL Studio, or drag text path data (browser security blocks direct OS OLE drag-and-drop into desktop DAWs).

### Global Controls
- **Preview Mode (`MONO` / `POLY`)**: Starts in **`POLY`** (overlapping previews). Switch to `MONO` for tape-scrubber auditioning.
- **Hover Audition (`ON` by default)**: Toggle automatic preview when hovering over a lane.
- **Crash (`ON` by default)**: Fires all enabled, unmuted, loaded lanes—including `LOCK`ed lanes—together on a shared timestamp when a master spin lands.
- **Duration Sync (`OFF` by default)**: Aligns looped lanes strictly using trimmed `buffer.duration` and `playbackRate` (no BPM detection).
- **Auto-Norm (`ON` by default)**: Peak-normalizes lanes toward `-0.2 dBFS` (capped at `10×` / `+20 dB`).
- **Fire All / Stop All / Unlock All**: Trigger (phase-aligned), silence, or unlock all 6 lanes at once.
- **SPIN / PULL LEVER**: Plays a stepped 1.0s vertical snap scramble across unlocked enabled lanes while decoding winners in parallel.

### Duration-Match Sync (No BPM Detection)
- Click **`M`** on any lane to set it as the master reference loop (defaults to the first locked+looped enabled lane, or the first looped enabled lane).
- **`STR` (Stretch Mode)**: Overrides the follower lane's `playbackRate` using `trimmedDur / (masterEffectiveDur * multiplier)` where `masterEffectiveDur = masterTrimmedDur / master.playbackRate`. Cycle **`¼×` → `½×` → `1×` → `2×` → `4×`**.
- **`TRG` (One-Shot Retrigger Mode)**: Keeps short one-shots at their natural **Pitch** slider setting and overrides raw `source.loop` to fire on a single shared Master phase clock. Cycle **`¼×` → `½×` → `1×` → `2×` → `4×` → `8×` → `16×`** (`¼×`/`½×` trigger once every 4 or 2 Master cycles). Changing settings while the Master is running auto-arms/reschedules without resetting the clock, and manual triggers (`1–6` / click) audition without shifting the schedule.

### Per-Lane Peak Normalization (Auto-Gain)
- Scans each decoded `AudioBuffer` across all channels for `maxPeak` and computes `normGain = maxPeak > 0.0001 ? Math.min(0.98 / maxPeak, 10) : 1.0`.
- Multiplies into the lane's `GainNode` alongside the manual volume slider (`volume * normGain`) and scales the vertical waveform display when **`NORM`** is enabled.

## Keyboard Shortcuts
- **`Space`**: Spin / Pull Lever
- **`Esc`**: Stop all playback (or close the folder manager modal)
- **`1`–`6`**: Trigger / audition lanes 1–6 immediately (decoupled from `TRG` clock)
- **`Shift + 1`–`6`**: Toggle lanes 1–6 `ON` / `OFF`
- **Double-click Pitch / Volume slider** (or click readout badge): Reset to `0 st` / `100%`
- **Double-click Waveform** (or click trim readout): Reset trim to `0–100%`

## Running Locally or on GitHub Pages
- **GitHub Pages (Recommended)**: Host `index.html` over `https://` to enable `window.showDirectoryPicker()`.
- **Local Server**: Run `python -m http.server 8000` in this folder and open `http://localhost:8000`.
- **Direct File Open**: Double-click `index.html` to run via `file://` (uses the `webkitdirectory` fallback).
