# MutexSign Wiki

**Mutex**: a desk status display with one rule: only one thing gets your attention at a time.

MutexSign is a **12-character, 14-segment "busy light" and message board** that sits on top of your work monitor. Turn the knob to pick a status (BUSY, IN A MEETING, FOCUS TIME...), click to toggle BUSY/FREE, double-click for a focus timer. A 12-LED ring glows with it, and a little animated face keeps it friendly. Everything is also controllable from a built-in **web portal**, a JSON API and USB serial. The firmware installs from your browser: no toolchain needed.

Synced with the firmware on `main` as of 2026-11-20.

![MutexSign on a monitor (photo placeholder)](assets/images/placeholder-assembled.png)

## Quick start

1. [[Gather parts|Hardware]] (bill of materials)
2. [[Print and assemble|Hardware Assembly]] the enclosure and wire the boards
3. [[Install the firmware|Software Setup]] from your browser (Chrome or Edge)
4. Open the [[web portal|Web Portal]], join your Wi-Fi and set an access key

## Wiki pages

| Page | Contents |
| ---- | -------- |
| [[Features]] | Display effects, faces, encoder gestures and menu, focus timer, LEDs and light ring, office hours, Wi-Fi behaviour, default presets |
| [[Hardware]] | Bill of materials, tools, what to measure first, printing notes |
| [[Hardware Assembly]] | Wiring, printing, and the step-by-step build order |
| [[Software Setup]] | Web installer, first boot and Wi-Fi, building from source with PlatformIO, configuration constants |
| [[Web Portal]] | Every card of the portal: Show now, presets, faces, light ring, timer, settings, Wi-Fi |
| [[API and Serial]] | JSON API endpoints with `curl` examples, USB serial commands |
| [[Troubleshooting]] | Flashing, missing displays or encoder, Wi-Fi, ring orientation, push-click |
| [[Updates]] | Updating the firmware with the installer, what is kept or cleared |
| [[Credits and License]] | License (CC BY-NC-SA 4.0), third-party notices, trademarks |

## Links

- Source code: [yashmulgaonkar/mutex](https://github.com/yashmulgaonkar/mutex)
- Web installer: **https://yashmulgaonkar.github.io/mutex/**
- Printable STL / 3MF files: published on **MakerWorld** (not stored in the repository)
- OpenSCAD source of the enclosure: [`enclosure/capsule/mutex_capsule.scad`](https://github.com/yashmulgaonkar/mutex/blob/main/enclosure/capsule/mutex_capsule.scad)

## Contributing

Contributions are welcome. Open a [pull request](https://github.com/yashmulgaonkar/mutex/pulls), or an [issue](https://github.com/yashmulgaonkar/mutex/issues) first for larger changes. When you report a problem with the installer, paste the log shown at the bottom of the installer page.

This project is licensed **CC BY-NC-SA 4.0**: commercial use needs separate permission from the author. See [[Credits and License]].
