# GroupLauncher

macOS-style app groups for the taskbar: pin a group, click it, and a popup with all of its apps slides up above the
taskbar. App for Windows 11.

## Requirements

- Windows 11, x64 (tested). Windows 10 mostly works but is not tested; there, pinning falls back to dragging.

## Install

1. Download `GroupLauncher.exe` from the [latest release](../../releases/latest).
2. Run it. It copies itself to `%LOCALAPPDATA%\Programs\GroupLauncher` (no admin rights needed), adds a **GroupLauncher** entry to the Start menu, and opens the manager.

The exe is not code-signed, so Windows SmartScreen may show "Windows protected your PC" the first time. Click **More info**, then **Run anyway**. The full source is in this repository if you'd rather build it yourself (see below).

## Features

### Popup

- **Opens above the taskbar** with all of the group's apps; click one to start it.
- **Closes on its own:** click outside, press Esc or click the group again.
- **Keyboard:** arrow keys and Enter.
- **Right-click menu:** remove an app, add apps, open the manager or open the group folder.

### Manager

- **Create, rename and delete groups.**
- **Add apps** from a searchable list of everything installed, Microsoft Store apps included, or any file with
  "Browse for a file...".
- **Remove apps** and choose the group's icon.

### Icons

- **Grid icon** made from the group's own app icons.
- **Windows icon:** search the Segoe Fluent Icons by name and put one on one of 10 tile colours.
- **Icon from a file:** any `.ico`, `.dll` or `.exe` icon.
- **Changes show on the taskbar** too.

### Pinning

- **Pin to taskbar** with Windows' own confirmation where the system allows it, otherwise a one-step drag.
- **Start menu:** GroupLauncher and every group get a Start menu entry.

### Fits into Windows

- **Follows Windows:** dark or light mode, accent colour and the "Animation effects" setting.
- **Correct placement on every monitor:** DPI aware per monitor, and the popup stays inside the screen's work area
  wherever the taskbar is.
- **Lightweight:** one ~190 KB exe written in C against the Win32 API. No runtime, no installer, no background
  process: the popup starts when you click a group and closes once you have picked an app.
- **Groups are plain folders** of shortcuts under `%USERPROFILE%\Groups`, easy to back up or move.
- **Installs itself:** the first start copies it to your user folder (no admin rights needed).

## Usage

1. Open **GroupLauncher** from the Start menu.
2. Click **New group**, type a name, and tick the apps (use the search box).
3. Click **Pin to taskbar** and confirm Windows' prompt.

Click the pinned group to open the popup. Click an app to start it; click outside, press <kbd>Esc</kbd> or click the group again to close it. Arrow keys and <kbd>Enter</kbd> work too.

Right-click inside the popup to remove an app, add apps, open the manager, or open the group folder.

An app that's missing from the list (for example a portable program with no Start menu entry) can be added with **Browse for a file...**, or by putting a shortcut to it in `shell:programs` (press <kbd>Win</kbd>+<kbd>R</kbd> and type that).

## Where things are stored

| What | Where |
|---|---|
| Program | `%LOCALAPPDATA%\Programs\GroupLauncher\GroupLauncher.exe` |
| Generated group icons | `%LOCALAPPDATA%\Programs\GroupLauncher\icons\` |
| Groups (one folder each) | `%USERPROFILE%\Groups\` |
| Start menu entries | `%APPDATA%\Microsoft\Windows\Start Menu\Programs\GroupLauncher.lnk` and `...\Programs\Groups\` |

Each group folder also holds two hidden files: `groupid.txt` (the group's ID for the taskbar) and, if set, `groupicon.txt` (the chosen icon).

## Uninstall

1. Unpin the groups from the taskbar.
2. Delete `%LOCALAPPDATA%\Programs\GroupLauncher`, the Start menu entries listed above, and `%USERPROFILE%\Groups` if you no longer need your groups.

## Known limitations

- **Don't click "Pin to taskbar" for a group that is already pinned.** That rebuilds the icon file the pinned button still uses, and the button turns blank until it is pinned again. To change the icon of a pinned group: unpin it, change the icon, pin it again.
- Icon search uses Microsoft's English icon names.
- The dark context menus use an undocumented Windows setting (also used by apps such as Notepad++). If a Windows update changes it, the menus simply turn light.

## Building from source

You need MinGW-w64 (on Linux/WSL: `gcc-mingw-w64-x86-64`, or MSYS2 on Windows). Then run:

```sh
./build.sh
```

The output is `build/GroupLauncher.exe`. GitHub builds it on every push (Actions tab, artifact `grouplauncher`); releases are made with the Release workflow, which takes the version from `res/app.manifest`. Everything is in `src/grouplauncher.c`; the icon and manifest (per-monitor DPI awareness, common controls v6) are in `res/`.

## License

[GNU General Public License v3.0](LICENSE). You may use, change and share GroupLauncher, but any distributed version, including a modified one, must be released under the GPL-3.0 with its source code.
