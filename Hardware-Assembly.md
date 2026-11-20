# Hardware Assembly

Part of [[Hardware]]. Wiring and the physical build for the bill of materials. Software setup is on [[Software Setup]].

![The assembled capsule on a monitor (photo placeholder)](assets/images/placeholder-assembled.png)

The capsule is a tube with a flat front (the display side) and a USB-C opening at the back. From left to right: the **left cap** (holds the ESP32-S3-Zero), the **body** (window and the three display boards), the **encoder carrier** (encoder and light ring), the **diffuser** and the **knob**. A clip under the body hooks over the top of your monitor.

## Wiring

Everything except the light ring is one I2C bus, daisy-chained with STEMMA QT cables:

```
ESP32-S3-Zero --pigtail--> display LEFT --QT--> display MIDDLE --QT--> display RIGHT --QT--> encoder
   (3V3, GND, SDA, SCL)      0x70               0x71 (jumper A0)       0x72 (jumper A1)       0x36
```

| Connection | Details |
| ---------- | ------- |
| I2C pigtail | Solder the bare wires to the ESP32-S3-Zero's **3V3, GND, SDA, SCL** pads. SDA is **GPIO3** and SCL is **GPIO4** (set in `platformio.ini`, see [[Software Setup]]) |
| Display addresses | The left wing keeps its default `0x70`. Bridge solder jumper **A0** on the **middle** wing (`0x71`) and **A1** on the **right** wing (`0x72`) |
| Encoder | Address `0x36`, no jumpers. It needs the seesaw firmware it ships with |
| Light ring | Three wires: **DIN** to **GPIO6**, **5V** to the ESP32's 5V pin, **GND** to GND. Use the ring's *Data In*, *GND* and *5V* pads (not *Data Out*) |
| Power | The ESP32's USB-C port powers everything. The default ring brightness is low (64 of 255), so the USB supply is plenty |

The ring's pads are on its back. The carrier is designed so the three wired pads line up with wire slots when the ring is rotated as in the model, which is why the ring has to be seated the right way (step 6).

## Print the parts

See [[Hardware]] for the orientation of each part. Print the **diffuser** (translucent) and the **knob** (opaque) first if you want to check the friction joint early: they are short parts.

## Build order

![The parts laid out in build order (photo placeholder)](assets/images/placeholder-parts.png)

### 1. Prepare the boards

1. Solder the bare ends of the STEMMA QT pigtail to the ESP32-S3-Zero's 3V3, GND, SDA and SCL pads.
2. Bridge A0 on the middle display wing and A1 on the right display wing.
3. Solder the three ring wires (DIN, 5V, GND) to the ring's back pads and to the ESP32 (GPIO6, 5V, GND). Keep the wires short and flexible: they run through slots in the carrier into the body.
4. Try the electronics on the bench before closing the case: flash the firmware ([[Software Setup]]), check that all three displays and the encoder are found, and run the lamp test.

### 2. ESP32-S3-Zero into the left cap

The board sits in a pocket in the cap's spigot face, **components facing into the capsule, USB-C toward the back**, about 1 mm below the face. Two small lips at the USB end and the solid pocket wall at the antenna end hold it; wire channels run along both long edges for the soldered wires.

1. Place the board in the pocket, components up (toward the inside of the capsule).
2. Fit the **cross-brace** (`mcu_brace`) across the board and fix it to the cap face with **2 × M2 × 6 flat-head screws**. Its two fingers press the board's bare 2 mm edge strips, clear of the BOOT/RESET buttons.

The cap also has two small stoppers that keep the display boards from sliding toward it.

### 3. Window and displays into the body

1. Slide the **window** (159 × 24 × 3 mm acrylic) into the body **from the left end**, behind the front wall, until it reaches the stop near the right end. The left cap's spigot holds its left end later.
2. Connect the I2C chain (ESP32 pigtail, display to display, last display to the encoder cable) and slide the three display boards into the rails, butted **edge to edge**, display faces toward the window.

### 4. Encoder on the carrier (do this on the bench)

1. Screw the encoder board to the **encoder carrier** with the **M2.5 × 5-6 mm self-tapping screws**, from the encoder side. The pilot holes are blind, so a long screw can't reach the ring.
2. Seat the **NeoPixel ring** in the carrier's outer face: **rotate it so the three wired pads sit over the three wire slots**, feed the wires through, and press it in until the three latches click. To remove it later, push a pin into each latch's slot and lift the ring.

### 5. Close the capsule

1. Slide the carrier into the body's **right end**; its spigot is keyed by the flat front. Fix it with **3 × M2 × 6 flat-head screws** through the countersunk holes in the body wall (back, top, bottom). The heads end up flush.
2. Push the **left cap** onto the body's left end and fix it with **3 × M2 × 6 flat-head screws** (top, bottom and back-lower; the straight back is the USB-C opening).

### 6. Diffuser and knob

1. Press the **diffuser** onto the **knob**: the diffuser's ring of eight small arcs goes into the knob's skirt, and its gaps fall over the knob's eight ribs. It fits in any of eight rotations. A dot of CA glue is optional.
2. Press the joined pair onto the encoder's **D-shaft** (flat side matched). The diffuser should now float about **1.6 mm** off the carrier, so you can still **push the knob to click** the encoder button, and turn it freely.

If the push-click doesn't work, see [[Troubleshooting]].

### 7. Monitor clip

1. Press the two **M3 heat-set inserts** into the bosses on the underside of the body.
2. Fix the **clip** with the two M3 screws and hook it over the top of your monitor. If it sits at the wrong depth, adjust `front_offset` and `monitor_depth` in the SCAD file.

### 8. Power on

Plug a USB-C data cable into the opening at the back. You should see the lamp test sweep across the display. Continue with [[Software Setup]] if the firmware isn't installed yet, then the [[Web Portal]].

## Notes

- The USB-C opening is 12.5 mm wide and 8.5 mm tall: check your cable's plug fits before you close the case.
- The cable can stay connected for power and for later firmware updates ([[Updates]]).
- Everything is designed around the Adafruit and Waveshare parts listed in the [[Hardware]] bill of materials. Other boards need different CAD dimensions.

## Related

[[Hardware]] · [[Software Setup]] · [[Troubleshooting]]
