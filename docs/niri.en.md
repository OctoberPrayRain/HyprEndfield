# niri

[Back to README](../README.en.md) · [Building and running](build.en.md) · [简体中文](niri.md)

## Shortcuts

Add this binding to your niri configuration, replacing the executable path:

```kdl
binds {
    Mod+Escape allow-inhibiting=false { spawn "/absolute/path/to/HyprEndfield" "--toggle"; }
}
```

`allow-inhibiting=false` keeps the HUD toggle available while shortcuts are inhibited. Use another combination if this one is taken. Apply the same property to screenshot or other shortcuts you need while using the HUD. See [niri key bindings](https://niri-wm.github.io/niri/Configuration%3A-Key-Bindings.html).

The current integration calls `toggle-keyboard-shortcuts-inhibit` after the HUD gains focus and calls it again when hiding. This action affects the currently focused surface. If focus has moved elsewhere, check the shortcut state separately; a toggle is not an explicit enable or disable command.

## Background blur

On niri versions supporting `background-effect`, add:

```kdl
layer-rule {
    match namespace="^hyprendfield$"
    background-effect {
        xray false
        blur true
    }
}
```

The [niri documentation](https://niri-wm.github.io/niri/Configuration%3A-Layer-Rules.html) lists this feature as available since 26.04. Omit this block on older versions. The HUD's “blur amount” slider does not currently control compositor blur.

The exact `hyprendfield` match leaves the low-power `hyprendfield-low-power` layer without this blur rule.

[Hyprland](hyprland.en.md) · [KDE Plasma / KWin](kde.en.md) · [Component map](components.en.md)
