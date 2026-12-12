# Uranium Client

**Uranium Client** is a standalone native PvP, HUD, and Render client for **Minecraft Bedrock 1.26.70** on Android ARM64 (**LeviLauncher**), featuring **69 built-in modules**, an in-game floating menu, draggable HUD elements, and lazy on-demand hooking for high performance.

> **Distribution Notice:** Uranium Client is distributed as a compiled binary release only. This repository intentionally contains no source code.

## Features & Modules (69 Total)

### HUD (24 Modules)
- **Armor HUD** — Vanilla-style armor & offhand slots with live durability bars and remaining durability readout.
- **Inventory HUD** — Native 9x3 in-game inventory grid with real block and item textures.
- **Potion HUD** — Native potion effect icons with colored names and timers.
- **Minimap** — Rotating Battle-Royale style terrain radar minimap.
- **Durability Warning** — Flashes an alert when worn armor reaches low durability.
- **Arrow Counter / Pot Counter / Totem Counter** — Live inventory + offhand counts for arrows, splash potions, and Totems of Undying.
- **Additional HUD:** FPS, CPS, Keystrokes, Ping Counter, Speed Meter, Coordinates, Direction HUD, Pitch Display, Clock, Stop Watch, Entity Counter, Health Indicator, Hardware Stats, IP Display, Subtitles, Tab List.

### Render (23 Modules)
- **Item Physics** — Realistic dropped item spin and flat ground landing.
- **Block Outline** — Custom block selection outline color.
- **Chunk Border** — 3D Java-style 16x16 chunk boundary lines.
- **Hitbox** — Clean 12-edge 3D entity hitboxes.
- **Visual & World:** Fullbright, Dynamic Lighting, Fog Changer, Time Changer, Weather Changer, Glint Color, Hurt Color, View Model, Custom Crosshair, Motion Blur, Saturation, Deepfry, No Dynamic FOV, No View Bobbing, Hide Hand, Hide Paperdoll, Third Person Nametag, Render Options, DVD Screen.

### Movement & Controls (13 Modules)
- Auto Sprint, FreeLook, SnapLook, Zoom, Perspective (F5), Quick Drop, Air Swing, Hotbar Buttons, Gyro Aim, Controller Tweaks, Command Hotkey, Text Hotkey, Skin Stealer.

### Combat & Utility (9 Modules)
- Reach Counter, Combo Counter, CPS Limiter, Waypoints, Better Inventory, FPS Limiter, Thermal Manager, Auto GG, Death Logger.

## System Requirements

- **Game:** Minecraft Bedrock Edition **1.26.70** (`arm64-v8a`)
- **Launcher:** LeviLauncher Android **v1.7.3+**
- **OS / ABI:** Android 8.0+ (API 26+), 64-bit ARM (`android-arm64`)
- **Unsupported:** Windows / x86_64 builds, 32-bit ARM (`armeabi-v7a`), and Minecraft versions other than 1.26.70.
- **Multiplayer Note:** Check server rules before enabling PvP or visual modules such as Hitbox, FreeLook, or Minimap on public servers.

## Installation

### Option 1: LeviMC Resources (Recommended)
1. Open **LeviLauncher** on Android -> **Resource Hub -> LeviMC**.
2. Search for **Uranium Client** and tap **Install**.
3. Enable **Uranium Client** in your mod list and launch Minecraft Bedrock **1.26.70**.

### Option 2: Manual Install
1. Download `UraniumClient.mcmod` from the [Releases](https://github.com/Thakurlavish0/UraniumClient/releases) page.
2. Import it in **LeviLauncher**, enable it, and launch Minecraft Bedrock **1.26.70**.

## Settings & Controls

- Tap the floating **Uranium** button in-game to open the module menu.
- Toggle any module on or off — native hooks are installed lazily on demand to keep startup fast.
- Use the **HUD Editor** inside the menu to drag and position HUD overlays on screen.

## Troubleshooting

- **Mod does not load or crashes on startup:** Verify you are running Minecraft Bedrock **1.26.70** (`arm64-v8a`) with **LeviLauncher** and no conflicting native mods targeting the same hooks.
- **HUD overlay not visible:** Make sure the module is enabled in the Uranium menu and check its placement in the HUD Editor.
- **Bug reports:** Open an issue in this repository with your Minecraft version, LeviLauncher version, and `UraniumClient.log`.

## Credits

- **Author:** Lavish Thakur ([Thakurlavish0](https://github.com/Thakurlavish0))
- **UI Inspiration & Components:** LumaUI (MIT License)

## License

- **Uranium Client:** All Rights Reserved (closed-source binary distribution). Do not redistribute modified binaries without permission.
- **LumaUI components:** MIT License.
