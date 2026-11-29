<sub>[README](../README.md) · [User guide](guide.md) · [Microphones](microphones.md) · [Monitors and devices](monitors.md) · [Hotkeys](hotkeys.md) · [Settings, updates and colors](settings.md) · [How it works](how-it-works.md) · [Troubleshooting](troubleshooting.md) · **Running and compiling from source**</sub>

# Running and compiling from source

## Running the script

1. Install [AutoHotkey v2](https://www.autohotkey.com/).
2. Download this repository with **Code → Download ZIP**, or clone it.
3. Run `ScreenAudioRouter.ahk`. The `src` and `res` folders must stay next to it.

> The script and the exe can't run at the same time. If one is running, close it before you start the other.

## Files

```
Screen Audio Router\
├─ ScreenAudioRouter.ahk   main file: run this, compile this (version, colors, theme, startup)
├─ src\
│  ├─ Gui.ahk              main window, Detect / Devices / Replace Device windows
│  ├─ Routing.ahk          routing rules, overrides, window tracking, display and device changes
│  ├─ Audio.ahk            native audio (outputs and microphones), SoundVolumeView fallback, mixer reset
│  ├─ Tray.ahk             tray menu and icons, title-bar menu, notifications
│  ├─ Theme.ahk            drawing of buttons, tables, checkboxes, drop-down lists and frames
│  ├─ Hotkeys.ahk          hotkeys, the capture boxes and the shortcut conflict check
│  ├─ Settings.ahk         INI, backups and resets, debug log, single instance, autostart
│  └─ Update.ahk           update check and notification
└─ res\                    the 9 icons and sor-icons.dll
```

**To compile:**

1. Open **Ahk2Exe**, which comes with AutoHotkey.
2. Choose **only `ScreenAudioRouter.ahk`** as the source. The `src` files and the `res` icons are built into the exe automatically.
3. Choose a 64-bit AutoHotkey v2 base file and compile.

The result needs nothing else, apart from `SoundVolumeView.exe` if you want the fallback.

**Icons** are looked up in this order:

1. built into the exe;
2. `res\sor-icons.dll`;
3. the `.ico` files in `res\`;
4. AutoHotkey's own icon.

## Native audio and SoundVolumeView

Screen Audio Router lists devices and routes apps by talking to Windows directly. If that fails for an app, or you turn **Beta → Native audio** off, it uses NirSoft's free [SoundVolumeView](https://www.nirsoft.net/utils/sound_volume_view.html) instead.

To have that fallback, download `SoundVolumeView.exe` and put it **next to the exe or the `.ahk`**. It is not included in this repository.

**Beta → Compare device IDs with SoundVolumeView** checks that both ways see the same devices.

---

<sub>[README](../README.md) · [User guide](guide.md) · [Microphones](microphones.md) · [Monitors and devices](monitors.md) · [Hotkeys](hotkeys.md) · [Settings, updates and colors](settings.md) · [How it works](how-it-works.md) · [Troubleshooting](troubleshooting.md) · **Running and compiling from source**</sub>
