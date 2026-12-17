<sub>[README](../README.md) · [User guide](guide.md) · [Microphones](microphones.md) · [Monitors and devices](monitors.md) · [Hotkeys](hotkeys.md) · [Settings, updates and colors](settings.md) · [How it works](how-it-works.md) · **Troubleshooting** · [Running and compiling from source](building.md)</sub>

# Troubleshooting

**An app doesn't switch device.**
- Make sure it is ticked in *Tracked Applications* and that routing isn't turned off.
- Check that its monitor's **Enabled** box is ticked.
- Some apps choose their own output device in their own settings (many games, DAWs, Discord's output setting). Set those apps to *Default* in their own settings.
- Some apps only switch when playback restarts. Pause and play again.

**An app doesn't switch microphone.**
- Make sure **Switch microphones** is ticked in the Devices window, and that the device it plays on has a paired microphone (with its box ticked) or a Mic override.
- Set the app's own input device to *Default* in its settings (Discord: *Voice & Video → Input Device → Default*). An app with a fixed microphone of its own ignores Windows.
- If it still uses the wrong one, tick **Win default mic** for it.

**An app plays on its own device whatever the rules say.** The table marks its Output (or Input) with ⚠. The app chooses that device in its own settings: set its output (or input) device to *Default* there.

**A browser plays on the wrong monitor.** Its sound follows one window. Use *Audio follows this window* in the title-bar menu, or set **Follows** to *Focused window* or *Starts the sound* for it.

**The table says a device is missing, but it's plugged in.** Click **Refresh Devices**. If Windows really gave it a new identity, use **Replace Device…**.

**Hotkey doesn't work.** Another program or Windows may already use it. The hotkey box warns you when a shortcut is taken. Pick another one.

**"Start with Windows" stopped working after moving the exe.** Untick and tick it again.

**Something else.** Turn on **Beta → Debug log** in the tray menu, reproduce the problem, then use **Open debug log**. Attach the log when you [open an issue](https://github.com/panoc/Screen-Audio-Router/issues).

## Known limitations

- **Undocumented Windows interface.** Per-app routing uses a Windows interface that Microsoft has not documented (the same one SoundVolumeView and similar tools use). A future Windows update could change it. SoundVolumeView is then the fallback.
- **Up to 4 monitors.**
- **Same app, different monitors.** Windows has one output device per app, not per window. So two windows of the same app on different monitors share one device.
- **Dark window only.** The window has one dark look; its colors can be changed in the script (see [Customizing colors](settings.md#customizing-colors)).

---

<sub>[README](../README.md) · [User guide](guide.md) · [Microphones](microphones.md) · [Monitors and devices](monitors.md) · [Hotkeys](hotkeys.md) · [Settings, updates and colors](settings.md) · [How it works](how-it-works.md) · **Troubleshooting** · [Running and compiling from source](building.md)</sub>
