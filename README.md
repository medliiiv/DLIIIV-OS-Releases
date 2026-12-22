<div align="center">
  <img src="assets/showcase/dliiiv-logo.png" alt="DLIIIV OS Logo" width="880" />

  <h1>DLIIIV OS</h1>
  <p><strong>A standalone, zero-lag, Liquid Glass gaming console OS engineered from the ground up in pure C for the R36 Ultra X (1024&times;768 IPS).</strong></p>

  <p>
    <img src="https://img.shields.io/badge/version-v2.2.0-BEF23C?style=for-the-badge" alt="v2.2.0" />
    <img src="https://img.shields.io/badge/device-R36%20Ultra%20X-7C4DFF?style=for-the-badge" alt="R36 Ultra X" />
    <img src="https://img.shields.io/badge/icons-Phosphor%20%2B%20Kenney-00E5FF?style=for-the-badge" alt="Phosphor and Kenney Icons" />
    <img src="https://img.shields.io/badge/themes-6%20Animated%20Themes-C864FF?style=for-the-badge" alt="6 Animated Themes" />
  </p>
</div>

---

## Visual Showcase

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/showcase/01-home-spotlight.png" alt="Clean Spotlight Home & ZyperOS Animated Sprites" width="100%" /><br />
      <strong>Clean Spotlight Home &amp; Animated Console Sprites</strong><br />
      <sub>Liquid Glass theme, Phosphor Duotone nav icons, Kenney prompts &amp; ZyperOS sprites</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/showcase/02-game-carousel.png" alt="Game Library CoverFlow Carousel" width="100%" /><br />
      <strong>CoverFlow Game Carousel</strong><br />
      <sub>Smooth box-art carousel across 140 systems, native ports &amp; favorites</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/showcase/03-theme-sound-studio.png" alt="Theme & Sound Studio" width="100%" /><br />
      <strong>Theme &amp; Sound Studio</strong><br />
      <sub>Abyssal Aurora curtains, live color morphing, SFX packs, custom fonts &amp; boot videos</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/showcase/04-rgb-studio.png" alt="RGB Studio" width="100%" /><br />
      <strong>Dual-Stick RGB Studio</strong><br />
      <sub>Live 8-LED WS2812B preview, 36 designer presets &amp; FN hotkeys</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/showcase/05-file-manager.png" alt="Built-in File Manager" width="100%" /><br />
      <strong>Built-in File Manager</strong><br />
      <sub>Copy, Cut, Paste, Rename, ZIP extract, Image/Font/Boot Video actions &amp; SD meter</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/showcase/06-settings-perf.png" alt="Categorized Settings Panel" width="100%" /><br />
      <strong>Categorized 6-Section Settings</strong><br />
      <sub>Connections, Display, Sound, Controls, Games &amp; System</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/showcase/07-music-studio.png" alt="Music Studio" width="100%" /><br />
      <strong>Music Studio &amp; Synced Lyrics</strong><br />
      <sub>32-band rainbow spectrum visualizer, 5-band DSP EQ, .lrc lyrics &amp; RGB beat-sync</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/showcase/08-welcome-screen.png" alt="Interactive Welcome Screen" width="100%" /><br />
      <strong>Interactive Welcome Screen</strong><br />
      <sub>Waits cleanly with a glowing prompt until you press any button</sub>
    </td>
  </tr>
</table>

---

## What's New in v2.1.0 — Cool-Idle Thermal Engine, Bulletproof Power Menu & ZyperOS Art

- **Cool-Idle / Boost-In-Game Thermal Engine** — Fixed overheating while browsing! Boot and idle menus now run `ondemand` (`408–1296 MHz` CPU), `simple_ondemand` (`200–520 MHz` GPU), and adaptive frame pacing (**60 FPS** active &rarr; **15 FPS** idle after 1.2s). Full `1.296 GHz / 520 MHz` `performance` clocks activate **only** while playing a game inside `dliiiv_launch.sh`.
- **Bulletproof Power & System Menu** — Moved all IPC flags into a non-sticky `/dev/shm/dliiiv/` directory, added multi-evdev `KEY_POWER` monitoring (**2.5s hold**), routed `Power Off / Reboot / Sleep` straight through root-privileged `dliiiv-powerd`, and fixed `Resume` / `B` dismiss cooldown so the menu never loops or freezes on shutdown.
- **Exact ZyperOS Animated Console Sprites (187 Assets)** — Replaced all static blocky pixel drawings with the real `256&times;256` animated spritesheets, still icons, and JSON frame timing manifests from `tarikbc/ZyperOS` (PlayStation disc lid opens/closes, GBA boot screen, SNES cartridge, N64, PSP, Genesis, Arcade, and more).
- **Clean, Uncluttered UI & ZyperOS Battery Icon** — Stripped heavy top/bottom box slabs for serene open whitespace, sleek underline tabs, crisp 3-arc Wi-Fi icon, and the exact ZyperOS rounded-outline battery icon (`Icon Only`, `Icon + %`, or `Compact %`) with animated charging bolt.
- **6-Category Settings Panel** — Organized all 38 settings into clean categories (`Connections`, `Display`, `Sound`, `Controls`, `Games`, `System`) alongside `Theme & Sound`, `Live Perf`, and `Controls`.
- **Interactive Welcome Screen** — Plays its smooth entrance animation and waits with a glowing **PRESS ANY BUTTON TO CONTINUE** prompt until you press any button to enter Home.

## What Was Added in v2.0.0 — Complete Standalone OS

- **100% Standalone Operating System** — Boots directly via `dliiiv-os.service`, `dliiiv-powerd.service`, `dliiiv-hw-init.service`, and `dliiiv-bootsplash.service`. All dependencies on legacy EmulationStation and dArkOS4clone scripts, services, and wrappers have been completely removed. Games launch natively through `/opt/dliiiv/dliiiv_launch.sh` with direct sysfs CPU/GPU performance scaling.
- **PrismFX Zero-Lag Rendering Engine** — Explicit OpenGL ES 2.0 backend with `SDL_RENDER_BATCHING` enabled. Dynamic ambient lighting and smooth cover-art color transitions are now drawn entirely on the Mali-G31 GPU instead of rebaking CPU textures every frame, locking the interface at a rock-solid **60 FPS** with minimal CPU & RAM overhead.
- **Built-in File Manager (`Files` tab)** — Full gamepad-native dual-pane file explorer with Quick Places bookmarks, SD storage meter, color-coded file badges, safe `Copy / Cut / Paste`, `New Folder` & `Rename` (on-screen keyboard), `Delete` confirmation, `.zip` extraction, fullscreen Image Preview with **Set as Wallpaper**, instant `.ttf`/`.otf` font install, `.mp4` Cinema play & **Set as Boot Video**, audio playback, and a scrollable text/config viewer.
- **iPhone-Style Battery Pill Capsule** — Crisp rounded metallic battery indicator with right terminal nub, smooth green/amber/red fill bar, centered percentage readout, and subtle animated charging bolt & glow in both the Top Bar and Power Menu.
- **Signature Themes, Fonts & Console Sound Packs** — 6 hand-crafted themes (`Liquid Glass`, `Ivory Light`, `Obsidian Dark`, `Abyssal Aurora`, `Solar Ember`, `Cyber Prism`), PS5/Xbox-style UI sound packs, custom boot videos, and drop-in asset folders under `/roms/themes/`.
- **Power Splash Menu & Freeze Rescue** — Hold **Power** for 4+ seconds anywhere (even inside a game) to open the smooth Power & System Menu. Frozen or crashed games automatically prompt **"Yea" / "Naah"** to reload cleanly.

---

## Controller Button Guide

| Control | Action |
| :--- | :--- |
| **D-Pad / Left Stick** | Navigate menus, carousel, file list & settings |
| **L1 / R1** | Switch top-bar tabs (`Home` &bull; `Library` &bull; `Ports` &bull; `Files` &bull; `RGB` &bull; `Music` &bull; `Cinema` &bull; `System`) |
| **L2 / R2** | Sub-tabs, fast page jump, or seek 10s in Music Studio |
| **A** | Confirm / Launch / Smart Open file |
| **B** | Back / Parent folder / Switch pane |
| **X** | Context Action Menu (`Files`), Toggle Favorite, Toggle Grid/CoverFlow, or LED Power |
| **Y** | Places/List focus (`Files`), Favorites filter, Visualizer mode, or Rescan |
| **Select** | Jump straight to **RGB Studio** |
| **Start** | Jump straight to **System Console** |
| **FN + L3** | Cycle joystick RGB preset anywhere (even in-game) |
| **FN + R3** | Toggle joystick RGB LEDs On/Off anywhere |
| **Hold Power (> 4s)** | Open Power & System Splash Menu |

---

## License & Notice

**Proprietary &copy; medliiiv. All rights reserved.**
Public documentation and releases are hosted in `medliiiv/DLIIIV-OS-Releases`.
