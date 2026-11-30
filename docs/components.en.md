# Component map and adaptation

[Back to README](../README.en.md) · [Building and running](build.en.md) · [简体中文](components.md)

[qml/](../qml/) holds the interface, [src/](../src/) holds data and system features, [assets/](../assets/) holds assets, [shaders/](../shaders/) holds the dial shaders, and [tools/](../tools/) holds the asset import scripts.

## Program and main interface

- Program entry, single instance, tray, component registration and KDE global shortcuts: [src/main.cpp](../src/main.cpp)
- Wayland layer, show/hide, screen selection and desktop integration (Hyprland submap / niri shortcut inhibition): [src/applicationcontroller.cpp](../src/applicationcontroller.cpp), [qml/Main.qml](../qml/Main.qml)
- Dial, menu and page loading: [qml/WatchShell.qml](../qml/WatchShell.qml), [qml/MenuScene.qml](../qml/MenuScene.qml)
- Card and menu geometry: [qml/MenuPlane.qml](../qml/MenuPlane.qml), [qml/MenuCard.qml](../qml/MenuCard.qml), [qml/MenuTile.qml](../qml/MenuTile.qml), [qml/MenuGeometry.js](../qml/MenuGeometry.js)
- 3D dial, camera, materials and shaders: [src/sourcedial.cpp](../src/sourcedial.cpp), [assets/watch-dial/](../assets/watch-dial/), [assets/watch/](../assets/watch/), [shaders/](../shaders/)
- Animation timing: [src/watchanimationcontroller.cpp](../src/watchanimationcontroller.cpp), [assets/watch/clips.json](../assets/watch/clips.json)
- System settings, display settings, module order and translations: [src/settingscontroller.cpp](../src/settingscontroller.cpp), [qml/SystemPage.qml](../qml/SystemPage.qml), [qml/DisplayPage.qml](../qml/DisplayPage.qml), [src/localization_catalog.inc](../src/localization_catalog.inc), [src/localization_status.inc](../src/localization_status.inc)
- MOD numbering: [qml/ModuleNumbering.js](../qml/ModuleNumbering.js)

When adding a component, also check [CMakeLists.txt](../CMakeLists.txt), [src/main.cpp](../src/main.cpp), [MenuScene.qml](../qml/MenuScene.qml), [WatchShell.qml](../qml/WatchShell.qml), `defaultModules()` in [settingscontroller.cpp](../src/settingscontroller.cpp) and [SystemPage.qml](../qml/SystemPage.qml).

## Feature components

- Notes and video notes: [qml/NotesPage.qml](../qml/NotesPage.qml), [qml/NotesWorkspace.qml](../qml/NotesWorkspace.qml), [src/notescontroller.cpp](../src/notescontroller.cpp)
- Clipboard: [qml/ClipboardPage.qml](../qml/ClipboardPage.qml), [src/clipboardcontroller.cpp](../src/clipboardcontroller.cpp)
- File shelf: [qml/FileShelfPage.qml](../qml/FileShelfPage.qml), [src/fileshelfcontroller.cpp](../src/fileshelfcontroller.cpp)
- Archive: [qml/ArchivePage.qml](../qml/ArchivePage.qml), [src/archivecontroller.cpp](../src/archivecontroller.cpp)
- Reader: [qml/ReaderPage.qml](../qml/ReaderPage.qml), [src/readercontroller.cpp](../src/readercontroller.cpp)
- Calendar and focus mode: [qml/CalendarPage.qml](../qml/CalendarPage.qml), [src/calendarcontroller.cpp](../src/calendarcontroller.cpp), [qml/FocusModePage.qml](../qml/FocusModePage.qml), [src/focusmodecontroller.cpp](../src/focusmodecontroller.cpp)
- Quick terminal: [qml/TerminalPage.qml](../qml/TerminalPage.qml), [src/terminalsession.cpp](../src/terminalsession.cpp), [src/terminalview.cpp](../src/terminalview.cpp)
- Now playing and lyrics: [qml/NowPlayingPage.qml](../qml/NowPlayingPage.qml), [src/nowplayingcontroller.cpp](../src/nowplayingcontroller.cpp), [src/splayerlyrics.cpp](../src/splayerlyrics.cpp)
- Volume: [qml/VolumePage.qml](../qml/VolumePage.qml), [src/audiocontroller.cpp](../src/audiocontroller.cpp)
- Media assembly: [qml/MediaAssemblyPage.qml](../qml/MediaAssemblyPage.qml), [src/mediaeditor.cpp](../src/mediaeditor.cpp), [src/mediaengine.cpp](../src/mediaengine.cpp)
- Projection, drawing and dot-matrix background: [qml/ProjectionPage.qml](../qml/ProjectionPage.qml), [qml/ProjectionWorkspace.qml](../qml/ProjectionWorkspace.qml), [src/projectioncanvas.cpp](../src/projectioncanvas.cpp)
- Storage, activity monitor and facility alerts: [qml/StoragePage.qml](../qml/StoragePage.qml), [src/storagecontroller.cpp](../src/storagecontroller.cpp), [qml/ActivityPage.qml](../qml/ActivityPage.qml), [src/activitycollector.cpp](../src/activitycollector.cpp), [src/facilitycontroller.cpp](../src/facilitycontroller.cpp)
- Battery: [qml/BatteryBadge.qml](../qml/BatteryBadge.qml), [src/batterycontroller.cpp](../src/batterycontroller.cpp)
- The two profile cards: [qml/ProfilePage.qml](../qml/ProfilePage.qml), [qml/MenuBadge.qml](../qml/MenuBadge.qml), [qml/GameProfileBadge.qml](../qml/GameProfileBadge.qml), [src/profilecontroller.cpp](../src/profilecontroller.cpp)
- Account linking and sanity: [qml/AccountPage.qml](../qml/AccountPage.qml), [src/accountcontroller.cpp](../src/accountcontroller.cpp), [src/accountlogin.cpp](../src/accountlogin.cpp), `hypergryph_account_*` in [src/endfield/modules/](../src/endfield/modules/)
- “OrbiPom! MERGE!”: [qml/OrbiPomPage.qml](../qml/OrbiPomPage.qml), [src/orbipomcontroller.cpp](../src/orbipomcontroller.cpp), [assets/orbipom/](../assets/orbipom/)
- Event log: [qml/EventLogPage.qml](../qml/EventLogPage.qml), [src/eventlogcontroller.cpp](../src/eventlogcontroller.cpp), [src/endfield/modules/event_log.cpp](../src/endfield/modules/event_log.cpp)
- Application categories, home category and existing shortcuts: [qml/AppShortcutsPage.qml](../qml/AppShortcutsPage.qml), [src/appshortcutscontroller.cpp](../src/appshortcutscontroller.cpp)

## Desktop integration and build

- Layers, focus and Hyprland / niri shortcut handling: [src/applicationcontroller.cpp](../src/applicationcontroller.cpp).
- KDE global shortcuts: the `HAVE_KGLOBALACCEL` branch in [src/main.cpp](../src/main.cpp).
- GIO categories, KDE application menus and favorites: [src/appshortcutscontroller.cpp](../src/appshortcutscontroller.cpp); source and home-category settings: [qml/SystemPage.qml](../qml/SystemPage.qml).
- wlr / ext clipboard backends: [src/clipboardcontroller.cpp](../src/clipboardcontroller.cpp), [protocols/](../protocols/).
- Optional dependencies and protocol generation: [CMakeLists.txt](../CMakeLists.txt); desktop entry: [packaging/](../packaging/).

## Adaptation

For other distributions, see [Building and running](build.en.md) for dependencies and protocol paths. Existing desktop setup is covered in [Hyprland](hyprland.en.md), [niri](niri.en.md) and [KDE Plasma / KWin](kde.en.md).

For another desktop, check the layer, shortcut and clipboard entry points above. Window information lives in [src/activitycollector.cpp](../src/activitycollector.cpp): it currently reads Hyprland and niri window lists, with process information used on other desktops.

To change the default software:

- Music player: [src/nowplayingcontroller.cpp](../src/nowplayingcontroller.cpp); SPlayer lyrics interface: [src/splayerlyrics.cpp](../src/splayerlyrics.cpp).
- File manager (Dolphin by default): [src/storagecontroller.cpp](../src/storagecontroller.cpp), [src/fileshelfcontroller.cpp](../src/fileshelfcontroller.cpp).
- Terminal Shell: [src/terminalsession.cpp](../src/terminalsession.cpp), which selects the account's default Shell; fonts: [src/terminalview.cpp](../src/terminalview.cpp).
- PulseAudio interface, including PipeWire's PulseAudio-compatible service: [src/audiocontroller.cpp](../src/audiocontroller.cpp).
- Distribution text and desktop name on the custom profile card: [qml/MenuBadge.qml](../qml/MenuBadge.qml), `compositorName()` in [src/applicationcontroller.cpp](../src/applicationcontroller.cpp).

See [Usage](usage.en.md) for current limitations.
