# Hyprland

[Back to README](../README.en.md) · [Building and running](build.en.md) · [简体中文](hyprland.md)

## Shortcuts

The current integration uses `hyprctl eval` and Lua configuration. Replace the executable path and add this to `hyprland.lua`:

```lua
local hyprEndfield = "/absolute/path/to/HyprEndfield"

hl.bind("SUPER + ESCAPE", hl.dsp.exec_cmd(hyprEndfield .. " --toggle"))

hl.define_submap("hyprendfield", function()
    hl.bind("SUPER + ESCAPE", function()
        hl.dispatch(hl.dsp.submap("reset"))
        hl.dispatch(hl.dsp.exec_cmd(hyprEndfield .. " --toggle"))
    end)
    hl.bind("PRINT", hl.dsp.exec_cmd("hyprshot -m output"))
    hl.bind("CTRL + ALT + A", hl.dsp.exec_cmd("hyprshot -m region --clipboard-only --silent"))
end)
```

**Super + Esc** opens or closes the HUD. While visible, the HUD enters the `hyprendfield` submap and restores normal bindings when hidden. Register any screenshot or other shortcuts you still need in the submap. The example uses Hyprshot; replace its commands with your own tools if needed.

The HUD requests keyboard focus when opened. Escape is reserved for component interactions, and clicking the background does not close the HUD.

Older hyprlang configurations cannot use this Lua example directly; the current submap integration also depends on `hyprctl eval`. See [Hyprland key bindings](https://wiki.hypr.land/0.55.0/configuring/basics/binds/).

## Background blur

```lua
hl.layer_rule({
    name = "hyprendfield-frosted-background",
    match = { namespace = "^hyprendfield$" },
    blur = true,
    ignore_alpha = 0.1,
})
```

Hyprland controls the actual blur; the HUD's “blur amount” slider is not active yet. The exact `hyprendfield` match excludes the `hyprendfield-low-power` layer used in low-power mode. See [Hyprland layer rules](https://wiki.hypr.land/configuring/core/rules/layer-rules/).

[niri](niri.en.md) · [KDE Plasma / KWin](kde.en.md) · [Component map](components.en.md)
