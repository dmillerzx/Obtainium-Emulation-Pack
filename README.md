# RP5 & Native Android Port Obtainium Pack

[![Android 13](https://img.shields.io/badge/Android-13_(Retroid_Pocket_5)-3DDC84?logo=android&logoColor=white)](https://github.com/dmillerzx/Obtainium-Emulation-Pack)
[![Apps](https://img.shields.io/badge/Tracked_Apps-32_(Emulators_%2B_21_Native_Ports)-blueviolet)](obtainium-emulation-pack-latest.json)
[![Obtainium](https://img.shields.io/badge/Obtainium-JSON_Import-6A5ACD)](https://github.com/ImranR98/Obtainium)
[![Issues](https://img.shields.io/github/issues/dmillerzx/Obtainium-Emulation-Pack)](https://github.com/dmillerzx/Obtainium-Emulation-Pack/issues)

A curated [Obtainium](https://github.com/ImranR98/Obtainium) import configuration built specifically for the **Retroid Pocket 5 (Snapdragon 865 / Adreno 650)** and similar ARM64 Android handhelds.

Unlike generic emulator-only packs, this manifest pairs **standalone emulators & frontends** with **21 native ARM64 Android recompilations and source ports** — pre-configured with exact rm64-v8a / Android 13 regex asset filters so Obtainium tracks and updates every APK straight from its upstream GitHub release.

---

## Quick Start

1. Install the latest pp-arm64-v8a-release.apk from [ImranR98/Obtainium](https://github.com/ImranR98/Obtainium/releases/latest).
2. Download [obtainium-emulation-pack-latest.json](https://raw.githubusercontent.com/dmillerzx/Obtainium-Emulation-Pack/main/obtainium-emulation-pack-latest.json).
3. Open Obtainium → **Import/Export** → **Obtainium Import** and select the downloaded JSON file.

> **Companion Toolkit:** Full ADB provisioning, controller configs, Turnip driver notes, and save backups live in [dmillerzx/handheld-antigravity-toolkit](https://github.com/dmillerzx/handheld-antigravity-toolkit).

---

## What's Included (30 Apps)

### Native ARM64 Recompilations & Source Ports (Maintained Downstream)

| App | Package ID | Repository | Notes |
| :--- | :--- | :--- | :--- |
| **OutRun 2006: Coast 2 Coast** | org.outrun2.c2c | [dmillerzx/outrun2-decomp](https://github.com/dmillerzx/outrun2-decomp) | SDL2 + OpenGL ES 3.0, 1080p 60 FPS |
| **SymphonyRecomp Ultimate** | com.blacklabelhq.sotn | [dmillerzx/SymphonyRecomp-Ultimate-Android](https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android) | SotN Ultimate v1.4, widescreen, GLES 3.0 |
| **Diddy Kong Racing Recompiled (DKR-R)** | io.github.thatguymcd.dkrr.preview | [dmillerzx/DKR-R](https://github.com/dmillerzx/DKR-R) | RT64 Vulkan, Track Lab, rollback netplay |
| **Banjo-Kazooie Recompiled** | com.aure.banjorecomp | [dmillerzx/BanjoRecomp-Android](https://github.com/dmillerzx/BanjoRecomp-Android) | RT64 Vulkan, AdrenoTools Turnip loader |

### Additional Community Native Ports (17)

- **N64 & Wii / GameCube**: *Mario Kart 64 (SpaghettiKart)*, *Star Fox 64 (Starship)*, *Perfect Dark*, *Ship of Harkinian (OoT)*, *2 Ship 2 Harkinian (MM)*, *Donkey Kong 64 Recompiled*, *The Legend of Zelda: Twilight Princess (Dusklight)*, *DriftDroid (Mario Kart Wii)*, *New Super Mario Bros. Wii Recompiled*
- **GBA / SNES / Classic PC & Fangames**: *Zelda 3 (A Link to the Past)*, *Final Fantasy Tactics Advance Recompiled*, *The Legend of Zelda: The Minish Cap (Project Picori)*, *Halo: Combat Evolved*, *Sonic Robo Blast 2 (SRB2)*, *Sonic 3 A.I.R.*, *Apotris*, *Space Cadet 3D Pinball*

### Emulators, Frontends & Utilities (9)

- **Emulators**: *ARM SX2* (13-armv8.2-sdk33 filter), *NetherSX2*, *Azahar* (anilla filter), *Flycast*, *RetroArch (AArch64)*, *Vita3K*, *hakuX*
- **Frontend & Package Manager**: *Daijishō*, *Obtainium*

---

## Attributions

- Built for [Obtainium](https://github.com/ImranR98/Obtainium) by ImranR98.
- Originally forked from [RJNY/Obtainium-Emulation-Pack](https://github.com/RJNY/Obtainium-Emulation-Pack) and rewritten around the Retroid Pocket 5 native port & emulation stack.
- All tracked APKs are fetched directly from their respective upstream developer releases; no copyrighted ROMs or game files are hosted or bundled.