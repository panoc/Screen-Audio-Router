<sub>[README](../README.md) · **User guide** · [Microphones](microphones.md) · [Monitors and devices](monitors.md) · [Hotkeys](hotkeys.md) · [Settings, updates and colors](settings.md) · [How it works](how-it-works.md) · [Troubleshooting](troubleshooting.md) · [Running and compiling from source](building.md)</sub>

# User guide

## Main window

| Area | What it does |
|---|---|
| **Tracked Applications** | The table lists every tracked app: **Status** (which monitor or override decides its device), **Output** and **Input**. Untick an app to pause routing for it without removing it. Apps with an override on are colored; hover over a row for the details. |
| **Selected app** (below the table) | Click an app in the table to set its **App Shortcut**, **Follows**, **Follow monitor**, **Override Output**, **Override Mic**, **Hide tray icon** and **Win default mic**, and to turn its override on or off. |
| **Global Override Settings & Conflict Guard** | The devices used by the All-Apps and All-Monitors overrides, the conflict guard, and the **Reset Overrides**, **Reset Win Mixer** and **Reset All…** buttons. |
| **Global Monitor Rules & Overrides** | One block per monitor: **Enabled**, **Output**, override device (**Ovrd**) with its on/off button, **Mic** override and a hotkey. |
| **Global Hotkeys & Quick Actions** | The global hotkeys (click a box, then press the keys), plus buttons for the same actions. |
| **Routing Controls & Options** | Turn routing off (all, monitors only or apps only), title-bar menu, tracking, notifications, startup and the update check. |
| **Status bar** | What is active right now, and the **Apply** and **Close** buttons. **Apply** is greyed out when there is nothing to apply. |

Hover over any option to see a tooltip that explains it.

## Overrides

| Override | Effect | Ends when |
|---|---|---|
| **App override** | One app plays on its override device on every monitor. | You press its hotkey again, click its button again, or reset it. |
| **Temporary override** | Same as an app override, but with a device picked just for now. The saved override device is kept. | The override ends. The temporary device is then forgotten. |
| **Monitor override** | Everything on that monitor plays on the monitor's **Ovrd** device. | You press the hotkey or button again. |
| **All-Apps override** | Every tracked app plays on one device. | You press the hotkey again. |
| **All-Monitors override** | Every monitor plays on one device. It ends any single-monitor overrides first. | You press the hotkey again. |

When an override ends, the app goes back to the device for the monitor it is on *now*.

The **Conflict Guard** ("Avoid contradicting overrides") stops you from setting up overrides that cancel each other, for example a monitor override that uses the same device as that monitor's normal output. The **Fix** button next to it resolves existing ones.

## Reset buttons

| Button | What it does |
|---|---|
| **Reset Overrides** | Ends every override and sets every override device back to Windows Default, and every Mic override back to Paired. Tracked apps, monitor outputs, hotkeys, device names, microphone pairs and options stay. A backup is saved first. |
| **Reset Win Mixer** | Puts every app (tracked or not) back on the Windows default device and microphone in the Windows volume mixer, ends all overrides and turns routing off. Volumes are not changed. |
| **Reset All…** | Returns Screen Audio Router to its first-start settings and restarts it. Your current settings are kept as a dated `.bak` file, which **Import settings…** brings back. |

## Follow monitor (per app)

When **Follow monitor** is unticked, the app always plays on the device you choose next to it, whatever monitor its window is on.

This is handy for an app that should never move, for example a voice chat that stays on your headset. Overrides, temporary overrides and the All-Apps override still apply on top.

## Apps with several windows

Browsers and some other apps have one sound for all their windows. Screen Audio Router has to pick one window to follow. Choose how with **Follows**, below the table:

- **First window** (default): the app's first window.
- **Focused window:** whichever window of the app you used last. Turn it on for all apps with *Follow focused window* in *Routing Controls*, or per app here.
- **Starts the sound:** the window you start a video or song in (the app's window in front when its sound starts). It can guess wrong when a background tab starts a sound while you work in another window of the same app, so it is off unless you choose it.
- **Global:** use the setting in *Routing Controls*.

**Audio follows this window**, the first item of a window's title-bar menu, picks that window directly. It is not saved; after a restart the first window is used again.

**When the followed window closes**, the sound moves on at once:

1. to another window of the app on the same monitor, if there is one (the sound stays where it is);
2. otherwise to the window that was in front when the app's sound last started;
3. otherwise to the window you used most recently.

Windows reports sound per program, not per window, so Screen Audio Router can't tell which window is actually playing; these rules are its best guess.

## Title-bar menu

![Title-bar menu](title-bar-menu.png)

Ctrl+Right-Click (or the combination you chose) on a window's title bar:

| On a tracked app | On an untracked app |
|---|---|
| Audio follows this window | Add to Tracked Apps (screen rules) |
| Override on/off | Add & Override Audio ▸ device |
| Select Override Device ▸ | |
| Temporarily Override ▸ | |
| Enable Audio Routing for this app | |
| Remove from Script | |

Turn on **All apps** next to the title-bar menu setting to get the menu on every window, not only tracked ones.

## Tray icon

- **Main icon:** routing on, partly off, or off. Hover over it for a summary of where everything plays.
- **Extra icons:** one appears for each active monitor override, All-Monitors override, All-Apps override or app override. Right-click one to end that override; left-click opens the window. Tick **Hide tray icon** for an app to skip its icon.
- **Right-click menu:**
  - open the window and turn routing on or off;
  - turn monitor overrides and the All-Monitors override on or off;
  - end active overrides, one by one or all at once;
  - **Replace Device…**;
  - **Update available ▸** (only when there is one) open the download page, or skip that version;
  - **Settings ▸** export, import, open the settings folder, check for updates now, reset overrides, reset all settings;
  - **Beta ▸** native audio and the debug log;
  - **Start with Windows**.

---

<sub>[README](../README.md) · **User guide** · [Microphones](microphones.md) · [Monitors and devices](monitors.md) · [Hotkeys](hotkeys.md) · [Settings, updates and colors](settings.md) · [How it works](how-it-works.md) · [Troubleshooting](troubleshooting.md) · [Running and compiling from source](building.md)</sub>
