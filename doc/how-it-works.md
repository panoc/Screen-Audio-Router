<sub>[README](../README.md) · [User guide](guide.md) · [Microphones](microphones.md) · [Monitors and devices](monitors.md) · [Hotkeys](hotkeys.md) · [Settings, updates and colors](settings.md) · **How it works** · [Troubleshooting](troubleshooting.md) · [Running and compiling from source](building.md)</sub>

# How it works

Windows lets every program have its own output device and its own input device. You can see this under *Settings → System → Sound → Volume mixer*, where each app has an "Output device" and an "Input device" list. Screen Audio Router changes those settings for you whenever it is needed.

1. **It watches windows.** Windows reports every focus change, finished move and minimize. A slow timer double-checks in case an event was missed.
2. **It finds the monitor.** For each tracked app it looks at the window its sound follows and checks which monitor that window is on.
3. **It picks a device.** It goes down the list below and uses the first rule that applies. If that device is unplugged, it moves on to the next rule.
4. **It picks a microphone** that goes with it (see [Microphones](microphones.md)).
5. **It routes the app.** It tells Windows to send that app's audio to the chosen device and to record from the chosen microphone, and does nothing if the app is already there.
6. **It checks where the app is heard.** Windows only accepts a device for an app once the app has started its sound. So an app that is still silent is routed the moment its sound starts, and once a second the script checks that every tracked app really plays (and records) where its rules say.

```mermaid
flowchart TD
    A[Tracked app] --> B{App override on?<br/>incl. temporary}
    B -- yes --> Z1[App override device]
    B -- no --> C{All-Apps override on?}
    C -- yes --> Z2[All-Apps device]
    C -- no --> D{Follow monitor off?}
    D -- yes --> Z3[App's fixed device]
    D -- no --> E{Monitor Enabled<br/>unticked?}
    E -- yes --> Z0[Windows default device]
    E -- no --> F{All-Monitors override on?}
    F -- yes --> Z4[All-Monitors device]
    F -- no --> G{Monitor override on?}
    G -- yes --> Z5[Monitor override device]
    G -- no --> H{Monitor has an output?}
    H -- yes --> Z6[Monitor output device]
    H -- no --> Z0
```

Ending an override never sends an app back to an "old" device. The app always returns to whatever the rules say for the monitor it is on at that moment.

---

<sub>[README](../README.md) · [User guide](guide.md) · [Microphones](microphones.md) · [Monitors and devices](monitors.md) · [Hotkeys](hotkeys.md) · [Settings, updates and colors](settings.md) · **How it works** · [Troubleshooting](troubleshooting.md) · [Running and compiling from source](building.md)</sub>
