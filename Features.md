# Features

Everything the firmware does, in one place. Settings named in **bold** can be changed from the [[Web Portal]] or the on-device menu. Ready to build it? Start at [[Hardware]].

## At a glance

- **12 characters** of 14-segment display (three 4-character Adafruit wings, edge to edge) with 13 message effects
- **Animated face** with moods, blinking, glancing, yawning and sleeping, plus an idle-face screensaver and periodic cameos
- **One rotary encoder** with a push button: browse presets, toggle BUSY/FREE, start a focus timer, open a settings menu
- **Encoder NeoPixel** and a **12-LED light ring** that follow what the display is doing
- **Focus timer** with an on-display countdown and a shrinking ring arc
- **Office hours**: blank the sign outside working hours and on weekends
- **Web portal**, **JSON API**, **USB serial commands**, and **captive portal** for first-time Wi-Fi setup
- **Browser-based firmware installer** (no toolchain), and settings that survive updates

## Text on the display

- Everything shown is **uppercase**: lowercase letters look poor on 14-segment displays, so the firmware converts all text.
- A message can be up to **64 characters**; the display shows 12 at a time. Short messages are **centered** (setting **Center short text**), long ones scroll or pan.
- A **`.`** after a character lights that character's decimal point instead of using a position.
- **Animation speed** (1-10) sets the step time of every effect, from about 385 ms down to 70 ms per step.
- **Display brightness** (0-15) uses the displays' 16 hardware dimming levels.

## Message effects

Each preset and each message carries its own effect and color.

| Effect | What it does |
| ------ | ------------ |
| `static` | Shows the text, centered. Scrolls if it is longer than 12 characters |
| `scroll` | Continuous marquee |
| `bounce` | Pans back and forth with a pause at each end; static when the text fits |
| `type` | Types the message with a blinking cursor, holds it, blanks, repeats |
| `flip` | Split-flap: random characters flicker, then settle left to right |
| `sparkle` | Segments sparkle in, the text holds, then it sparkles out |
| `rain` | Segments rain down and settle into the text, then rain away |
| `scan` | A bar sweeps across with a trail, then reveals the text |
| `spin` | A spinner on each end character with the text between them |
| `blink` | Flashes the text (about 650 ms on, 350 ms off) |
| `face` | The animated face (see below) |
| `fade` | The text stays still while the displays' brightness smoothly breathes from dim up to your brightness setting |
| `spinfade` | `spin` plus `fade`: spinners on the ends with breathing brightness (the default BUSY effect) |

## Animated face

The face is drawn on the middle eight characters: one eye near each end and the mouth in the middle.

- **Expressions:** `auto`, `happy`, `sad`, `angry`, `sleepy`, `dizzy`, `wink`, `surprised`, `talk`, `look`.
- **`auto`** blinks every couple of seconds (sometimes twice), glances left and right, and picks a random mood every 20-60 seconds.
- **Sleep:** after **Face sleeps after (min)** (default 15) the auto face yawns and falls asleep with a drifting "zZ". Any input wakes it, looking surprised. Set 0 to never sleep.
- **Idle face:** after **Idle face after (min)** with no input, the sign swaps whatever message it shows for the face until you touch it. The first click after that only wakes the sign, so you don't accidentally change your status. 0 = off.
- **Face cameo:** every **Face cameo every (s)** seconds the face pops in for 6 seconds (it looks around or smiles), then your message returns. 0 = off.

## Controls: the rotary encoder

| Gesture | What it does |
| ------- | ------------ |
| **Turn** | Browse presets. The display previews the preset (a dot on the last character means "click to apply") and the encoder LED shows its color. Times out after 6 seconds |
| **Click** | While browsing: apply the previewed preset. Otherwise: toggle between the first two presets (BUSY and FREE) |
| **Double-click** | Start the focus timer, or cancel it if one is running |
| **Triple-click** | Toggle the face; clicking again restores your previous message |
| **Long press** (0.7 s) | Open the settings menu (long press again to leave) |
| **Hold 4 seconds** | Show the network details (name, address) page by page |

Turn direction can be flipped with **Reverse encoder**.

### Settings menu

Long-press, turn to choose an item, click to edit it (a blinking dot marks edit mode), turn to change, click to go back. Settings are saved when you leave the menu, which also happens by itself after 20 seconds idle. Effects, faces and speed preview live on the display.

| Item | Range / values |
| ---- | -------------- |
| `BRIGHT` | Display brightness 0-15 |
| `SPEED` | Animation speed 1-10 |
| `EFFECT` | Cycles the effect of the current message |
| `FACE` | Cycles the face expressions |
| `LED` | Encoder LED mode: off, solid, breathe, rainbow, pulse |
| `LED LVL` | Encoder LED brightness 0-255 |
| `RING` | Light ring mode (previews while you turn) |
| `RING LVL` | Ring brightness 0-255 |
| `TIMER` | Timer length 0-95 min in steps of 5. Click to **start** it (its label is the first three letters of the current message) |
| `IDLEFACE` | Idle face delay, 0 = off |
| `CAMEO` | Cameo interval in seconds, 0 = off |
| `SLEEP` | Minutes until the auto face sleeps, 0 = never |
| `IP ADDR` | Shows network details |
| `EXIT` | Leave the menu |

## Focus timer

Double-click the knob (or use the menu or [[Web Portal]]) to start a timer of **Double-click timer (min)** (default 25, up to 99). The middle of the display shows `FOC 2459` style text (a 3-character label plus minutes and seconds, with a blinking colon). The encoder LED fades from green to red, the ring shows the time left as a shrinking arc, and both blink faintly in the last minute. At zero the display shows **TIME UP!** and the lights flash green and red for 6 seconds. Double-click again to cancel.

## Lights

**Encoder NeoPixel** (the single LED on the encoder). Highest priority first: new-message flash, menu, browse preview, off-hours (dark), timer done, timer progress, then the **LED mode**: `off`, `solid`, `breathe` (default), `rainbow`, `pulse` (heartbeat), in the current message's color.

**Light ring** (12 LEDs around the knob, behind a translucent diffuser). Modes: `status` (default), `off`, `solid`, `breathe`, `rainbow`, `wheel`, `comet`, `chase`, `sparkle`, `twinkle`, `fire`, `wipe`, `bounce`, `police`, `test`, `demo` (cycles the effects, 8 seconds each).

`status` mode makes the ring follow the display:

- each message effect has a matching ring animation, in step with the text
- the face's mood, blinks and gaze show as color and a moving highlight
- the timer shows as a shrinking arc, and menu values show as gauges
- a new message sends a burst of light down from the top
- browsing presets lights a marker for the preset's position

`test` lights 12 o'clock red, 3 green, 6 blue and 9 white with a dim moving dot: use it to check the ring's orientation (see [[Software Setup]], "Configuration constants").

## Office hours

Turn on **Office hours only** to blank the display, the encoder LED and the light ring (in `status` mode) outside **Hours start** to **Hours end** (default 07:00 to 18:00), and all day on weekends if **Off on weekends** is set. Any input wakes the sign for two minutes. The schedule needs the time, which the sign gets over the internet (NTP), so it only works once the sign has joined a Wi-Fi network with internet access. Set **Time zone (POSIX)** for your region.

## Wi-Fi and networking

- On boot the sign shows `WIFI` and tries your saved network for up to 15 seconds.
- If there is no saved network, or it cannot connect (or **Access-point only** is on), it starts its **own Wi-Fi access point**, `MUTEXSIGN-XXXX` (password `MUTEXSIGN`), with a **captive portal**: join it and the web portal opens by itself.
- On your home network the portal is at **`http://mutexsign.local`** (the **Hostname** setting) or the sign's IP address. Some phones (Android in particular) cannot resolve `.local` names, so use the IP address.
- At boot, and when you hold the knob for 4 seconds or choose `IP ADDR`, the display pages through the network details one item at a time.
- An optional **access key** protects the API: the portal page then asks for the key before it can show or change anything. Until you set one, the portal and API are open to anyone on the network.

## Boot sequence

Lamp test (all characters light up one by one, then switch off), `WIFI` while connecting, the network details pages, then your last message returns.

## What is remembered

Saved in flash and kept across power cycles and "Update app only" installs: all settings, up to **24 presets** (64 characters each), the current message, effect and color, the ring mode and brightness, your Wi-Fi network, and the access key.

## Default presets

| # | Text | Effect | Color |
| - | ---- | ------ | ----- |
| 1 | BUSY | `spinfade` | red `FF0000` |
| 2 | FREE | `flip` | green `00FF20` |
| 3 | IN A MEETING | `scroll` | red-orange `FF1000` |
| 4 | ON A CALL | `scan` | `FF0040` |
| 5 | FOCUS TIME | `sparkle` | purple `8000FF` |
| 6 | HEADS DOWN - PING ME LATER | `scroll` | purple `8000FF` |
| 7 | BRB | `type` | amber `FFA000` |
| 8 | LUNCH | `rain` | orange `FF6000` |
| 9 | COME IN | `flip` | green `00FF60` |
| 10 | auto | `face` | blue `00A0FF` |
| 11 | AWAY | `blink` | dim grey `404040` |

The first two presets are what a single **click** toggles between. Edit, reorder and add presets in the [[Web Portal]].
