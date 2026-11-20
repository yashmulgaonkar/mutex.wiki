# Troubleshooting

Expand a topic below that matches what you are seeing. For anything the installer does, the **log at the bottom of the installer page** shows exactly what happened: include it if you open an [issue](https://github.com/yashmulgaonkar/mutex/issues).

<details>
<summary><strong>1. The installer shows no port, or "Connect failed"</strong></summary>

1. Use **Chrome or Edge on a desktop**. Firefox, Safari and phones don't support Web Serial.
2. Use a USB-C **data** cable. Many cables only charge: try another.
3. Put the board in download mode: unplug USB, hold the **BOOT** button, plug USB back in (or tap **RESET** while holding BOOT), release BOOT, then click **Connect** again.
4. Close anything else that holds the port: another browser tab with the installer, a PlatformIO or Arduino serial monitor.
5. On Linux, give yourself serial-port permission (for example join the `dialout` group, then log out and back in).

Windows 10/11 and macOS need no driver for the ESP32-S3's built-in USB.

</details>

<details>
<summary><strong>2. The installer says "this firmware is for an ESP32-S3"</strong></summary>

The connected chip is not an ESP32-S3. Pick the right serial device in the browser's chooser (for example not another board's COM port), or check that you are connecting the sign's ESP32-S3-Zero.

</details>

<details>
<summary><strong>3. The flash was interrupted or the sign shows nothing after installing</strong></summary>

A failed browser flash can't brick the board: the chip's ROM bootloader is always there. Use the BOOT-button steps from topic 1 and run the install again. Choose **Full install** (it writes the bootloader, partition table and firmware); *Update app only* needs a board that has already had a full install. If the sign still misbehaves, use **Erase flash**, then **Full install**.

</details>

<details>
<summary><strong>4. A display stays dark, or the serial log says "Display N not found"</strong></summary>

At boot the firmware prints, for example, `Display 1 not found (0x71) - check A0/A1 solder jumpers`. The number is **0 for the left wing (0x70), 1 for the middle (0x71), 2 for the right (0x72)**.

- Check the **solder jumpers**: the middle wing needs **A0** bridged, the right wing needs **A1** bridged, the left none.
- Check the STEMMA QT cables are fully seated and the chain order is ESP32 → left → middle → right → encoder.
- Check the pigtail's SDA/SCL/3V3/GND on the ESP32-S3-Zero (SDA = GPIO3, SCL = GPIO4).
- Run `TEST` over [[USB serial|API and Serial]]: every segment of every working display lights up.

A single segment that never lights during the lamp test is a faulty display.

</details>

<details>
<summary><strong>5. "Encoder not found (0x36)" or the knob does nothing</strong></summary>

- Check the STEMMA QT cable from the last display to the encoder.
- The encoder must be the Adafruit STEMMA QT rotary encoder (PID 5880) with its factory seesaw firmware, address `0x36`.
- If the knob turns the wrong way, enable **Reverse encoder** in the [[Web Portal]].

</details>

<details>
<summary><strong>6. I can't press the knob (no click)</strong></summary>

The diffuser and knob float 1.6 mm off the carrier so the knob can be pushed in. If it can't:

- Check the diffuser isn't touching the carrier: the pair should sit on the D-shaft with a visible gap, and move in and out a little.
- Check the knob isn't pushed all the way against the carrier, and the shaft is fully seated in the knob.
- Make sure you printed the current diffuser/knob files, and that `knob_gap` in the SCAD file is at least 1.0 mm. See [[Hardware Assembly]], step 6.

</details>

<details>
<summary><strong>7. The diffuser and knob come apart, or won't go together</strong></summary>

They join with a ring of eight small arcs on the diffuser pushing into the knob. If it is too loose, a dot of CA glue works, or reprint with `fit_clr` reduced by 0.05 mm in the SCAD file. If it is too tight, increase `fit_clr` by 0.05 mm, or lightly file the ribs on the arcs. The arcs line up with the knob's ribs, so it fits in any of eight rotations.

</details>

<details>
<summary><strong>8. The light ring is wrong: wrong LED at the top or it runs backwards</strong></summary>

Set the ring to `test` (portal **Light ring** card, or `RING test` over serial). LED 0 should be **red at the top**, then **green at 3 o'clock, blue at 6, white at 9**.

- Red isn't at the top: set `RING_OFFSET` in `src/main.cpp` to the physical index of the LED that is at the top, then rebuild.
- Green and white are swapped: set `RING_REVERSE` to `1`.

See [[Software Setup]] (Configuration constants). Also check you seated the ring with the three wired pads over the carrier's wire slots.

</details>

<details>
<summary><strong>9. The ring doesn't light at all</strong></summary>

Check the three wires: **DIN to GPIO6**, 5V and GND to the right pins, and that you soldered the ring's *Data In* pad (not *Data Out*). A ring in `off` mode or with brightness 0 is dark: check the **Light ring** card.

</details>

<details>
<summary><strong>10. The sign's Wi-Fi doesn't appear, or I can't join it</strong></summary>

When it has no home network it creates **`MUTEXSIGN-XXXX`**, password **`MUTEXSIGN`** (the exact name is shown on the display at boot). Phones that saved the old name or password for an earlier firmware need to **forget** the network and join again. Stay close to the sign (the antenna is at the far end of the ESP32 board, inside the left cap).

</details>

<details>
<summary><strong>11. The portal doesn't open by itself after joining the sign's Wi-Fi</strong></summary>

Some phones only show the "sign in to network" page after a moment, or after you confirm staying on a network without internet. If nothing appears, open a browser and go to `http://192.168.4.1`.

</details>

<details>
<summary><strong>12. <code>mutexsign.local</code> doesn't load</strong></summary>

Some devices, notably many Android phones, can't resolve `.local` names. Use the sign's **IP address** instead: hold the knob for 4 seconds, or choose `IP ADDR` in the menu, or send `IP` over serial. Your router's client list shows it too. A changed **Hostname** setting takes effect after the next reboot.

</details>

<details>
<summary><strong>13. The sign never joins my Wi-Fi</strong></summary>

It tries your saved network for 15 seconds at boot, then falls back to its own access point. Check the name and password in the **Wi-Fi** card (they are case-sensitive), that your network is **2.4 GHz** (the ESP32-S3 has no 5 GHz radio), and that **Access-point only** is off.

</details>

<details>
<summary><strong>14. Office hours don't work, or the sign blanks at the wrong time</strong></summary>

The sign gets the time from the internet, so it must be on a network with internet access. Set **Time zone (POSIX)** correctly (examples on the [[Web Portal]] page). Office hours also need **Office hours only** switched on. Any input wakes the sign for two minutes.

</details>

<details>
<summary><strong>15. I forgot the access key</strong></summary>

Flash with the installer using **Full install** (or **Erase flash** then Full install). This clears the saved settings, including the key, and your Wi-Fi and presets too. See [[Updates]].

</details>

<details>
<summary><strong>16. The display text is all capitals, or some characters look odd</strong></summary>

That's by design: lowercase looks poor on 14-segment displays, so all text is shown uppercase. A few punctuation marks have only a rough shape on 14 segments.

</details>

<details>
<summary><strong>17. The sign is too bright or too dim</strong></summary>

Change **Display brightness** (0-15), the encoder **LED brightness**, and the **Ring brightness**. They are separate. The `fade` and `spinfade` effects breathe from dim up to your display brightness, so a low setting limits them.

</details>

<details>
<summary><strong>18. A GitHub Pages / installer page problem</strong></summary>

If the installer page says "No firmware available yet", the site hasn't finished publishing: check the repository's **Actions** tab for the "Web installer (GitHub Pages)" run.

</details>

Still stuck? Open an [issue](https://github.com/yashmulgaonkar/mutex/issues) with the installer log or the serial output.
