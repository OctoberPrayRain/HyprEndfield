# HyprEndfield

[English](README.en.md) · 简体中文

HyprEndfield 把 [EndfieldHUD](https://github.com/DDDuoDuo/EndfieldHUD) 的 HUD 界面移植到 Linux，使用 C++20、Qt 6 / QML 和 LayerShellQt。表盘、卡片和动画尽量沿用原项目，主表盘使用原始分层三维资源。

日常开发环境是 Arch Linux + Hyprland，已合入 niri 和 KDE Plasma / KWin 的 Wayland 适配。目前只提供源码，欢迎 Linux 用户提交 Issue 和 PR。

<img width="2560" height="1440" alt="HyprEndfield HUD" src="https://github.com/user-attachments/assets/2b3e0c09-18b4-426d-b2cf-ec177305d778" />

## 主要功能

- 三维表盘、展开和收起动画、视差、主题、缩放、时钟和模块排序。
- 便笺、视频便笺、待办、剪贴板、文件暂存架、档案库、阅读器、日历和内置终端。
- 按类别浏览和启动已安装应用；默认读取桌面文件，也可在编译时加入 KDE 应用菜单支持。
- SPlayer 播放控制与歌词、音频设备和应用音量。
- 图片与视频加工、全屏投影、绘图、图片插入和视频播放。
- 存储、活动监视器、电池、设施警报和专注计时。
- 游戏账号绑定、理智信息、游戏名片或 Linux 自定义名片、“融合！山团团！”和事件日志。

地图模块已移除。功能限制和数据位置见[使用说明](docs/usage.md)。

## 文档

- [编译与运行](docs/build.md)：依赖、构建命令、启动方式和其他发行版。
- 桌面配置：[Hyprland](docs/hyprland.md) · [niri](docs/niri.md) · [KDE Plasma / KWin](docs/kde.md)。
- [使用说明](docs/usage.md)：应用分类、已有快捷方式、功能限制和数据位置。
- [组件地图与适配入口](docs/components.md)：按功能查找代码，以及更换桌面或默认软件的入口。

## 来源与许可

EndfieldHUD 的参考提交为 [`e9a6bdc2`](https://github.com/DDDuoDuo/EndfieldHUD/tree/e9a6bdc2fe468008c830132715998161f002b902)，原版介绍见[上游中文说明](https://github.com/DDDuoDuo/EndfieldHUD/blob/e9a6bdc2fe468008c830132715998161f002b902/README.zh-CN.md)。

许可见 [LICENSE](LICENSE)、[移植代码许可](src/endfield/LICENSE)、[原项目资源许可](assets/settings/EndfieldHUD-LICENSE)、[Matter.js](assets/orbipom/Matter-LICENSE.txt) 和 [HarmonyOS Sans](assets/fonts/HarmonyOS-Sans-LICENSE.txt)。本项目是非官方同人移植，游戏素材、商标和第三方资源归各自权利人所有。
