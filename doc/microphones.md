<sub>[README](../README.md) · [User guide](guide.md) · **Microphones** · [Monitors and devices](monitors.md) · [Hotkeys](hotkeys.md) · [Settings, updates and colors](settings.md) · [How it works](how-it-works.md) · [Troubleshooting](troubleshooting.md) · [Running and compiling from source](building.md)</sub>

# Microphones

Screen Audio Router can switch an app's microphone (its *Input device* in the Windows volume mixer) together with its output.

**1. Pair a microphone with each output device** in the **Devices…** window, for example:

| Output device | Paired microphone |
|---|---|
| Desk speakers | Webcam microphone |
| Headset | Headset microphone |
| TV | *(Windows default microphone)* |

An app then uses the microphone paired with the device of **its monitor's Output**. Untick a pair's box to pause it: the app gets the Windows default microphone, and your choice is kept for later.

**2. Overrides change only the sound, unless you say otherwise.** Say Discord is on Monitor 1 (desk speakers, webcam microphone) and you turn on its override to the headset. You hear it on the headset but still talk through the webcam. To switch the microphone too:

- for an app, tick **Override Mic** below the table;
- for a monitor, tick **Mic** in its block.

Their list starts on **Paired**, which means the microphone paired with the override device (the headset microphone in this example). You can also choose any other microphone. Override Mic and Mic only count while that override is on.

**3. Win default mic.** Tick it for an app and its microphone also becomes the Windows default microphone while it is routed. This helps apps that only use the Windows default.

**Switch microphones**, in the Devices window, turns all of this on or off. With nothing paired and no Mic override ticked, microphones are left alone.

---

<sub>[README](../README.md) · [User guide](guide.md) · **Microphones** · [Monitors and devices](monitors.md) · [Hotkeys](hotkeys.md) · [Settings, updates and colors](settings.md) · [How it works](how-it-works.md) · [Troubleshooting](troubleshooting.md) · [Running and compiling from source](building.md)</sub>
