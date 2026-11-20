# Software Setup

Install the firmware after you have the [[parts|Hardware]]. Physical build steps are on [[Hardware Assembly]]. Day-to-day control is covered in the [[Web Portal]].

## 1. Install from your browser (recommended)

No toolchain needed: the **web installer** flashes the sign straight from the browser over USB.

![The web installer](assets/images/web-installer.png)

**You need:** the sign's ESP32-S3-Zero, a USB-C **data** cable, and **Chrome or Edge on a desktop computer**. Web Serial is not available in Firefox, Safari or on phones. Windows 10/11 and macOS need no driver; on Linux you may need serial-port permission first (for example add yourself to the `dialout` group, then log out and back in).

1. Open **https://yashmulgaonkar.github.io/mutex/**.
2. Plug the ESP32-S3-Zero into your computer (it can stay in the sign: use the USB-C opening at the back).
3. Leave **Full install** selected and click **Connect**. In the browser's chooser pick the ESP32-S3 device (usually *USB JTAG/serial debug unit*, or a *USB Serial* / COM entry that appears when you plug it in).
4. The log shows `Chip detected: ESP32-S3`. Click **Install** and wait for **Flash complete**. Don't unplug before that; it takes under a minute. The sign restarts by itself.

**If Connect fails or no port appears:** unplug USB, hold the **BOOT** button, plug USB back in (or tap **RESET** while holding BOOT), release BOOT, and click Connect again. Try another cable if the chooser stays empty: many cables are charge-only. See [[Troubleshooting]] for more.

## 2. First boot and Wi-Fi

1. The display runs a **lamp test**, then pages through the sign's network details one item at a time: `AP`, `MUTEXSIGN-XXXX`, `PW`, `MUTEXSIGN`, `192.168.4.1`.
2. Join that Wi-Fi network (password `MUTEXSIGN`) from your phone or computer. The sign's [[web portal|Web Portal]] should open by itself ("sign in to network"); if not, browse to `http://192.168.4.1`.
3. In the portal's **Wi-Fi** card, enter your home network name and password and press **Save & reboot**. The sign joins your network and is then reachable at **`http://mutexsign.local`** (or its IP address: hold the knob for 4 seconds, or pick `IP ADDR` in the menu, to see it).
4. Set an **access key** in the portal's **Settings** (see [[Web Portal]]) and, if you want office hours, your **Time zone**.

You can also set Wi-Fi from USB serial: `WIFI ssid,password` (see [[API and Serial]]).

## 3. Verify

- The lamp test lights every character one by one and then switches them off again. A character that stays dark is a faulty segment or display.
- Turn the knob: the display previews presets. Click to apply one. Click again to toggle BUSY/FREE.
- Hold the knob for 4 seconds to see the network details.
- Run the ring test from the portal's **Light ring** card (`test`): red at 12 o'clock, green at 3, blue at 6, white at 9.
- Open a serial monitor if something is missing: the firmware prints `Display 1 not found (0x71) ...` or `Encoder not found (0x36)` at boot. See [[Troubleshooting]].

## 4. Build from source with PlatformIO (optional)

Use this if you want to change the firmware.

1. Install [PlatformIO](https://platformio.org/) (the VS Code extension or the CLI).
2. Clone [yashmulgaonkar/mutex](https://github.com/yashmulgaonkar/mutex) and open the folder. The only environment is `esp32-s3-zero`.
3. Build and upload:

   ```
   pio run -t upload
   ```

   PlatformIO finds the serial port by itself. If the upload can't connect, put the board in download mode with the BOOT button as above.
4. Watch the serial output (115200 baud, over the ESP32's native USB):

   ```
   pio device monitor
   ```

PlatformIO downloads the libraries on first build: Adafruit LED Backpack, Adafruit seesaw and Adafruit NeoPixel, plus the ESP32 Arduino core. Building from source is also what the project's GitHub Action does to publish the installer.

## Configuration constants

Pins and addresses are set at the top of [`src/main.cpp`](https://github.com/yashmulgaonkar/mutex/blob/main/src/main.cpp) and in [`platformio.ini`](https://github.com/yashmulgaonkar/mutex/blob/main/platformio.ini):

| Constant | Default | What it is |
| -------- | ------- | ---------- |
| `I2C_SDA` / `I2C_SCL` (in `platformio.ini`, `build_flags`) | GPIO 3 / GPIO 4 | I2C pins on the ESP32-S3-Zero |
| `DISP_ADDR_LEFT / MID / RIGHT`, `NDISP` | `0x70` / `0x71` / `0x72`, 3 | Display addresses and the number of 4-character wings |
| `ENC_ADDR` | `0x36` | Encoder address |
| `RING_PIN` | GPIO 6 | Data pin of the 12-LED ring |
| `RING_OFFSET` | set after fitting | Which physical ring LED sits at 12 o'clock |
| `RING_REVERSE` | `0` | Set to `1` if the ring runs counter-clockwise seen from outside |
| `AP_PASSWORD` | `MUTEXSIGN` | Password of the sign's own access point (at least 8 characters, uppercase because it is shown on the display) |

To find `RING_OFFSET` / `RING_REVERSE` for your ring, set the ring to `test` (from the portal, or `RING test` over serial): LED 0 should be red at the top, then green at 3 o'clock, blue at 6, white at 9. If red is not at the top, find which LED *is* at the top, count its position along the ring in data order (0-11, starting at the LED nearest the Data In pad), set `RING_OFFSET` to that number, and rebuild. If green and white are swapped, set `RING_REVERSE` to `1` and repeat.

## 5. Configure

Everything else is done in the [[Web Portal]]: presets, colors, brightness, speed, timer length, idle face and cameo, office hours, light ring, hostname and access key. See also [[Features]].
