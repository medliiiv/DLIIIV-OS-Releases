# Changelog

## [2.0.0] - 2026-12-22
### Major Release: Complete Standalone OS
- **Standalone Boot Architecture**: Replaced all EmulationStation / dArkOS4clone boot hooks, drop-ins, scripts, and branding with native `dliiiv-os.service`, `dliiiv-powerd.service`, `dliiiv-hw-init.service`, `dliiiv-bootsplash.service`, and `/opt/dliiiv/dliiiv_launch.sh` (direct sysfs CPU/GPU scaling, zero `perfmax`/`perfnorm` dependency).
- **PrismFX Zero-Lag Rendering Engine**: Enabled SDL2 `opengles2` + `SDL_RENDER_BATCHING`, eliminated the 60 Hz CPU background texture rebake bottleneck by moving ambient halos to GPU `g_tex_glow` sprites, throttled async cover uploads to 1/frame, and optimized Light theme shadows for rock-solid 60 FPS on RK3326 / Mali-G31 MP2.
- **Built-in File Manager (`Files` tab)**: Added dual-pane pure-C gamepad file explorer with Quick Places rail, SD storage usage meter, Copy/Cut/Paste, Rename & New Folder (on-screen keyboard), Delete confirmation, ZIP extraction, Image Preview + Set as Wallpaper, TTF/OTF font install, MP4 play / Set as Boot Video, Audio playback, and scrollable Text/Config viewer. All file operations use `fork()`/`execvp()` for shell-injection safety.
- **iPhone-Style Battery Pill Capsule**: Replaced plain text battery readout with a rounded metallic capsule, right terminal nub, color-coded inner fill bar, centered percentage, and animated charging bolt/glow across the Top Bar and Power Menu.
- **GitHub Brand Identity & Showcase**: Added official boot-matched `dliiiv-logo.png` banner and 7 native 1024&times;768 UI showcase screenshots.
- **Removed**: Legacy EmulationStation launcher switching (`DLIIIV_USE_ES_FLAG`, `sys_switch_to_es`, `Switch to DLIIIV OS.sh`, `es_orig.sh`), `clone.sh`, `r36ux_rgb.sh`, `r36ux_ws2812.py`, `r36ux_rgb_hotkey.py`, `es-status-daemon.sh`, and `r36s_perf_apply.sh`.

## [1.1.0] - 2026-12-21
- Added 6 signature themes (`Liquid Glass`, `Ivory Light`, `Obsidian Dark`, `Abyssal Aurora`, `Solar Ember`, `Cyber Prism`), hot-swappable fonts, custom boot animation videos, dynamic art-sync background lighting, and PS5/Xbox-style UI sound pack engine.
- Replaced "Welcome to dArkOS" splash and upgraded DLIIIV OS welcome screen.

## [1.0.0] - 2026-12-20
- Initial DLIIIV OS release with native KMSDRM launcher, RGB Studio (36 presets), Music Studio with `.lrc` lyrics and 5-band EQ, Cinema video player, Wi-Fi Drop server, Controls & Remap, Live Performance Charts, Power Menu (>4s hold), and frozen-game recovery.
