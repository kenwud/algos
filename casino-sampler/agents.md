# Casino Sampler — Standing Rules

- **Single-file, zero-dependency, client-side only**: Keep all HTML, CSS, and JS inside `index.html` (until the planned multi-file split below). No build step, no npm/bundlers, no external libraries, and no network requests or file uploads.
- **No Git commands**: Do not run `git` commands; the user manages commits manually in GitHub Desktop.

## Architecture (`index.html`)
- **Skin-ready DOM layers** (preserve these IDs; styled via `:root` CSS custom properties so art/textures can be swapped without touching JS):
  - `#cabinet-shell` — outer frame container (`--cabinet-bg-image`, `--cabinet-bg-color`)
  - `#marquee` — top banner, title, stepped chase/spin bulbs (`--marquee-bg-image`)
  - `#reel-window` — 6-column vertical slot-machine reel grid (`repeat(6, minmax(0, 1fr))`; responsive breakpoints at `1120px`, `780px`, `480px`) (`--reel-window-bg-image`)
  - `#lever-control` — master trigger wired to `window.spin()`
- **Indexing**: Recursive in-memory scan for `.wav`, `.mp3`, `.ogg`, and `.flac` via `window.showDirectoryPicker()` with a hidden `<input type="file" webkitdirectory>` fallback. Yields periodically to keep the UI responsive.
- **Audio Engine (`AudioEngine`)**:
  - Web Audio API with a bounded 6-lane `AudioBuffer` cache, safety `DynamicsCompressorNode`, click-free fade stops, and per-lane `GainNode` (`laneGains`).
  - Effective lane gain: `lane.volume * (lane.normEnabled ? lane.normGain : 1.0)`, where `normGain = maxPeak > 0.0001 ? Math.min(0.98 / maxPeak, 10) : 1.0`.
  - Per-lane start/end trim (`trimStart`/`trimEnd`, `0..1`) wired into `source.start(now, startSec, trimDur)` and `source.loopStart`/`loopEnd`, plus `autoTrimSilence(audioBuffer, 0.015, 0.0015)`.
  - **Duration-Match Sync** (no BPM detection): derives `masterEffectiveDuration` from the Master lane's trimmed buffer duration divided by its `playbackRate`.
    - `STR` mode: scales follower `playbackRate = trimmedDur / (masterEffectiveDur * syncMult)` (`¼×`, `½×`, `1×`, `2×`, `4×`).
    - `TRG` mode: forces `source.loop = false` and schedules one-shots at natural pitch via a single `25ms` / `80ms` lookahead scheduler (`retrigArmed`, `retrigNextTime`) anchored to one shared `masterCycleStartTime` (`¼×`, `½×`, `1×`, `2×`, `4×`, `8×`, `16×`).
  - **Crash / Spin drop**: Fires all enabled, unmuted, loaded lanes (including `LOCK`ed lanes) on a shared `audioCtx.currentTime` timestamp.
  - **Manual triggers**: Clicking info/waveform or pressing `1–6` passes `{ isManualAudition: true }` so armed `TRG` lanes play decoupled one-shots without resetting the Master clock.
- **Visuals & DAW helpers**:
  - HiDPI vertical top-to-bottom `<canvas>` peak waveforms (`156px` tall) with `normGain` visual scaling, dimmed outside-trim overlays, draggable cyan start/end trim bars (`dblclick` or readout click resets), and horizontal playhead inside `[startSec, endSec]`.
  - Stepped vertical `translateY` snap scramble animation inside `.reel-mask` (no motion blur).
  - Per-lane `COPY`, `SAVE` (download), and text-only `DRAG ↗` handle noting browser OLE drag limits.
  - Footer with `© 2026 Ken Barber` and external/readme links.

## Defaults
- `previewMode`: `"poly"` (`#mode-poly` starts active)
- `hoverEnabled`: `true`
- `crashEnabled`: `true`
- `durationSync`: `false` (`syncMasterLane: null`, auto-selects first locked+looped enabled lane, else first looped enabled lane)
- `autoNormDefault`: `true` (per-lane `normEnabled: true`)
- Per-lane: `enabled: true`, `locked: false`, `muted: false`, `loop: false`, `pitch: 0`, `volume: 1.0` (`100%`), `trimStart: 0`, `trimEnd: 1`, `syncMode: "stretch"`, `syncMult: 1`, `trigHits: 4`

## Known Open Issues (To Verify on Resume)
- **Live `LOOP` toggling**: Double-check real-world audio transitions when toggling `LOOP` ON/OFF mid-playback on both Master and follower lanes (especially when `Duration Sync` is active).
- **`TRG` & Master clock edge cases**: Verify scheduler behavior when changing Master trim/pitch, switching `STR` ↔ `TRG`, toggling `LOOP`, or using fractional multipliers (`¼×`, `½×`) across browser tab stutters.
- **Playhead alignment**: Verify vertical `<canvas>` playhead accuracy under simultaneous pitch (`playbackRate`) changes, live trim drags, and `TRG` one-shot retriggers.

## Planned Next Steps
1. Split `index.html` into plain ordered files (stylesheet + scripts loaded via classic `<link>` / `<script src>`, **no ES modules**) so `file://` direct open keeps working without a local server.
2. Build the root `/algos/` hub page linking to Casino Sampler and sibling projects.
