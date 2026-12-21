# DLIIIV OS

[![License: All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-red.svg)](LICENSE)

Official binary releases for **DLIIIV OS** — a fast, lightweight 60 FPS handheld frontend, RGB lighting controller, music & cinema player, and pocket groovebox designed for the **R36 Ultra X** (Rockchip RK3326, 1024×768 4:3 IPS, 1 GB RAM).

> This repository hosts **official compiled releases, changelogs, and user documentation only**. Source code is proprietary and closed-source.

---

## Highlights
- **Fast 60 FPS Launcher & Signature Themes (`v1.1.0`):** Six original themes (`Liquid Glass`, `Ivory Light`, `Obsidian Dark`, `Abyssal Aurora`, `Solar Ember`, `Cyber Prism`) with refractive sheen, 12 accents (incl. `Follow RGB` & `Follow Game Art`), dynamic box-art background lighting, hot-swappable fonts, 3 Home layouts, and 3 Library views.
- **Console UI Sound Packs & Custom Boot Videos:** Pre-synthesized `Horizon Glass (PS5)`, `Velocity Carbon (Xbox)`, `Tactile Snap`, `Neon Synth`, and `Silent` packs plus custom WAV packs, wallpapers, fonts, and `.mp4` boot videos under `/roms/themes/`, managed live from **System → `2. Theme & Sound`**.
- **Bespoke Welcome Screen:** Theme-aware prism diamond emblem, drifting bokeh motes, RGB ring sweep, welcome chime, live status capsule, and floating `Continue Playing` card.
- **RGB Joystick Lighting:** 36 presets (18 solid + 18 dual-ring combos), 7 animation modes including audio-reactive Synth, custom color mixer, and instant `FN + L3` / `FN + R3` hotkeys.
- **Music Studio & Visualizers:** 5-band real-time EQ, 32-band segmented spectrum, 7 fullscreen visualizers (including Cassette Tape, Spinning Vinyl, and synced `.lrc` lyrics), playlists with `.m3u` export, A-B loop, playback speed presets, sleep timer, and RGB beat-sync.
- **Movie Theater:** Scans `/roms/movies/` and `/roms/videos/` with poster thumbnails and optional `.srt` subtitles.
- **PERUN-8 Pocket Groovebox:** Built-in 10-track synth groovebox with 8 synth drums, mono acid/bass synth, 4-voice poly synth, tape delay & reverb, 4 starter presets, live oscilloscope, and WAV export.
- **Wi-Fi & Wireless File Transfer:** On-screen keyboard Wi-Fi manager plus PIN-protected **Wi-Fi Drop** browser uploads.
- **Controls, Telemetry & Recovery:** Universal and per-system button remapping, stick calibration, vibration tuning, live CPU/RAM/GPU/FPS/Wi-Fi monitor, long-press **Power (>4 s)** splash menu, mid-game auto-resume, and frozen-game recovery prompt.

---

## Quick Controls

| Button / Shortcut | Action |
|---|---|
| **D-Pad / Left Stick** | Navigate menus |
| **L1 / R1** | Switch tabs (`Home`, `Library`, `Ports`, `RGB`, `Music`, `Cinema`, `System`) |
| **A / B** | Confirm / Go back |
| **Select / Start** | Jump to RGB Studio / System Console |
| **FN + L3** | Cycle RGB lighting preset (works in-game) |
| **FN + R3** | Toggle RGB LEDs on/off |
| **Hold Power > 4 s** | Open Power & System Splash Menu |
| **Hold FN + Start (2.5 s)** | Recover from a frozen game |

---

## Installing a Release

1. Download `dliiiv-os-vX.Y.Z-aarch64.tar.gz` and `SHA256SUMS.txt` (plus `SHA256SUMS.txt.sig` and `dliiiv-release-pub.pem` if signed) from the [Releases](https://github.com/medliiiv/DLIIIV-OS-Releases/releases) page.
2. Verify integrity and authenticity before installing (see below).
3. Extract the archive contents into your handheld's `/opt/dliiiv/` directory (executable permissions preserved) and reboot.

### Verifying Release Integrity

Check the SHA-256 hash:
```bash
sha256sum -c SHA256SUMS.txt
```

For signed releases, verify the Ed25519 signature against the published public key:
```bash
openssl pkeyutl -verify -pubin -inkey dliiiv-release-pub.pem -rawin \
  -in SHA256SUMS.txt -sigfile SHA256SUMS.txt.sig
```

---

## Supported Hardware
- **R36 Ultra X** (RK3326 quad-core A35, Mali-G31 MP2, 1 GB LPDDR3, 1024×768 4:3 IPS, RK817 audio, rk915 Wi-Fi, dual WS2812B joystick rings)

---

## License

**Copyright (c) 2026 medliiiv. All rights reserved.** Official builds are licensed strictly for personal, non-commercial use on your own device. See [LICENSE](LICENSE) for full terms.
