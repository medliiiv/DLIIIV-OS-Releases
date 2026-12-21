# Changelog

All notable user-facing changes to **DLIIIV OS** releases are listed here.

## [Unreleased]
- Future updates will be summarized here before each release tag.

## [1.1.0] - 2026-12-22

Theme, Sound & Atmosphere Overhaul for the R36 Ultra X.

### Features
- **6 Original Signature Themes:** `Liquid Glass` (default), `Ivory Light`, `Obsidian Dark`, `Abyssal Aurora`, `Solar Ember`, and `Cyber Prism` with refractive glass sheen, customizable glass depth, corner radius, and 12 accent palettes (`Follow RGB`, `Follow Game Art`, and 10 curated pairs).
- **Dynamic Background Lighting:** Extracts dominant colors from your focused game box art/cover to drive cross-faded volumetric light ribbons and atmospheric washes behind the UI.
- **Console UI Sound Packs:** Choose between `Horizon Glass (PS5)`, `Velocity Carbon (Xbox)`, `Tactile Snap`, `Neon Synth`, `Silent`, or drop custom WAV packs into `/roms/themes/sounds/<pack>/`.
- **Custom Fonts, Wallpapers & Boot Videos:** Live-switch fonts (`Inter Clean`, `VCR OSD Mono`, `Inter Display`, `JetBrains Mono`, or custom `.ttf`/`.otf`), wallpapers, and `.mp4` boot videos from `/roms/themes/`.
- **Welcome Showcase & Theme Studio:** Theme-aware prism welcome screen with light curtains, bokeh motes, status capsule, and `Continue Playing` card, plus the new **System → `2. Theme & Sound`** studio with a live preview stage.
- **Cleaner Boot:** Deployment profile removes leftover `"Welcome to dArkOS"` login banners, MOTDs, splash services, and legacy boot logos.

## [1.0.0] - 2026-12-22

Initial public binary release for the R36 Ultra X (1024×768, AArch64).

### Features
- **Launcher & Themes:** 60 FPS frontend with `Warm Light`, `Obsidian Dark`, `Deep Blue`, and `Dark Grey` themes, 10 accent colors, 3 Home layouts (Spotlight, Gallery, Grid), and 3 Library views (CoverFlow, Boxart Grid, Detailed List).
- **RGB Lighting Studio:** 36 presets (18 solid + 18 dual-ring combos), 7 animation styles including audio-reactive Synth, custom RGB mixer, and global `FN + L3` / `FN + R3` hotkeys.
- **Music Studio:** Real-time 5-band EQ, 32-band spectrum, 7 fullscreen visualizers (including Cassette Tape, Spinning Vinyl, and synced `.lrc` lyrics), playlist/queue editor with `.m3u` export, folder browser, A-B loop, speed modes, `+6 dB` boost, sleep timer, and RGB beat-sync.
- **Movie Theater:** Video browser for `/roms/movies/` and `/roms/videos/` with poster thumbnails and optional `.srt` subtitles.
- **PERUN-8 Pocket Groovebox:** Built-in 10-track synth groovebox with 8 synth drums, mono acid/bass synth, 4-voice poly synth, tape delay & reverb, 4 starter presets, Warm Grey & Cream themes, live oscilloscope, autosave, on-screen manual, and WAV bounce export.
- **Wi-Fi & Wi-Fi Drop:** Built-in Wi-Fi manager with on-screen keyboard and PIN-protected wireless file uploads from phone or PC.
- **Controls, Monitor & Gallery:** Universal and per-system button remapping, stick calibration, vibration intensity, live CPU/RAM/GPU/FPS/Wi-Fi graphs, and in-app screenshots gallery.
- **Boot & Power Reliability:** Seamless boot splash transition, flicker-free long-press Power menu with smooth exit animation, mid-game power-off auto-resume, and frozen-game/crash reload prompt.
