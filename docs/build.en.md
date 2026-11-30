# Building and running

[Back to README](../README.en.md) · [简体中文](build.md)

## Dependencies

Requires CMake 3.25+, a C++20 compiler, Qt 6.8+, LayerShellQt, libpulse, libvterm 0.3.3+, Wayland, libsecret, PAM, libzip and GIO. See [CMakeLists.txt](../CMakeLists.txt) for the Qt components and pkg-config names.

Base dependencies on Arch Linux:

```bash
sudo pacman -S --needed base-devel cmake ninja pkgconf \
  qt6-base qt6-declarative qt6-wayland qt6-shadertools \
  qt6-multimedia qt6-websockets qt6-webengine qt6-imageformats \
  layer-shell-qt libpulse libvterm wayland libsecret pam libzip glib2
```

KDE integration uses two independent optional dependencies:

- `KF6GlobalAccel` (Arch: `kglobalaccel`): registers a global shortcut in KDE sessions.
- `KF6Service` (Arch: `kservice`): enables the KDE application menu category source.

The project builds without these libraries and uses GIO for application categories by default. After installing an optional dependency, rerun CMake configuration and rebuild.

On other distributions, install development packages matching the libraries and versions in CMake. This usually requires no application code changes. The project does not currently maintain DEB, RPM, AUR or Flatpak packages.

## Build and start

From the repository root:

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF
cmake --build build --target hyprendfield -j2
./build/bin/HyprEndfield --background
./build/bin/HyprEndfield --toggle
```

`--background` starts the app hidden; `--toggle` opens or closes the HUD. Other options are `--show`, `--hide` and `--quit`. Subsequent commands are forwarded to the running instance.

Configure shortcuts for [Hyprland](hyprland.en.md), [niri](niri.en.md) or [KDE Plasma / KWin](kde.en.md). “Launch at login” in System settings creates an application-owned autostart entry.

## Wayland protocol files

The build needs `wayland-scanner` and both data-control protocol files. The repository includes [ext-data-control-v1.xml](../protocols/ext-data-control-v1.xml); the wlr protocol file comes from the system.

For non-standard locations, add the corresponding options to the CMake configuration command:

```text
-DWLR_DATA_CONTROL_PROTOCOL=/absolute/path/to/wlr-data-control-unstable-v1.xml
-DEXT_DATA_CONTROL_PROTOCOL=/absolute/path/to/ext-data-control-v1.xml
```

At runtime the clipboard tries wlr-data-control first, then ext-data-control. There is no desktop-specific protocol setting to change.

## Software used by individual features

- Video features: FFmpeg, ffprobe and ffmpegthumbnailer.
- Now playing: SPlayer; lyrics require its WebSocket service.
- Storage page: Dolphin by default.
- Some file-paste operations: `wl-paste`.
- Account credentials and archive: a desktop Secret Service.
- Terminal icons: an installed Nerd Font. The application selects fonts but does not install them.

[Limitations and data locations](usage.en.md) · [Replacing default software](components.en.md#adaptation)
