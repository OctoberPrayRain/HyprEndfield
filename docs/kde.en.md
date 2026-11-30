# KDE Plasma / KWin

[Back to README](../README.en.md) · [Building and running](build.en.md) · [简体中文](kde.md)

Use a Wayland session. KDE support includes ext-data-control clipboard access and an optional KGlobalAccel global shortcut. The contributor of [PR #5](https://github.com/OctoberPrayRain/HyprEndfield/pull/5) reported testing on Plasma / KWin 6.8.3.

## Opening and closing the HUD

When built with `KF6GlobalAccel`, the application registers **Alt + Esc** in KDE sessions. Change it in the desktop's shortcut settings. Start HyprEndfield first, or enable “Launch at login” in the HUD's System settings.

Without this optional dependency, add a desktop shortcut for:

```text
/absolute/path/to/HyprEndfield --toggle
```

Replace the path with the actual executable. KDE does not need a Hyprland submap or niri shortcut inhibition.

## Application categories

All desktops use GIO and `.desktop` categories by default. When built with `KF6Service`, “KDE application menu” becomes available under System → Applications → Category source.

The two KDE dependencies are independent: a working global shortcut does not imply that KDE menu support was compiled in. After installing `kservice`, reconfigure and rebuild.

“Home category” selects all applications, favorites or a specific category. “Frequent applications” reads existing KDE global favorites; it does not count launches from this application. Without favorites the list is empty. See [Usage](usage.en.md#applications).

## Clipboard and display

Clipboard access on KWin uses ext-data-control, selected automatically. CopyQ is not required.

The code does not currently configure KWin-specific blur rules, and the “blur amount” slider remains inactive. The activity monitor has no KWin window-list integration and identifies applications using process information.

A desktop entry for packaging is provided at [packaging/hyprendfield.desktop](../packaging/hyprendfield.desktop). Its executable path is `/usr/bin/HyprEndfield`; adjust it for other installation locations. CMake currently installs only the executable.

[Hyprland](hyprland.en.md) · [niri](niri.en.md) · [Component map](components.en.md)
