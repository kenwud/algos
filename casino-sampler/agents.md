# Casino Sampler — Standing Rules

- **Single-file, zero-dependency, client-side only**: Keep all HTML, CSS, and JS inside `index.html`. No build step, no npm/bundlers, no external libraries, and no network requests or file uploads.
- **No Git commands**: Do not run `git` commands; the user manages commits manually in GitHub Desktop.

## Architecture (`index.html`)
- **Skin-ready DOM layers** (styled via `:root` CSS custom properties so art/textures can be swapped without touching JS):
  - `#cabinet-shell` — outer frame container (`--cabinet-bg-image`, `--cabinet-bg-color`)
  - `#marquee` — top banner, title, stepped chase/spin bulbs (`--marquee-bg-image`)
  - `#reel-window` — container housing the 6 fixed sample lanes (`--reel-window-bg-image`)
  - `#lever-control` — master trigger wired to `window.spin()`
- **Indexing**: Recursive in-memory scan for `.wav`, `.mp3`, `.ogg`, and `.flac` via `window.showDirectoryPicker()` with a hidden `<input type="file" webkitdirectory>` fallback. Yields periodically to keep the UI responsive.
- **Audio Engine (`AudioEngine`)**: Web Audio API with a bounded 6-lane `AudioBuffer` cache, safety `DynamicsCompressorNode`, click-free fade stops, live `playbackRate` pitch (`-12` to `+12` st) and loop toggling, hover-to-audition (`mono`/`poly`), and Slot Machine Crash.
- **Visuals & DAW helpers**: HiDPI `<canvas>` peak waveforms with live playhead; per-lane Copy Path, Save (download), and text-only `draggable="true"` handle noting browser OLE drag limits.
- **Style**: High-contrast dark slate with neon/casino accents and crisp stepped animations (no motion blur).
