<sub>[README](../README.md) · [User guide](guide.md) · [Microphones](microphones.md) · [Monitors and devices](monitors.md) · [Hotkeys](hotkeys.md) · **Settings, updates and colors** · [How it works](how-it-works.md) · [Troubleshooting](troubleshooting.md) · [Running and compiling from source](building.md)</sub>

# Settings, updates and colors

| File | What it is |
|---|---|
| `ScreenAudioRouter.ini` | All your settings. Created next to the exe or script on first save. |
| `ScreenAudioRouter.ini.<old version>.bak` | Automatic backup made the first time a new version starts, named after the version you had before. |
| `ScreenAudioRouter.ini.before-reset-overrides.bak` | Backup made by **Reset Overrides**. |
| `ScreenAudioRouter.ini.before-reset-<date>.bak` | Backup made by **Reset All…**. |
| `ScreenAudioRouter.log` | Only when *Beta → Debug log* is on. It is capped at 1 MB. |

- **Move to another PC:** use **Settings → Export settings…** and **Import settings…** in the tray menu.
- **Start with Windows:** adds an entry under `HKCU\…\Run`. If you move the exe, untick the option and tick it again.

## Update notification

About a minute after it starts, and then once a day, Screen Audio Router asks GitHub for the version number of the latest release. When it is newer, a notification appears at the bottom right with **Download** (opens the release page), **Skip this version** and **Later**. It stays until you click a button, or for a minute (longer while the mouse is over it). The tray menu then has an **Update available** item, and the version under the window's title shows the new one too.

- Only the version number is read. Nothing is downloaded or installed by itself, and nothing about you or your settings is sent. GitHub sees your IP address, as when you open the page in a browser.
- Untick **Check for updates** in *Routing Controls & Options* to turn it off. **Settings → Check for updates now** in the tray menu checks at once, and also shows a version you skipped.

## Customizing colors

All colors are at the top of `ScreenAudioRouter.ahk`:

- **`BUTTON COLORS`**: a small palette (`Color1` … `Color10`) and one line per button that picks a color from it, including separate on and off colors for the toggle buttons. `BtnColorAppOvrOn` also colors the table rows of apps with an override on, and `SelectedAppColor` colors the selected app's name.
- **`THEME`**: the window palette: backgrounds, text, frames, table rows (normal, selected and override rows, each with its own hover), grid lines, header, buttons, drop-down lists and checkboxes. Every key has a short comment.
- **Sizes**: `APP_TITLE_SIZE`, `SELECTED_APP_SIZE` and `TABLE_ROW_HEIGHT`.

Edit, save, and reload the script, or recompile the exe.

---

<sub>[README](../README.md) · [User guide](guide.md) · [Microphones](microphones.md) · [Monitors and devices](monitors.md) · [Hotkeys](hotkeys.md) · **Settings, updates and colors** · [How it works](how-it-works.md) · [Troubleshooting](troubleshooting.md) · [Running and compiling from source](building.md)</sub>
