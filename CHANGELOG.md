# Changelog

## [2.2.0] - 2026-12-22
### Phosphor Duotone + Kenney Icon Engine, Theme Overhaul & Fluid Animations
- **63-Icon Native Tinted Engine (`src/ui_icons.c`)**: Extracted and normalized **51 Phosphor Duotone** UI icons (`64x64` RGBA8 white-RGB alpha masks) and **12 Kenney** handheld button prompts (`48x48` `A`, `B`, `X`, `Y`, `L1`, `R1`, `L2`, `R2`, D-Pad, Stick, `START`, `SELECT`) from the user's `assets/` packs (`38.6 KB` total). All icons tint dynamically via SDL2 `SetTextureColorMod` across every theme and accent.
- **Icons Wired Everywhere**: Added crisp icons across the Top Bar (8 nav tabs + Wi-Fi), Bottom Hint Bar (Kenney button prompts), Home Spotlight (`A` CTA), Power & System Menu (all 6 tiles + brightness sun), System Console (4 sub-tabs + 6 left category rail rows), File Manager (9 Quick Places + 10 file-type badges), DLIIIV MP3 Studio (header status, 5 transport buttons, favorite hearts, album placeholder, 13-row START menu), Library/Ports favorites, and Crash/Freeze badge.
- **Flagship Theme Overhaul & Live Color Morphing**:
  - Added smooth real-time color morphing (`cur_bg`, `cur_ac1`, `cur_ac2`) when switching themes or accents.
  - **Liquid Glass**: Animated optical specular sheen, drifting caustic arcs, top light-catch, and dual cyan/violet bottom refraction rim.
  - **Ivory Light**: Eliminated hardcoded dark cards across Library, Ports, RGB Studio, Movies, Live Perf, Controls, Settings, Power Menu, and Wi-Fi Scanner for crystal-clear warm gallery ceramic contrast.
  - **Abyssal Aurora**: Animated undulating vertical Aurora Borealis light curtains.
  - **Solar Ember**: Warm bottom volcanic horizon bloom and brushed-copper card rims.
  - **Cyber Prism**: Smoothly scrolling perspective synthwave horizon grid with dual holographic prism rims.
- **Fluid Spring Animations (Cool-Idle Safe)**: Added directional Home hero slide + scale settle + gentle levitation, gliding Home dock underline pill, gliding Settings Category Rail & Theme Studio highlights, gliding File Manager row bar, staggered cascade entrance on all 6 Power Menu tiles, bass-reactive MP3 album halo, and smooth Wi-Fi/Modal entrance springs. Idle `>1.2s` still drops smoothly to ~15 FPS so the RK3326 stays cool.
- **Refreshed Showcase & Payload**: Updated `r36ux_payload.tar.gz` to bundle all 63 icons and re-rendered v2.2.0 showcase screenshots across Liquid Glass, Abyssal Aurora, Ivory Light, and Cyber Prism.

## [2.1.0] - 2026-12-22
### Thermal, Power Menu & Clean ZyperOS Redesign
- **Fixed Overheating While Browsing**: Changed boot/idle clocks to `ondemand` (`408–1296 MHz` CPU) and `simple_ondemand` (`200–520 MHz` GPU) with `dmc_ondemand`, fixed `sys_set_governor()` clamping `ondemand` min freq to 1.296 GHz, defaulted `gpu_perf=false`, throttled telemetry sampling to 1 Hz, and added adaptive idle frame pacing (60 FPS active / 15 FPS idle after 1.2s). Full `performance` boost runs only during gameplay.
- **Fixed Power & System Menu**: Moved runtime IPC out of sticky-bit `/dev/shm/*` into non-sticky `/dev/shm/dliiiv/` (`0777`, owned by `ark`), monitored all `KEY_POWER` evdev devices simultaneously, lowered hold trigger to **2.5s**, handled `ev.value==2` repeats, routed `poweroff`/`reboot`/`suspend` through root-privileged `dliiiv-powerd` via `/dev/shm/dliiiv/power_action.cmd`, eliminated duplicate `--power-menu` spawns, and added 1.2s dismiss cooldown + clean black screen hold on shutdown/reboot.
- **Exact ZyperOS Animated Console Sprites (`src/sys_sprites.c`)**: Added all 187 assets (62 animated spritesheet atlases, 62 crisp `256x256` still icons, 63 JSON frame timing manifests) under `/roms/.dliiiv/systems/`. Only 1 active atlas stays in VRAM with 140 ms scroll debounce.
- **Clean Uncluttered UI & ZyperOS Battery Icon**: Replaced heavy boxed top/bottom bars with open minimalist chrome, sleek accent underline tabs, crisp 3-arc Wi-Fi mark, and exact ZyperOS rounded-outline battery icon (`Icon Only`, `Icon + %`, `Compact %`).
- **6-Category Settings Panel**: Added clean left category rail (`Connections`, `Display`, `Sound`, `Controls`, `Games`, `System`).
- **Interactive Welcome Screen**: Holds smoothly at low CPU with a glowing `PRESS ANY BUTTON TO CONTINUE` prompt until the user presses any button (with 0.45s anti-bounce guard).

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
