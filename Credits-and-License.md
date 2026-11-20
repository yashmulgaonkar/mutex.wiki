# Credits and License

Synced from the [mutex](https://github.com/yashmulgaonkar/mutex) repository (`README.md`, `NOTICE`, `THIRD_PARTY_NOTICES.md` and `LICENSE`).

## Credits

MutexSign is designed and written by **Yash Mulgaonkar**. The firmware, the OpenSCAD enclosure model, the web installer and the documentation are original work. Hardware and library credits below.

- **Adafruit**: the 14-segment FeatherWing displays, the rotary encoder, the NeoPixel ring, and the open-source Arduino libraries the firmware is built on.
- **Waveshare**: the ESP32-S3-Zero microcontroller board.
- **Espressif**: the ESP32-S3, the Arduino-ESP32 core, ESP-IDF, and [esptool-js](https://github.com/espressif/esptool-js), which powers the browser installer.
- Enclosure dimensions were taken from the manufacturers' public CAD data and datasheets (Waveshare ESP32-S3-Zero, Adafruit PID 1643, PID 5880 and the 0.54" quad alphanumeric FeatherWing). Those models are not distributed with this project.

## License

All original firmware, enclosure models (OpenSCAD source and exported files such as STL and 3MF), tools and documentation are licensed under **[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/)** (`SPDX-License-Identifier: CC-BY-NC-SA-4.0`). The full text is in [`LICENSE`](https://github.com/yashmulgaonkar/mutex/blob/main/LICENSE).

- **Attribution:** credit the author, link to the repository and the license, and indicate if you made changes.
- **NonCommercial:** you may not use the material for commercial purposes without separate permission from the author.
- **ShareAlike:** adaptations must be released under the same license.

### Required attribution (NOTICE)

```
mutex by Yash Mulgaonkar
https://github.com/yashmulgaonkar/mutex
Licensed under CC BY-NC-SA 4.0
https://creativecommons.org/licenses/by-nc-sa/4.0/
```

Indicate if changes were made. Do not imply endorsement by the licensor.

### Enclosure files and MakerWorld

The printable STL and 3MF files are published on **MakerWorld** and carry the same license (CC BY-NC-SA 4.0). If you re-upload or remix them, choose the matching license and keep the attribution above. Commercial use, including selling printed parts or kits, needs separate written permission.

## Third-party components

Third-party code is **not** covered by the CC BY-NC-SA license and keeps its own terms.

| Component | License |
| --------- | ------- |
| [esptool-js](https://github.com/espressif/esptool-js) 0.5.7 (vendored in `webflasher/vendor/`) | Apache-2.0 |
| [pako](https://github.com/nodeca/pako) (inside esptool-js) | MIT AND Zlib |
| [Arduino-ESP32 core](https://github.com/espressif/arduino-esp32) | LGPL-2.1 |
| [ESP-IDF](https://github.com/espressif/esp-idf) and bundled components | mostly Apache-2.0 |
| [Adafruit LED Backpack Library](https://github.com/adafruit/Adafruit_LED_Backpack) | MIT |
| [Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library) | BSD |
| [Adafruit BusIO](https://github.com/adafruit/Adafruit_BusIO) | MIT |
| [Adafruit seesaw Library](https://github.com/adafruit/Adafruit_Seesaw) | BSD (core files); `seesaw_neopixel` is LGPL |
| [Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) | LGPL-3.0 |

The libraries PlatformIO downloads are compiled into the published firmware images. The complete firmware source is public, so you can rebuild with a modified LGPL library (see [[Software Setup]]). Details: [`THIRD_PARTY_NOTICES.md`](https://github.com/yashmulgaonkar/mutex/blob/main/THIRD_PARTY_NOTICES.md). This is informational, not legal advice.

## Trademarks

Adafruit, Waveshare, Espressif, STEMMA QT and the other product names are trademarks of their owners. This project is independent and not affiliated with or endorsed by them.
