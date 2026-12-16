# 3d-in-2d-android-port
Native Android (ARM64) port starter for Sonic 3D in 2D built with Godot 4.3, real extracted SFX, touch controls, and automated GitHub Actions APK builds.
# Sonic 3D in 2D — Android Native Port (Godot 4.3)

An open-source native Android port starter for **Sonic 3D in 2D** (originally created by Sotaknuck in Clickteam Fusion 2.5), rebuilt in **Godot 4.3** for smooth 60 FPS ARM64 performance without Windows emulation (Winlator/Wine).

## Features
- **Native Android Performance:** Runs directly on `arm64-v8a` and `armeabi-v7a` using Godot's `GL Compatibility` renderer.
- **Original Sound Effects:** Includes all 120 original SFX (`assets/sounds/`) extracted from `Sonic3D2d 1.35.exe` (`Sound_Jump`, `Sound_Spindash`, `Sound_Release`, `Sound_Ring`, `Sound_Spring`, `Sound_Skidding`, etc.).
- **Playable Prototype:** Includes a Title Screen with a **START** button, Sonic 2D movement physics, Spin Dash, collectible Rings, Springs, and on-screen Android touch controls + controller support.
- **Automated APK Builds:** Configured with GitHub Actions (`.github/workflows/build-apk.yml`) to export `sonic3d2d.apk` automatically on every push.

## Build on GitHub
1. Push this repository to GitHub (ensure `project.godot` and `export_presets.cfg` are in the root directory).
2. Open the **Actions** tab and run **Build Android APK** (or trigger it by pushing to `main`/`master`).
3. Download the `sonic3d2d-android-apk` artifact once the workflow completes and install the `.apk` on your Android device.

## Project Status
- [x] Title screen & Start flow
- [x] Core Sonic 2D movement, Jump, Rolling & Spin Dash
- [x] Android touch controls & gamepad input mapping
- [x] All 120 original sound effects integrated
- [ ] Full sprite sheets, tilemaps, zones, and bosses (in progress)

## Credits
- Original fan game **Sonic 3D in 2D** by **Sotaknuck**.
- Sonic the Hedgehog IP belongs to **SEGA**.
