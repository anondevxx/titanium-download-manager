# TDM Release Media — Manifest & Capture Checklist

All media in this directory must be **genuine captures of release builds** —
never mockups, renders, or competitor assets. Replace files in place; the
README and website reference these paths.

## Naming convention

`<area>-<subject>[-<platform>][-<variant>].<ext>` — e.g.
`screenshots-main-window-windows.png`, `gifs-browser-to-desktop.mp4`.

## Required captures

### Windows (`screenshots/`)
- [ ] `main-window.png` — main download manager window, populated list
- [ ] `add-download.png` — add download / new task dialog
- [ ] `download-progress.png` — active segmented download with speed readout
- [ ] `torrents.png` — torrent/magnet management view
- [ ] `browser-integration.png` — extension popup / capture flow
- [ ] `settings.png` — settings dialog
- [ ] `themes.png` — theme/material comparison (collage or series)
- [ ] `icons.png` — icon set showcase (optional)

### macOS (`screenshots/`)
- [ ] `main-window-macos.png`
- [ ] `settings-macos.png`

### Linux (`screenshots/`)
- [ ] `main-window-linux.png`
- [ ] `desktop-integration.png` — tray/menu integration if visible

### Cross-platform (`gifs/`, `videos/`)
- [ ] `gifs/browser-to-desktop.gif` — browser click → TDM receiving download (≤15 s, ≤5 MB)
- [ ] `videos/demo.mp4` — 60–90 s product tour (optional, WebM/MP4 ≤1080p)
- [ ] `videos/speed-demo.mp4` — segmented download vs browser baseline (only with real benchmark data)

## Technical requirements

- Screenshots: PNG, ≤1920 px wide, sRGB, no retina duplication needed (2× acceptable)
- GIFs: ≤5 MB, 15 fps max; prefer short MP4/WebM loops where possible
- Videos: H.264 or VP9, ≤1080p, no audio track required
- Strip EXIF/metadata before committing
- Capture on a clean desktop (neutral wallpaper, no personal data, no real URLs visible)

## Workflow

1. Capture on a release build of the target platform.
2. Resize/optimize (e.g. `pngquant`, `gifsicle`, `ffmpeg`).
3. Commit to this directory using the naming convention.
4. Update `README.md` image links and the website media slots
   (`tdm-website/docs/MEDIA.md`) if filenames change.
