# Usage

[Back to README](../README.en.md) · [Building and running](build.en.md) · [简体中文](usage.md)

## Applications

The former “Add application” entry is now “Applications”. Opening it replaces the right-hand module cards with categories and shows application icons in the center. Clicking an icon hides the HUD and launches the application through GIO. “Back” returns to the previous module.

System → Applications provides:

- **Category source**: “Desktop file categories” by default, using installed applications' `.desktop` information. Builds with `KF6Service` also offer “KDE application menu”.
- **Home category**: all applications by default, or favorites or a specific category.
- **Frequent applications**: existing KDE global favorites, not a launch counter. On desktops without this data, the list can be empty.

Existing shortcut data is retained, and previously added cards still launch their applications. The category launcher replaces the old editor; the current UI no longer offers manual adding, renaming, icon changes or removal of those cards.

## Embedded terminal

The terminal uses the account's default Shell. If it cannot obtain an executable path, it tries `$SHELL`, then `/bin/sh`. It starts the Shell interactively with `-i` and displays the selected Shell name. Fonts are selected from installed candidates. No external Kitty terminal is launched.

## Limitations

- Wayland only, with no X11 backend. Hyprland, niri and KDE Plasma / KWin have integrations; other desktops need compatible layer-shell, clipboard protocols and shortcut setup.
- Now playing recognizes only SPlayer and uses its dedicated lyrics interface.
- The “blur amount” slider is inactive; desktop configuration determines the actual effect.
- Media editing does not support highlights, shadows, video stickers or HDR video export.
- Storage shows capacity only, without file categorization, large-file search, cleanup or partition operations.
- Focus timers continue while the HUD is hidden but are not restored after the application exits.
- Updates only check remote commits; new versions are not downloaded or installed automatically.
- The map module has been removed.

## Data locations

Settings use `$XDG_CONFIG_HOME/HyprEndfield/HyprEndfield.conf`. Component data uses `$XDG_DATA_HOME/HyprEndfield/` and Qt's application data directories. When XDG variables are unset, the usual roots are `~/.config` and `~/.local/share`.

Account credentials and archive password verification records use the desktop's Secret Service. The Linux user password is passed only to PAM for verification. Clipboard history stays in memory and is cleared when the application exits.

[Hyprland](hyprland.en.md) · [niri](niri.en.md) · [KDE Plasma / KWin](kde.en.md) · [Component map](components.en.md)
