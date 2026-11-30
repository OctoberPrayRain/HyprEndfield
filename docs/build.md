# 编译与运行

[返回 README](../README.md) · [English](build.en.md)

## 依赖

需要 CMake 3.25+、C++20 编译器、Qt 6.8+、LayerShellQt、libpulse、libvterm 0.3.3+、Wayland、libsecret、PAM、libzip 和 GIO。Qt 组件及 pkg-config 名称以 [CMakeLists.txt](../CMakeLists.txt) 为准。

Arch Linux 的基础依赖：

```bash
sudo pacman -S --needed base-devel cmake ninja pkgconf \
  qt6-base qt6-declarative qt6-wayland qt6-shadertools \
  qt6-multimedia qt6-websockets qt6-webengine qt6-imageformats \
  layer-shell-qt libpulse libvterm wayland libsecret pam libzip glib2
```

KDE 集成使用两个独立的可选依赖：

- `KF6GlobalAccel`（Arch：`kglobalaccel`）：在 KDE 会话中注册全局快捷键。
- `KF6Service`（Arch：`kservice`）：提供「KDE 应用菜单」分类来源。

缺少这些库仍可编译，应用分类默认使用 GIO。安装可选依赖后，需要重新执行 CMake 配置和编译。

其他发行版按 CMake 中的版本要求和库名安装对应开发包，通常无需改动业务代码。项目目前没有维护 DEB、RPM、AUR 或 Flatpak 包。

## 编译与启动

在仓库根目录执行：

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF
cmake --build build --target hyprendfield -j2
./build/bin/HyprEndfield --background
./build/bin/HyprEndfield --toggle
```

`--background` 启动后保持隐藏，`--toggle` 打开或关闭 HUD；还支持 `--show`、`--hide` 和 `--quit`。后续命令会通过单实例通信发送给正在运行的进程。

快捷键配置见 [Hyprland](hyprland.md)、[niri](niri.md) 或 [KDE Plasma / KWin](kde.md)。系统设置中的「登录时启动」会创建应用自己的自动启动项。

## Wayland 协议文件

编译需要 `wayland-scanner` 和两份 data-control 协议文件。仓库附带 [ext-data-control-v1.xml](../protocols/ext-data-control-v1.xml)，wlr 协议文件由系统提供。

文件位于非标准路径时，在 CMake 配置命令中加入对应参数：

```text
-DWLR_DATA_CONTROL_PROTOCOL=/absolute/path/to/wlr-data-control-unstable-v1.xml
-DEXT_DATA_CONTROL_PROTOCOL=/absolute/path/to/ext-data-control-v1.xml
```

剪贴板运行时优先尝试 wlr-data-control，再尝试 ext-data-control，不需要按桌面手动选择。

## 按功能安装的软件

- 视频功能：FFmpeg、ffprobe 和 ffmpegthumbnailer。
- 当前播放：SPlayer；歌词需要开启它的 WebSocket 服务。
- 存储页面：默认使用 Dolphin。
- 部分文件粘贴操作：`wl-paste`。
- 账号凭据和档案库：桌面提供的 Secret Service。
- 终端图标：已安装的 Nerd Font；程序只选择字体，不负责安装。

[功能限制与数据位置](usage.md) · [更换默认软件](components.md#适配入口)
