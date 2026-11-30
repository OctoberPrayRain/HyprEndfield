# KDE Plasma / KWin

[返回 README](../README.md) · [编译与运行](build.md) · [English](kde.en.md)

使用 Wayland 会话。KDE 适配包括 ext-data-control 剪贴板和可选的 KGlobalAccel 全局快捷键；[PR #5](https://github.com/OctoberPrayRain/HyprEndfield/pull/5) 的提交者在 Plasma / KWin 6.8.3 上验证过。

## 打开与关闭 HUD

编译时找到 `KF6GlobalAccel` 后，程序在 KDE 会话中注册 **Alt + Esc**，可以在系统设置的快捷键页面修改。先启动 HyprEndfield，或启用 HUD 系统设置里的「登录时启动」。

没有编译这个可选依赖时，在桌面的快捷键设置中自行绑定：

```text
/absolute/path/to/HyprEndfield --toggle
```

把路径换成实际二进制文件。KDE 不需要配置 Hyprland 子键位或 niri 的快捷键抑制。

## 应用分类

所有桌面默认使用 GIO 读取 `.desktop` 分类。编译时找到 `KF6Service` 后，HUD 的「系统 → 应用程序 → 分类来源」会增加「KDE 应用菜单」。

两项 KDE 依赖互相独立：全局快捷键可用，不代表应用菜单支持也已编译进去。安装 `kservice` 后需要重新配置和编译。

「首页分类」可选择全部、常用或具体类别。「常用应用程序」读取已有的 KDE 全局收藏，不统计本程序中的启动次数。没有收藏时列表为空，详见[使用说明](usage.md#应用程序)。

## 剪贴板与显示

KWin 的剪贴板通过 ext-data-control 接入，程序自动选择，不依赖 CopyQ。

当前代码没有为 KWin 设置专用的模糊规则，「模糊程度」滑块也暂不生效。活动监视器没有 KWin 窗口列表接口，会按进程信息识别应用。

打包用的桌面启动项见 [packaging/hyprendfield.desktop](../packaging/hyprendfield.desktop)。它的路径是 `/usr/bin/HyprEndfield`；自定义安装位置时需要相应修改，目前 CMake 只安装程序文件。

[Hyprland](hyprland.md) · [niri](niri.md) · [组件地图](components.md)
