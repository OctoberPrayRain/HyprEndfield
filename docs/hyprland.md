# Hyprland

[返回 README](../README.md) · [编译与运行](build.md) · [English](hyprland.en.md)

## 快捷键

当前集成使用 `hyprctl eval` 和 Lua 配置。把下面的程序路径换成实际路径，再加入 `hyprland.lua`：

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

**Super + Esc** 打开或关闭 HUD。HUD 显示时进入 `hyprendfield` 子键位，隐藏时恢复普通键位。需要继续使用的截图等快捷键也要在子键位中登记；示例的截图命令依赖 Hyprshot，可替换成自己的工具。

HUD 打开时会请求键盘焦点。单独 Escape 留给组件内部操作，点击背景不会关闭 HUD。

旧版 Hyprland 的 hyprlang 配置不能直接使用这份 Lua 示例，当前子键位控制也依赖 `hyprctl eval`。语法见 [Hyprland 快捷键文档](https://wiki.hypr.land/0.55.0/configuring/basics/binds/)。

## 背景模糊

```lua
hl.layer_rule({
    name = "hyprendfield-frosted-background",
    match = { namespace = "^hyprendfield$" },
    blur = true,
    ignore_alpha = 0.1,
})
```

实际模糊由 Hyprland 控制，HUD 的「模糊程度」滑块暂不生效。规则精确匹配 `hyprendfield`，低功耗模式切换到 `hyprendfield-low-power` 后不会命中。见 [Hyprland 图层规则](https://wiki.hypr.land/configuring/core/rules/layer-rules/)。

[niri](niri.md) · [KDE Plasma / KWin](kde.md) · [组件地图](components.md)
