<sub>[README](../README.md) · [User guide](guide.md) · [Microphones](microphones.md) · **Monitors and devices** · [Hotkeys](hotkeys.md) · [Settings, updates and colors](settings.md) · [How it works](how-it-works.md) · [Troubleshooting](troubleshooting.md) · [Running and compiling from source](building.md)</sub>

# Monitors and devices

## Monitor numbers

Windows numbers monitors its own way, which often doesn't match how they stand on your desk. In the **Devices…** window, **Monitor numbers** lists Monitor 1–4 with the screen behind each number (its name as in Device Manager, resolution and position):

- **▲ ▼** move a screen to another number; **Left to right** numbers the connected screens by position in one click;
- **Identify** shows the new numbers on the screens before you save;
- **Save** applies them everywhere: the main window, the table, the tray icons and menu, and the notifications.

Every monitor setting (Output, Ovrd, Mic, Enabled, hotkey) moves with its screen. A hotkey keeps its keys, so after renumbering you may want to give Monitor 1 the hotkey you use for "1".

Screens are recognized by their hardware ID, not by Windows' number, so their settings stay with the right screen when Windows renumbers its monitors (after unplugging one, a driver update, and so on). A new screen gets a free number.

## Turning a monitor off

Untick a monitor's **Enabled** box and apps on that monitor play on the Windows default device and microphone. Its override and hotkey are switched off. Its Output, Ovrd and Mic settings are kept, so ticking the box again brings everything back.

## Devices window

Click **Devices…** to:

- give devices short **display names** (the Windows name is kept underneath);
- choose in which lists each device appears (Output, Monitor ovr, App ovr, Temp ovr), so long lists stay short;
- pair a **microphone** with each output device, and pause a pair without losing it;
- set the **monitor numbers** (see [above](#monitor-numbers));
- turn microphone switching on or off for everything (**Switch microphones**).

## When a device is unplugged

- **A warning appears:** you get a notification (optionally with a sound) and the table marks the device as missing.
- **The app falls back meanwhile:** override → monitor output → Windows default.
- **Plug the device back in:** routing is restored within seconds. This includes after sleep and when Windows gives the device a slightly different name (for example "2- Speakers").
- **If a device was really renamed or replaced:** use **Replace Device…** to move all its rules to the new one.

---

<sub>[README](../README.md) · [User guide](guide.md) · [Microphones](microphones.md) · **Monitors and devices** · [Hotkeys](hotkeys.md) · [Settings, updates and colors](settings.md) · [How it works](how-it-works.md) · [Troubleshooting](troubleshooting.md) · [Running and compiling from source](building.md)</sub>
