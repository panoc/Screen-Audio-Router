Screen Audio Router v1.6.4
=========================
Sends each app's sound to the speakers or headphones of the monitor its window
is on, and its microphone along with it, with per-app rules, overrides and
hotkeys.

Full guide, updates and source code:
https://github.com/panoc/Screen-Audio-Router

GETTING STARTED
---------------
1. Put "ScreenAudioRouter.exe" in a folder of its own. Its settings file
   (ScreenAudioRouter.ini) is created there.
2. Run it. If it starts in the tray, double-click the tray icon to open it.
3. Click "Identify Mons" and choose an Output device for each monitor.
4. Add apps with "Detect Apps...", or Ctrl+Right-Click an app's title bar.
5. Click Apply. Move the app's window to another monitor and its sound follows.
6. Optional: click "Devices..." and pair a microphone with each output device.

UPDATING
--------
Screen Audio Router tells you when a new version is out (you can turn
that off). Replace the exe with the new one. Your settings are kept, and the first start
of a new version saves a backup of them, named after the version you had
before (for example ScreenAudioRouter.ini.1.5.0.bak).

DEFAULT HOTKEYS
---------------
Ctrl+Alt+O          Override on/off for the focused app
Ctrl+Alt+Shift+O    All-Apps override on/off
Ctrl+Alt+M          All-Monitors override on/off
Ctrl+Alt+R          Re-apply routing now
Ctrl+Right-Click    Title-bar menu (on a window's title bar)

REQUIREMENTS
------------
Windows 10 (1803 or newer) or Windows 11. Up to 4 monitors.
Optional: NirSoft SoundVolumeView.exe next to the exe, used as a fallback.
Download it from https://www.nirsoft.net/utils/sound_volume_view.html

LICENSE
-------
Copyright (C) 2026 panoc
Free software under the GNU General Public License v3 or later.
See LICENSE.txt. This program comes with ABSOLUTELY NO WARRANTY.
