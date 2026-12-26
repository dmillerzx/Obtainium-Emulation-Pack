# RP5 & Native Android Port Obtainium Pack

<p align="center">
  <a href="https://github.com/dmillerzx/Obtainium-Emulation-Pack/releases/latest">
    <img src="https://img.shields.io/github/v/release/dmillerzx/Obtainium-Emulation-Pack?label=Pack%20Release&color=brightgreen&style=for-the-badge" alt="Pack Release">
  </a>
  <img src="https://img.shields.io/badge/Android-13%20(Retroid%20Pocket%205)-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 13 (Retroid Pocket 5)">
  <a href="obtainium-emulation-pack-latest.json">
    <img src="https://img.shields.io/badge/Tracked%20Apps-34%20(Emulators%20%2B%20Ports)-blueviolet?style=for-the-badge" alt="Tracked Apps: 34">
  </a>
  <a href="https://github.com/ImranR98/Obtainium">
    <img src="https://img.shields.io/badge/Obtainium-JSON%20Import-6A5ACD?style=for-the-badge" alt="Obtainium JSON Import">
  </a>
  <a href="https://github.com/dmillerzx/Obtainium-Emulation-Pack/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/dmillerzx/Obtainium-Emulation-Pack?style=for-the-badge&color=lightgrey" alt="License">
  </a>
  <a href="https://github.com/sponsors/dmillerzx">
    <img src="https://img.shields.io/badge/Sponsor-%40dmillerzx-pink?style=for-the-badge&logo=githubsponsors" alt="Sponsor @dmillerzx">
  </a>
  <a href="https://github.com/dmillerzx/Obtainium-Emulation-Pack/issues">
    <img src="https://img.shields.io/github/issues/dmillerzx/Obtainium-Emulation-Pack?style=for-the-badge&color=orange" alt="GitHub Issues">
  </a>
  <a href="https://github.com/dmillerzx/Obtainium-Emulation-Pack/releases">
    <img src="https://img.shields.io/github/downloads/dmillerzx/Obtainium-Emulation-Pack/total?style=for-the-badge&color=teal" alt="Total Downloads">
  </a>
</p>

A curated [Obtainium](https://github.com/ImranR98/Obtainium) import configuration built specifically for the **Retroid Pocket 5 (Snapdragon 865 / Adreno 650)** and similar ARM64 Android handhelds.

Unlike generic emulator-only packs, this manifest pairs **standalone emulators & frontends** with **native ARM64 Android recompilations and source ports** — pre-configured with exact `arm64-v8a` / Android 13 regex asset filters so Obtainium tracks and updates every APK straight from its upstream GitHub release.

> [!IMPORTANT]
> All tracked APKs are fetched directly from their respective upstream developer releases. No copyrighted ROMs, BIOS, or game assets are hosted or bundled.

---

## Update Architecture

```mermaid
flowchart LR
    PS["Google Play Store (Dolphin, DuckStation)"] --> RP5["Retroid Pocket 5 (Android 13)"]
    OB["Obtainium Pack (34 Apps via GitHub & HTML)"] --> RP5
    WK["Manual / Weekly Fallback (Patreon & Custom Builds)"] --> RP5
    RP5 --> ES["ES-DE Frontend"]
```

---

## Quick Start

1. Install the latest `app-arm64-v8a-release.apk` from [ImranR98/Obtainium](https://github.com/ImranR98/Obtainium/releases/latest).
2. Download [`obtainium-emulation-pack-latest.json`](https://github.com/dmillerzx/Obtainium-Emulation-Pack/releases/latest/download/obtainium-emulation-pack-latest.json).
3. Open Obtainium -> **Import/Export** -> **Obtainium Import** and select the downloaded JSON file.

> [!TIP]
> If an upstream developer rotates their APK signing certificate between releases, back up `/sdcard/Android/data/<package_id>/files/` before uninstalling the old APK and installing the new release.

> **Companion Toolkit:** Full ADB provisioning, controller configs, Turnip driver notes, and save backups live in [dmillerzx/handheld-antigravity-toolkit](https://github.com/dmillerzx/handheld-antigravity-toolkit).

---

## What's Included (34 Apps)

### Native ARM64 Recompilations & Source Ports (Maintained Downstream)

| App | Package ID | Repository | Notes |
| :--- | :--- | :--- | :--- |
| **OutRun 2006: Coast 2 Coast** | `org.outrun2.c2c` | [dmillerzx/outrun2-decomp](https://github.com/dmillerzx/outrun2-decomp) | SDL2 + Vulkan, 1080p 60 FPS |
| **SymphonyRecomp Ultimate** | `com.blacklabelhq.sotn` | [dmillerzx/SymphonyRecomp-Ultimate-Android](https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android) | SotN Ultimate v1.5, widescreen, GLES 3.0 |
| **Diddy Kong Racing Recompiled (DKR-R)** | `io.github.thatguymcd.dkrr.preview` | [dmillerzx/DKR-R](https://github.com/dmillerzx/DKR-R) | RT64 Vulkan, Track Lab, rollback netplay |
| **Banjo-Kazooie Recompiled** | `com.aure.banjorecomp` | [dmillerzx/BanjoRecomp-Android](https://github.com/dmillerzx/BanjoRecomp-Android) | RT64 Vulkan, AdrenoTools Turnip loader, device-motor rumble |
| **SSX 3** | `com.douglashalse.ssx3` | [dmillerzx/SSX3RecompAndroid](https://github.com/dmillerzx/SSX3RecompAndroid) | Bundled Mesa Turnip v26.0.0 R8 / Vulkan 1.1, 1080p 60 FPS |
| **TimeSplitters Collection** *(Very Early Alpha)* | `org.tscollection.app` | [dmillerzx/timesplitters-collection](https://github.com/dmillerzx/timesplitters-collection) | Developer preview (shell APK, PC cross-compile required); Adreno 650 Vulkan |

<details>
<summary><strong>Additional Community Native Ports (16)</strong></summary>

- **N64 & Wii / GameCube**: *Mario Kart 64 (SpaghettiKart)*, *Star Fox 64 (Starship)*, *Perfect Dark*, *Ship of Harkinian (OoT)*, *2 Ship 2 Harkinian (MM)*, *Donkey Kong 64 Recompiled*, *The Legend of Zelda: Twilight Princess (Dusklight)*
- **GBA / SNES / Xbox / Classic PC & Fangames**: *Zelda 3 (A Link to the Past)*, *Final Fantasy Tactics Advance Recompiled*, *The Legend of Zelda: The Minish Cap (Project Picori)*, *Golden Sun Recompiled*, *Halo: Combat Evolved*, *Sonic Robo Blast 2 (SRB2)*, *Sonic 3 A.I.R.*, *Apotris*, *Space Cadet 3D Pinball*

</details>

<details>
<summary><strong>Emulators, Frontends & Utilities (12)</strong></summary>

- **Emulators**: *ARM SX2* (`13-armv8.2-sdk33` filter), *NetherSX2*, *Azahar* (`vanilla` filter), *Flycast*, *RetroArch (AArch64)*, *PPSSPP*, *Vita3K*, *hakuX*
- **Frontends & Utilities**: *Daijishō*, *DroidDeck*, *OdinTools*, *Obtainium*

</details>

---

## Attributions

- Built for [Obtainium](https://github.com/ImranR98/Obtainium) by ImranR98.
- Originally forked from [RJNY/Obtainium-Emulation-Pack](https://github.com/RJNY/Obtainium-Emulation-Pack) and rewritten around the Retroid Pocket 5 native port & emulation stack.

---

## Support

If this project has been useful to you, you can support ongoing development on [GitHub Sponsors](https://github.com/sponsors/dmillerzx), [Ko-fi](https://ko-fi.com/dmillerzx), or [Buy Me a Coffee](https://buymeacoffee.com/dmillerzx). Totally optional—everything stays free and open source.
