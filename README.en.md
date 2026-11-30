# HyprEndfield

[简体中文](README.md) · English

HyprEndfield ports the HUD interface of [EndfieldHUD](https://github.com/DDDuoDuo/EndfieldHUD) to Linux using C++20, Qt 6 / QML and LayerShellQt. The dial, cards and animations follow the original project as closely as possible, including its layered 3D dial assets.

Development and daily use are on Arch Linux + Hyprland. Wayland support for niri and KDE Plasma / KWin has also been merged. The repository provides source code only. Issues and PRs from Linux users are welcome.

<img width="2560" height="1440" alt="HyprEndfield HUD" src="https://github.com/user-attachments/assets/2b3e0c09-18b4-426d-b2cf-ec177305d778" />

## Features

- A 3D dial, opening and closing animations, parallax, themes, scaling, a clock and module ordering.
- Notes, video notes, to-dos, clipboard history, a file shelf, archive, reader, calendar and embedded terminal.
- Browsing and launching installed applications by category, using desktop files by default with optional KDE application menu support at build time.
- SPlayer playback controls and lyrics, audio devices and per-app volume.
- Image and video editing, full-screen projection, drawing, image placement and video playback.
- Storage, activity monitor, battery, facility alerts and focus timers.
- Game account linking, sanity information, game or custom Linux profile cards, “OrbiPom! MERGE!” and an event log.

The map module has been removed. See [Usage](docs/usage.en.md) for limitations and data locations.

## Documentation

- [Building and running](docs/build.en.md): dependencies, build commands, startup and other distributions.
- Desktop setup: [Hyprland](docs/hyprland.en.md) · [niri](docs/niri.en.md) · [KDE Plasma / KWin](docs/kde.en.md).
- [Usage](docs/usage.en.md): application categories, existing shortcuts, limitations and data locations.
- [Component map and adaptation](docs/components.en.md): code locations by feature and entry points for other desktops or software.

## Origin and licensing

The EndfieldHUD reference commit is [`e9a6bdc2`](https://github.com/DDDuoDuo/EndfieldHUD/tree/e9a6bdc2fe468008c830132715998161f002b902). See the [upstream Chinese README](https://github.com/DDDuoDuo/EndfieldHUD/blob/e9a6bdc2fe468008c830132715998161f002b902/README.zh-CN.md) for the original project.

Licenses: [LICENSE](LICENSE), [ported code](src/endfield/LICENSE), [upstream assets](assets/settings/EndfieldHUD-LICENSE), [Matter.js](assets/orbipom/Matter-LICENSE.txt) and [HarmonyOS Sans](assets/fonts/HarmonyOS-Sans-LICENSE.txt). This is an unofficial fan port; game assets, trademarks and third-party resources belong to their respective owners.
