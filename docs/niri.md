# niri

[返回 README](../README.md) · [编译与运行](build.md) · [English](niri.en.md)

## 快捷键

在 niri 配置中加入以下绑定，把程序路径换成实际路径：

```kdl
binds {
    Mod+Escape allow-inhibiting=false { spawn "/absolute/path/to/HyprEndfield" "--toggle"; }
}
```

`allow-inhibiting=false` 让开关 HUD 的绑定在快捷键受到抑制时仍然有效。已占用这个组合键时，可改成其他组合。需要在 HUD 内使用的截图等快捷键，也按需设置这个属性。见 [niri 快捷键文档](https://niri-wm.github.io/niri/Configuration%3A-Key-Bindings.html)。

当前集成会在 HUD 获得焦点后调用 `toggle-keyboard-shortcuts-inhibit`，隐藏时再次调用。它作用于当前获得焦点的界面；若焦点已移到别处，快捷键状态需要单独核对，不能把这个切换命令当成明确的「开启」或「关闭」。

## 背景模糊

支持 `background-effect` 的 niri 版本可以添加：

```kdl
layer-rule {
    match namespace="^hyprendfield$"
    background-effect {
        xray false
        blur true
    }
}
```

[niri 文档](https://niri-wm.github.io/niri/Configuration%3A-Layer-Rules.html)将这项功能标为 26.04 起支持。旧版本需要省略这段配置。HUD 的「模糊程度」滑块暂不控制合成器。

这里精确匹配 `hyprendfield`，不会给低功耗模式使用的 `hyprendfield-low-power` 图层添加模糊。

[Hyprland](hyprland.md) · [KDE Plasma / KWin](kde.md) · [组件地图](components.md)
