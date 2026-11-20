# Web Portal

Open from any device on the same network as the sign:

`http://mutexsign.local` (the **Hostname** setting; default port **80**), or the sign's IP address. Hold the knob for 4 seconds, or choose `IP ADDR` in the menu, to see it.

If the sign has no home network saved, join its own Wi-Fi (`MUTEXSIGN-XXXX`, password `MUTEXSIGN`): the portal opens by itself, or browse to `http://192.168.4.1`. See [[Software Setup]].

The page is a single dark amber page that works on phones. At the top, a **live preview** of the 12 characters and a status line (the sign's address, whether it is in access-point mode, and the current effect). The page refreshes its state every 4 seconds. Everything typed is shown **uppercase**, like on the display.

## Cards

| Card | What it does |
| ---- | ------------ |
| **Show now** | Type a message (up to 64 characters), pick an **effect** and a **color**, press **Show**. The message is not stored as a preset |
| **Presets** | One button per preset, outlined in the preset's color. Tap to apply it |
| **Face** | One button per expression: `auto`, `happy`, `sad`, `angry`, `sleepy`, `dizzy`, `wink`, `surprised`, `talk`, `look` |
| **Light ring** | Pick the ring mode (the active one is highlighted) and set **Ring brightness** (0-255). `status` follows the display |
| **Timer** | Minutes (1-99) and a 3-character label, **Start** / **Stop**. While running it shows the time remaining |
| **Edit presets** | Edit text, effect and color of every preset, move one up (↑), delete (✕), **+ Add** a new one, then **Save presets**. Up to 24 presets. The **first two** are what a single click on the knob toggles between |
| **Settings** | All the sliders and switches below, then **Save settings** |
| **Wi-Fi** | Network name and password, **Access-point only**, and **Save & reboot** |

## Settings

| Setting | Range | What it does |
| ------- | ----- | ------------ |
| Display brightness | 0-15 | Brightness of the 14-segment displays |
| Animation speed | 1-10 | Speed of every effect |
| LED mode | off / solid / breathe / rainbow / pulse | Mode of the encoder's own LED |
| LED brightness | 0-255 | Encoder LED brightness |
| Idle face after (min) | 0-60 | No input for this long: show the face. 0 = off |
| Face cameo every (s) | 0-600 | The face pops in for 6 s this often. 0 = off |
| Face sleeps after (min) | 0-120 | The auto face yawns and sleeps after this long. 0 = never |
| Double-click timer (min) | 1-99 | Length of the timer a double-click starts |
| Center short text | on/off | Center messages shorter than 12 characters |
| Reverse encoder | on/off | Flip the knob's turning direction |
| Office hours only | on/off | Blank the sign outside the hours below |
| Off on weekends | on/off | Also blank it on Saturday and Sunday (when Office hours is on) |
| Hours start / Hours end | 0-23 / 1-24 | The working hours (default 7 to 18) |
| Time zone (POSIX) | text | For example `EST5EDT,M3.2.0,M11.1.0` (the default), `CET-1CEST,M3.5.0,M10.5.0`, `PST8PDT,M3.2.0,M11.1.0` |
| Hostname (.local) | text | The mDNS name, default `mutexsign`. Takes effect after the next reboot |
| Access key (blank = none) | text | Protects the API. Leave blank to keep the current key; enter `-` to remove it |

## Access key

Until you set one, anyone on your network can open the portal and change the sign. Once you set an **access key**, the portal page asks for it (and remembers it in your browser), and every API call must include `key=<your key>`. See [[API and Serial]].

If you forget the key, flash the firmware again with the web installer's **Full install**: that clears the saved settings, including the key. See [[Updates]].

## Wi-Fi card

Enter your network's name and password and press **Save & reboot**: the sign restarts and joins it. **Access-point only** makes the sign ignore your network and always run its own access point (useful for demos or a place without Wi-Fi). Office hours need the sign to get the time over the internet, so they only work when it is on a network with internet.

## Related

[[Features]] · [[API and Serial]] · [[Software Setup]] · [[Troubleshooting]]
