# Screen Audio Router

**Send each app's sound to the speakers or headphones of the monitor its window is on, and its microphone along with it.**

Drag Spotify to your TV and its music plays on the TV. Drag it back to your desk monitor and it plays on your desk speakers. Put on your headset, press a hotkey, and Discord switches to the headset's speaker *and* its microphone.

A small Windows tray app written in [AutoHotkey v2](https://www.autohotkey.com/). No drivers, no virtual audio cables: it changes the same per-app setting you find in the Windows volume mixer, automatically.

![Screen Audio Router main window](doc/main-window-dark.png)

## Features

- **Sound follows the window.** Give each monitor an output device; an app's sound moves with its window.
- **Microphones too.** Pair a mic with each output, so an app on the headset also uses the headset mic.
- **Overrides with hotkeys.** Send one app, every app or a whole monitor to another device, and back with the same key.
- **Title-bar menu.** Ctrl+Right-Click any window's title bar to add the app or pick its device.
- **Your own monitor numbers.** Choose which screen is Monitor 1, 2, 3, 4; settings stay with the physical screen.
- **Handles unplugged devices,** and puts everything back when they return.
- **Tray icons, update notification, dark window,** start with Windows, and more.

## Download and install

1. Download `ScreenAudioRouter-x.y.z.zip` from the [latest release](../../releases/latest) and unzip it.
2. Put `ScreenAudioRouter.exe` in a folder of its own (its settings file is created next to it).
3. Run it. No installer, nothing written elsewhere.

To update, replace the exe with the new one: your settings are kept. Screen Audio Router tells you when a new version is out.

Requires Windows 10 (1803 or newer) or Windows 11, up to 4 monitors. To run the script instead, see [Running from source](doc/building.md).

## Quick start

1. **Open the window:** double-click the tray icon.
2. **Give each monitor an output** in its block (click **Identify Mons** to see which screen is which).
3. **Add apps:** **Detect Apps…**, or Ctrl+Right-Click an app's title bar.
4. **Click Apply** and move the app's window to another monitor. Its sound follows.
5. **Optional:** in **Devices…**, pair a microphone with each output, and set the monitor numbers.

## Documentation

- [User guide](doc/guide.md): the main window, overrides, Follow monitor, apps with several windows, title-bar menu, tray
- [Microphones](doc/microphones.md): pairing microphones, Override Mic, Win default mic
- [Monitors and devices](doc/monitors.md): monitor numbers, turning a monitor off, the Devices window, unplugged devices
- [Hotkeys](doc/hotkeys.md): default hotkeys and the shortcut conflict check
- [Settings, updates and colors](doc/settings.md): settings files and backups, update notification, customizing colors
- [How it works](doc/how-it-works.md): which rule decides an app's device
- [Troubleshooting](doc/troubleshooting.md): common problems and known limitations
- [Running and compiling from source](doc/building.md): the script, Ahk2Exe, SoundVolumeView fallback

Hover over any option in the app for a tooltip that explains it.

## Credits and license

Built with [AutoHotkey v2](https://www.autohotkey.com/). Optional fallback: [SoundVolumeView](https://www.nirsoft.net/utils/sound_volume_view.html) by NirSoft (not bundled). Shortcut conflict check adapted from the author's WinPin script. Inspired by the idea behind ScreenSound.

Free software under the **GNU General Public License v3.0**, see [LICENSE](LICENSE).
