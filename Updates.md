# Updates

The sign has **no over-the-air updater**: you update it over USB with the same browser installer you used for the first install. It takes under a minute and needs no software.

## Update with the web installer

1. Open **https://yashmulgaonkar.github.io/mutex/** in Chrome or Edge on a desktop computer.
2. The page shows the **latest firmware** (a version like `MutexSign 2026.11.20.1` and the commit it was built from). It is rebuilt automatically whenever the firmware on `main` changes.
3. Plug the sign in over USB and click **Connect** (BOOT-button steps are on [[Software Setup]] if no port appears).
4. Choose how to install:

   | Mode | What it writes | Your settings |
   | ---- | -------------- | ------------- |
   | **Update app only** | Just the firmware (at `0x10000`) | **Kept**: Wi-Fi, presets, settings, access key |
   | **Full install** | Bootloader, partition table and firmware (at `0x0`) | **Cleared**: Wi-Fi, presets, settings, access key |
   | **Erase flash** | Wipes the whole 4 MB chip | Everything is deleted. Follow it with a **Full install** |

5. Click **Install** and wait for **Flash complete**. The sign restarts. Click **Connect** again if you want to flash another time (its USB port re-appears after the restart).

Use **Update app only** for routine updates. Use **Full install** for a first install, when something is badly wrong, or to reset everything (also the way to recover from a forgotten access key).

## When an update changes the settings layout

Presets, your Wi-Fi network and the access key are stored separately and always survive "Update app only". Very occasionally a release changes how the general **Settings** (brightness, speed, hours, ...) are stored; then those reset to their defaults once and you set them again in the [[Web Portal]].

## Update from source

If you build with PlatformIO, pull the latest code and upload:

```
git pull
pio run -t upload
```

See [[Software Setup]]. The installer page always serves the latest `main`, so building from source is only needed for your own changes.

## Notable changes

Newest first. Versions are dates (`year.month.day.build`).

- **Browser installer** on GitHub Pages, and a **captive portal**: joining the sign's own Wi-Fi opens the portal automatically.
- **`fade` and `spinfade` effects**: the displays' brightness breathes. BUSY now uses `spinfade`.
- **Boot info shown page by page**: the access point name, password and address appear one item at a time.
- **All text is uppercase** on the display, and the access point is `MUTEXSIGN-XXXX` with password `MUTEXSIGN`.
- **Light ring** support: a 12-LED ring that follows the display, with test and ambient modes, ring controls in the menu, portal and serial.
- Face engine: moods, blinking, gaze, yawning and sleeping; idle face and cameo; focus timer; office hours.

## Related

[[Software Setup]] · [[Troubleshooting]] · [[Features]]
