<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/denialwm/.github/main/profile/assets/denial-lockup-dark.svg">
    <img alt="Denial" src="https://raw.githubusercontent.com/denialwm/.github/main/profile/assets/denial-lockup.svg" width="440">
  </picture>
</p>

<p align="center"><strong>Limits are a hint. We didn't take it.</strong></p>

<p align="center">
  <a href="https://denialwm.org">Website</a> ·
  <a href="https://manual.denialwm.org/">Manual</a> ·
  <a href="https://manual.denialwm.org/docs/install-on-a-phone/">Install on a phone</a> ·
  <a href="https://discord.gg/4Fjjg3Q55r">Discord</a> ·
  <a href="https://sponsor.denialwm.org/en">Sponsor</a>
</p>

Denial started as a Wayland compositor. We got a little carried away.

This organization now holds a whole operating system for phones and tablets,
from the kernel up to the apps, and a desktop you can install on Arch, Debian,
Ubuntu, Fedora or NixOS today. Android apps run in their own Linux windows.
Steam runs on a Snapdragon tablet.

<p align="center">
  <img src="https://raw.githubusercontent.com/denialwm/.github/main/profile/assets/pad-endfield.webp" width="760" alt="Arknights: Endfield, Arknights and htop tiled on a OnePlus Pad 4 running Denial">
  <br>
  <em>Arknights: Endfield, Arknights and htop, tiled on a OnePlus Pad 4.<br>
  Kernel from Perpetua, services from Phonewave, desktop by Denial, both games in Droidloom.</em>
</p>

## How it fits together

```mermaid
flowchart TB
    apps["<b>denial-apps</b><br/>Settings · Messages · Calls · Camera · Packages"]
    droidloom["<b>Droidloom</b><br/>Android apps in Wayland windows"]
    gaming["<b>denial-gaming</b><br/>Steam and Windows games on ARM"]
    plugins["<b>denial-plugins</b><br/>taskbar, window frames, widgets"]
    denial["<b>Denial</b><br/>compositor, desktop shell and phone shell"]
    phonewave["<b>Phonewave</b><br/>modem, fingerprint, camera, audio services<br/>and the phone image"]
    perpetua["<b>linux-perpetua</b><br/>mainline Linux for 21 phones and tablets"]

    apps --> denial
    droidloom --> denial
    gaming --> denial
    plugins --> denial
    denial --> phonewave
    phonewave --> perpetua
```

On a PC, install Denial and Droidloom from your distribution's packages and
keep your own kernel. On a phone, the Phonewave image puts the whole stack on
the device in one flash.

## Denial

A desktop and a phone shell in one program. Lock screen, notifications,
launcher, Polkit prompts, screenshots, screen sharing and the on-screen
keyboard are built in, so there is no ten-package glue stack to assemble.

- Stacking, tiling and scrolling tiling layouts on the same desktop.
- Stagecraft, our own Vulkan renderer, draws the shell, real glass and every
  client window in a single pass.
- Direct scanout for fullscreen games and video, refresh rate switching
  without a modeset, 10-bit output, PQ HDR and 3D LUTs per app.
- Plug a phone into a monitor and the phone keeps its touch shell while the
  monitor runs the full desktop. Apps move between the two.
- Settings you configure with a mouse, written in GPUI. Shell plugins in Dart.

<p align="center">
  <img src="https://raw.githubusercontent.com/denialwm/.github/main/profile/assets/glass-dashboard.webp" width="760" alt="Denial desktop with a translucent dashboard and an audio visualizer">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/denialwm/.github/main/profile/assets/mobile-home.webp" width="200" alt="Denial on a phone: home screen">
  <img src="https://raw.githubusercontent.com/denialwm/.github/main/profile/assets/mobile-quick-settings.webp" width="200" alt="Denial on a phone: quick settings">
  <img src="https://raw.githubusercontent.com/denialwm/.github/main/profile/assets/mobile-lock.webp" width="200" alt="Denial on a phone: lock screen">
</p>

[denial](https://github.com/denialwm/denial) ·
[Releases](https://github.com/denialwm/denial/releases) ·
[Install](https://github.com/denialwm/denial#install) ·
[Denial Mobile](https://denialwm.org/mobile.html)

## Droidloom

Android 17 apps in their own Wayland windows, on Denial or any other
compositor. Android's own userspace (ART, Binder, system_server) runs on your
Linux kernel in its own namespaces, so its apps show up in `htop` next to
everything else.

- Boots in about a second on a desktop PC and about five on a phone.
- GPU acceleration on AMD and Intel through Mesa, and on NVIDIA through GPU
  forwarding.
- ARM64-only games on x86_64 through [Teto](https://github.com/denialwm/teto),
  our translator based on Android's Berberis.
- Your clipboard, notifications, files, audio, fingerprint reader and lock
  screen, shared with Android.

<p align="center">
  <img src="https://raw.githubusercontent.com/denialwm/.github/main/profile/assets/desktop-teto.webp" width="760" alt="Brawl Stars, Neverness to Everness and Clash of Clans in their own windows on an x86_64 Linux desktop">
  <br>
  <em>Three ARM64 games on an x86_64 desktop, translated by Teto.</em>
</p>

[droidloom](https://github.com/denialwm/droidloom) ·
[Latest release](https://github.com/denialwm/droidloom/releases/latest) ·
[Install](https://github.com/denialwm/droidloom#install-the-preview)

## Phones: Perpetua and Phonewave

[linux-perpetua](https://github.com/denialwm/linux-perpetua) is mainline Linux
7.3 for phones and tablets that ship with an Android bootloader. The stock
bootloader stays as it is and loads our kernel, which swaps in its own device
tree at boot. Flash the stock boot image back and Android returns.

[Phonewave](https://github.com/denialwm/phonewave) is what a phone needs above
the kernel: `dmail`, our modem service for SIM, calls, SMS and mobile data;
fingerprint drivers; haptics; call audio; UnifiedPush; a lock screen that cuts
the wallpaper's subject out and puts the clock behind it. It also builds the
phone image, the same system on every phone with a boot image per device.

<details>
<summary><strong>The 21 devices in Perpetua</strong></summary>

| Device | SoC |
|---|---|
| ASUS Zenfone 9 | Snapdragon SM8475 |
| DOOGEE T20 Mini | Unisoc UMS9230 |
| Google Pixel 5a | Snapdragon SM7250 |
| Google Pixel 6 | Google Tensor GS101 |
| Lenovo Idea Tab Pro | MediaTek MT6897 |
| Motorola Edge 40 Pro | Snapdragon SM8550 |
| Motorola Edge 70 | Snapdragon Eliza |
| Motorola Moto G42 | Snapdragon SM6225 |
| Nothing Phone (2) | Snapdragon SM8475 |
| Nubia RedMagic 11 Pro | Snapdragon SM8850 |
| OnePlus 9 | Snapdragon SM8350 |
| OnePlus 12R | Snapdragon SM8550 |
| OnePlus 15 | Snapdragon SM8850 |
| OnePlus Nord CE 2 5G | MediaTek MT6877 |
| OnePlus Pad 3 | Snapdragon SM8750 |
| OnePlus Pad 4 | Snapdragon SM8850 |
| Samsung Galaxy Tab S7 FE 5G | Snapdragon SM7225 |
| Xiaomi 11T Pro | Snapdragon SM8350 |
| Xiaomi 17 | Snapdragon SM8850 |
| Xiaomi Redmi Note 7 | Snapdragon SDM660 |
| Xiaomi Redmi Note 11 Pro+ 5G | MediaTek MT6877 |

What works on each one, and when it was last tested:
[FEATURES.md](https://github.com/denialwm/phonewave/blob/main/FEATURES.md).

</details>

Ten of those 21 were brought up by people who had the phone on their desk and
sent a pull request: the OnePlus 15, OnePlus 9 and OnePlus Pad 3, the Pixel 5a
and Pixel 6, the Zenfone 9, the Galaxy Tab S7 FE, the Moto G42, the Edge 40 Pro
and the Nothing Phone (2).
How a device goes in is in Perpetua's
[CONTRIBUTING.md](https://github.com/denialwm/linux-perpetua/blob/perpetua/v7.3/.github/CONTRIBUTING.md).

## Apps, games and plugins

[denial-apps](https://github.com/denialwm/denial-apps) holds the native apps,
written in Rust with [our fork of GPUI](https://github.com/denialwm/gpui):
Settings and Welcome, Messages and Calls on `dmail`, a Camera with its own raw
pipeline, Packages for pacman with AppStream names and icons, and Sensors.

[denial-gaming](https://github.com/denialwm/denial-gaming) packages FEX,
ARM64EC Wine, DXVK, vkd3d-proton and Valve's ARM64 Steam client for Arch Linux
ARM. A Direct3D 12 test runs at 119 fps on the OnePlus Pad 4, and AION 2 runs
there with FSR 4 upscaling and frame generation on the Snapdragon's NPU.

[denial-plugins](https://github.com/denialwm/denial-plugins) is a catalog of
Dart plugins you install from Denial's Plugins app: a taskbar, Windows-style
window frames, and small examples of quick settings tiles, launcher results
and lock screen widgets to copy from.

## Where to go

| You want to | Go to |
|---|---|
| Install Denial on a PC | [The manual](https://manual.denialwm.org/) |
| Put Denial on a phone | [Install on a phone](https://manual.denialwm.org/docs/install-on-a-phone/) |
| Check what works on your phone | [Phonewave FEATURES.md](https://github.com/denialwm/phonewave/blob/main/FEATURES.md) |
| Report something wrong in the desktop or the phone shell | [Denial issues](https://github.com/denialwm/denial/issues) |
| Report an Android app that misbehaves | [Droidloom issues](https://github.com/denialwm/droidloom/issues) |
| Bring up a new phone, or fix a driver | [linux-perpetua pull requests](https://github.com/denialwm/linux-perpetua/pulls) |
| Add or fix a device service | [Phonewave pull requests](https://github.com/denialwm/phonewave/pulls) |
| Write a shell plugin | [denial-plugins](https://github.com/denialwm/denial-plugins/blob/main/docs/DEVELOPMENT.md) |
| Talk to us | [Discord](https://discord.gg/4Fjjg3Q55r) |

We also keep the forks the stack is built on:
[flutter](https://github.com/denialwm/flutter), the engine Denial's shell runs on;
[gpui](https://github.com/denialwm/gpui) and
[gpui-touch](https://github.com/denialwm/gpui-touch), the toolkit for the apps;
and [teto](https://github.com/denialwm/teto), Droidloom's ARM64 translator.

<p align="center"><sub>Denial™ and the Denial logo are trademarks of Doctor Logix.
<a href="https://github.com/denialwm/denial/blob/main/TRADEMARKS.md">Trademark policy</a></sub></p>
