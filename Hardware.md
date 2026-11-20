# Hardware

![The printed parts (photo placeholder)](assets/images/placeholder-parts.png)

**Pages in this section**

- **Hardware** (this page): bill of materials, what to measure, printing notes
- [[Assembly|Hardware Assembly]]: wiring and the build order

For installing the firmware, see [[Software Setup]].

## Bill of materials

| Qty | Item | Notes | Link |
| --- | ---- | ----- | ---- |
| 1 | **Waveshare ESP32-S3-Zero** | The microcontroller: ESP32-S3, 4 MB flash, native USB-C. Its tiny size (18 × 23.5 mm) lets it sit in the left end cap. Solder pads for 3V3, GND, SDA and SCL | [Waveshare wiki](https://www.waveshare.com/wiki/ESP32-S3-Zero) |
| 3 | **Adafruit 0.54" Quad Alphanumeric FeatherWing** | The 14-segment displays (HT16K33), 4 characters each, 12 in total. Any LED color. Mounted edge to edge. Needs two solder jumpers (see [[Hardware Assembly]]) | [Adafruit](https://www.adafruit.com/?q=0.54%22+quad+alphanumeric+featherwing) |
| 1 | **Adafruit I2C STEMMA QT Rotary Encoder with NeoPixel** (PID 5880) | The knob: rotation, push button and one RGB LED over I2C (address `0x36`) | [Adafruit 5880](https://www.adafruit.com/product/5880) |
| 1 | **Adafruit NeoPixel Ring, 12 LEDs** (PID 1643) | The light ring at the knob end. About 36.8 mm outer diameter | [Adafruit 1643](https://www.adafruit.com/product/1643) |
| 3 | STEMMA QT / Qwiic cables (JST-SH 4-pin) | Display to display (2) and last display to the encoder (1). Short ones; measure your build | [Adafruit](https://www.adafruit.com/?q=STEMMA+QT+cable) |
| 1 | STEMMA QT cable with bare ends ("pigtail") | Solder the bare ends to the ESP32's 3V3, GND, SDA, SCL pads and plug the other end into the first display | [Adafruit](https://www.adafruit.com/?q=STEMMA+QT+JST+SH+4-pin+cable+female+socket) |
| 1 | USB-C **data** cable | Power and flashing. The cable's plug must fit the 12.5 × 8.5 mm opening in the back of the capsule | |
| 3 | Hookup wire | DIN, 5V and GND from the ESP32 to the ring's solder pads | |
| 8 | M2 × 6 mm flat-head screws | 3 fix the encoder carrier, 3 fix the left cap, 2 hold the ESP32 brace | |
| 4 | M2.5 × 5-6 mm self-tapping screws | Encoder board to the carrier | |
| 2 | M3 heat-set inserts (5.5 mm hole, 8 mm deep) + 2 M3 screws | The monitor clip (screw length to suit your clip) | |
| 1 | Smoked / tinted acrylic, **159 × 24 × 3 mm** | The window in front of the displays. Laser-cut (the SCAD exports the outline), or print a thin translucent one | |
| | Filament | PETG is a good default (the sign sits on a warm monitor). **Translucent** for the diffuser, an **opaque** color for the knob | |

Tools: soldering iron and solder, a small screwdriver, a 3D printer, optionally a heat-set insert tip and CA glue for tuning the friction joint.

The firmware and web portal need nothing else: no cloud account, no API keys.

## Measure first

The enclosure is a parametric OpenSCAD model, [`mutex_capsule.scad`](https://github.com/yashmulgaonkar/mutex/blob/main/enclosure/capsule/mutex_capsule.scad). Part dimensions vary between batches, so measure these on **your** parts before printing and set them in the file (or the OpenSCAD Customizer):

| Parameter | What to measure |
| --------- | --------------- |
| `monitor_depth` | Thickness of the top edge of **your monitor** (default 20 mm) |
| `shaft_len` | Length of the encoder's D-shaft above its board (default 22 mm) |
| `enc_hole_spacing` | Square spacing of the encoder's four mounting holes (default 20.32 mm) |
| `disp_d` | Depth of the display module, PCB front to display face (default 7.7 mm) |

Changed a default? Re-export the STL/3MF files from OpenSCAD afterwards.

## Printing the parts

Printable STL and 3MF files are published on **MakerWorld**. If you export your own from the SCAD file, choose the part with `part = "..."` and use these orientations:

| Part | Orientation and notes |
| ---- | --------------------- |
| `body` | Standing on its right end; no supports |
| `left_cap` | Standing on its flat front face, **USB end up**. Add a support under the spigot's front flat (about 2.2 mm above the bed, 5 mm out from the dome) |
| `mcu_brace` | Top face down |
| `encoder_carrier` | Outer face down |
| `light_ring` (the diffuser) | **Back face down** (the small spigot on the bed, plug ring up). Use build-plate-only supports under the outer wall, about 1 mm tall. The 2 mm roof inside bridges an 8.7 mm gap, which PETG handles with part cooling. **Translucent** material |
| `knob` | Open face down, dome up. **Opaque** material |
| `clip` | On its end, with supports under the cradles |
| `window` / `window_2d` | Export the outline for laser cutting, or print |

`print_plate` arranges all parts for one build plate. If the diffuser-to-knob joint is too loose or too tight on your printer, change `fit_clr` in steps of 0.05 mm.

## Enclosure license note

The enclosure model and everything generated from it (STL, 3MF, renders) is licensed **CC BY-NC-SA 4.0**, like the rest of the project: share and adapt with credit, non-commercially, under the same license. Choose the matching license if you re-upload the files. See [[Credits and License]].
