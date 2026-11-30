# 组件地图与适配入口

[返回 README](../README.md) · [编译与运行](build.md) · [English](components.en.md)

[qml/](../qml/) 保存界面，[src/](../src/) 保存数据和系统功能，[assets/](../assets/) 保存素材，[shaders/](../shaders/) 保存表盘着色器，[tools/](../tools/) 保存素材导入脚本。

## 程序和主界面

- 程序入口、单实例、托盘、组件注册和 KDE 全局快捷键：[src/main.cpp](../src/main.cpp)
- Wayland 图层、显示隐藏、屏幕选择和桌面集成（Hyprland 子键位 / niri 快捷键抑制）：[src/applicationcontroller.cpp](../src/applicationcontroller.cpp)、[qml/Main.qml](../qml/Main.qml)
- 表盘、菜单和页面装载：[qml/WatchShell.qml](../qml/WatchShell.qml)、[qml/MenuScene.qml](../qml/MenuScene.qml)
- 卡片和菜单几何：[qml/MenuPlane.qml](../qml/MenuPlane.qml)、[qml/MenuCard.qml](../qml/MenuCard.qml)、[qml/MenuTile.qml](../qml/MenuTile.qml)、[qml/MenuGeometry.js](../qml/MenuGeometry.js)
- 三维表盘、相机、材质和着色器：[src/sourcedial.cpp](../src/sourcedial.cpp)、[assets/watch-dial/](../assets/watch-dial/)、[assets/watch/](../assets/watch/)、[shaders/](../shaders/)
- 动画时序：[src/watchanimationcontroller.cpp](../src/watchanimationcontroller.cpp)、[assets/watch/clips.json](../assets/watch/clips.json)
- 系统设置、显示设置、模块顺序和翻译：[src/settingscontroller.cpp](../src/settingscontroller.cpp)、[qml/SystemPage.qml](../qml/SystemPage.qml)、[qml/DisplayPage.qml](../qml/DisplayPage.qml)、[src/localization_catalog.inc](../src/localization_catalog.inc)、[src/localization_status.inc](../src/localization_status.inc)
- MOD 编号：[qml/ModuleNumbering.js](../qml/ModuleNumbering.js)

新增组件时，还要检查 [CMakeLists.txt](../CMakeLists.txt)、[src/main.cpp](../src/main.cpp)、[MenuScene.qml](../qml/MenuScene.qml)、[WatchShell.qml](../qml/WatchShell.qml)、[settingscontroller.cpp](../src/settingscontroller.cpp) 中的 `defaultModules()` 和 [SystemPage.qml](../qml/SystemPage.qml)。

## 功能组件

- 便笺和视频便笺：[qml/NotesPage.qml](../qml/NotesPage.qml)、[qml/NotesWorkspace.qml](../qml/NotesWorkspace.qml)、[src/notescontroller.cpp](../src/notescontroller.cpp)
- 剪贴板：[qml/ClipboardPage.qml](../qml/ClipboardPage.qml)、[src/clipboardcontroller.cpp](../src/clipboardcontroller.cpp)
- 文件暂存架：[qml/FileShelfPage.qml](../qml/FileShelfPage.qml)、[src/fileshelfcontroller.cpp](../src/fileshelfcontroller.cpp)
- 档案库：[qml/ArchivePage.qml](../qml/ArchivePage.qml)、[src/archivecontroller.cpp](../src/archivecontroller.cpp)
- 阅读器：[qml/ReaderPage.qml](../qml/ReaderPage.qml)、[src/readercontroller.cpp](../src/readercontroller.cpp)
- 日历和专注模式：[qml/CalendarPage.qml](../qml/CalendarPage.qml)、[src/calendarcontroller.cpp](../src/calendarcontroller.cpp)、[qml/FocusModePage.qml](../qml/FocusModePage.qml)、[src/focusmodecontroller.cpp](../src/focusmodecontroller.cpp)
- 快捷终端：[qml/TerminalPage.qml](../qml/TerminalPage.qml)、[src/terminalsession.cpp](../src/terminalsession.cpp)、[src/terminalview.cpp](../src/terminalview.cpp)
- 当前播放和歌词：[qml/NowPlayingPage.qml](../qml/NowPlayingPage.qml)、[src/nowplayingcontroller.cpp](../src/nowplayingcontroller.cpp)、[src/splayerlyrics.cpp](../src/splayerlyrics.cpp)
- 音量：[qml/VolumePage.qml](../qml/VolumePage.qml)、[src/audiocontroller.cpp](../src/audiocontroller.cpp)
- 影像加工：[qml/MediaAssemblyPage.qml](../qml/MediaAssemblyPage.qml)、[src/mediaeditor.cpp](../src/mediaeditor.cpp)、[src/mediaengine.cpp](../src/mediaengine.cpp)
- 投影、绘图和点阵背景：[qml/ProjectionPage.qml](../qml/ProjectionPage.qml)、[qml/ProjectionWorkspace.qml](../qml/ProjectionWorkspace.qml)、[src/projectioncanvas.cpp](../src/projectioncanvas.cpp)
- 存储、活动监视器和设施警报：[qml/StoragePage.qml](../qml/StoragePage.qml)、[src/storagecontroller.cpp](../src/storagecontroller.cpp)、[qml/ActivityPage.qml](../qml/ActivityPage.qml)、[src/activitycollector.cpp](../src/activitycollector.cpp)、[src/facilitycontroller.cpp](../src/facilitycontroller.cpp)
- 电池：[qml/BatteryBadge.qml](../qml/BatteryBadge.qml)、[src/batterycontroller.cpp](../src/batterycontroller.cpp)
- 两套个人名片：[qml/ProfilePage.qml](../qml/ProfilePage.qml)、[qml/MenuBadge.qml](../qml/MenuBadge.qml)、[qml/GameProfileBadge.qml](../qml/GameProfileBadge.qml)、[src/profilecontroller.cpp](../src/profilecontroller.cpp)
- 账号绑定和理智信息：[qml/AccountPage.qml](../qml/AccountPage.qml)、[src/accountcontroller.cpp](../src/accountcontroller.cpp)、[src/accountlogin.cpp](../src/accountlogin.cpp)、[src/endfield/modules/](../src/endfield/modules/) 中的 `hypergryph_account_*`
- “融合！山团团！”：[qml/OrbiPomPage.qml](../qml/OrbiPomPage.qml)、[src/orbipomcontroller.cpp](../src/orbipomcontroller.cpp)、[assets/orbipom/](../assets/orbipom/)
- 事件日志：[qml/EventLogPage.qml](../qml/EventLogPage.qml)、[src/eventlogcontroller.cpp](../src/eventlogcontroller.cpp)、[src/endfield/modules/event_log.cpp](../src/endfield/modules/event_log.cpp)
- 应用分类、首页分类和已有快捷方式：[qml/AppShortcutsPage.qml](../qml/AppShortcutsPage.qml)、[src/appshortcutscontroller.cpp](../src/appshortcutscontroller.cpp)

## 桌面集成与构建

- 图层、焦点和 Hyprland / niri 快捷键控制：[src/applicationcontroller.cpp](../src/applicationcontroller.cpp)。
- KDE 全局快捷键：[src/main.cpp](../src/main.cpp) 中的 `HAVE_KGLOBALACCEL` 分支。
- GIO 分类、KDE 应用菜单和收藏：[src/appshortcutscontroller.cpp](../src/appshortcutscontroller.cpp)；分类来源和首页设置：[qml/SystemPage.qml](../qml/SystemPage.qml)。
- wlr / ext 剪贴板后端：[src/clipboardcontroller.cpp](../src/clipboardcontroller.cpp)、[protocols/](../protocols/)。
- 可选依赖和协议生成：[CMakeLists.txt](../CMakeLists.txt)；桌面启动项：[packaging/](../packaging/)。

## 适配入口

其他发行版的依赖和协议路径见[编译与运行](build.md)。已有桌面配置见 [Hyprland](hyprland.md)、[niri](niri.md) 和 [KDE Plasma / KWin](kde.md)。

接入其他桌面时，主要检查上面的图层、快捷键和剪贴板入口。窗口信息在 [src/activitycollector.cpp](../src/activitycollector.cpp)：目前分别读取 Hyprland 和 niri 的窗口列表，其他桌面使用进程信息。

更换默认软件时，对应入口如下：

- 播放器：[src/nowplayingcontroller.cpp](../src/nowplayingcontroller.cpp)；SPlayer 歌词接口：[src/splayerlyrics.cpp](../src/splayerlyrics.cpp)。
- 文件管理器（默认 Dolphin）：[src/storagecontroller.cpp](../src/storagecontroller.cpp)、[src/fileshelfcontroller.cpp](../src/fileshelfcontroller.cpp)。
- 终端 Shell：[src/terminalsession.cpp](../src/terminalsession.cpp)，当前自动选择账户的默认 Shell；字体：[src/terminalview.cpp](../src/terminalview.cpp)。
- PulseAudio 音频接口（也适用于 PipeWire 的 PulseAudio 兼容服务）：[src/audiocontroller.cpp](../src/audiocontroller.cpp)。
- 自定义名片的发行版文字和桌面名称：[qml/MenuBadge.qml](../qml/MenuBadge.qml)、[src/applicationcontroller.cpp](../src/applicationcontroller.cpp) 中的 `compositorName()`。

现有功能的限制见[使用说明](usage.md)。
