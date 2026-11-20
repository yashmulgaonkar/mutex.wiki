# API and Serial

Besides the [[Web Portal]], the sign can be controlled by scripts: a small **JSON API** over HTTP and a **USB serial** command line. Handy for a Stream Deck, Home Assistant, a calendar hook that sets IN A MEETING, or a shell alias.

## HTTP API

Base URL: `http://mutexsign.local` (or the sign's IP). Every endpoint accepts a plain **GET** (parameters in the query string) or a **POST** form, and answers `{"ok":true}` (or JSON for `/api/state`).

If you set an **access key**, add `key=<your key>` to every call. Without or with a wrong key the sign answers `401`.

| Endpoint | Parameters | What it does |
| -------- | ---------- | ------------ |
| `/api/state` | | Returns the current state as JSON (see below) |
| `/api/show` | `text`, `mode`, `color` | Show a message now. `mode` is an effect name (or its number); `color` is hex `RRGGBB` (no `#` in URLs). Missing `mode`/`color` keep the current ones |
| `/api/preset` | `i` | Apply preset number `i` (**0** is the first preset) |
| `/api/face` | `e` | Show a face expression: `auto`, `happy`, `sad`, `angry`, `sleepy`, `dizzy`, `wink`, `surprised`, `talk`, `look` |
| `/api/timer` | `min`, `label` | Start a focus timer of `min` minutes (1-99) with a 3-letter `label`. `min=0` stops it |
| `/api/presets` | `data` | Replace **all** presets. `data` is one line per preset: `mode\|RRGGBB\|text`, joined with newlines (max 24) |
| `/api/ring` | `m`, `b` | Ring mode `m` (a ring mode name) and/or brightness `b` (0-255) |
| `/api/settings` | see below | Change any of the settings and save them |
| `/api/wifi` | `ssid`, `pass`, `aponly` | Save Wi-Fi and **reboot**. `aponly=1` forces access-point-only |

Effect names: `static`, `scroll`, `bounce`, `type`, `flip`, `sparkle`, `rain`, `scan`, `spin`, `blink`, `face`, `fade`, `spinfade`. Ring modes: `off`, `status`, `solid`, `breathe`, `rainbow`, `wheel`, `comet`, `chase`, `sparkle`, `twinkle`, `fire`, `wipe`, `bounce`, `police`, `test`, `demo`.

### Examples

```bash
# show a message (spaces must be URL-encoded; --data-urlencode does it for you)
curl -G http://mutexsign.local/api/show \
  --data-urlencode "text=BACK AT 3PM" -d mode=scroll -d color=FFA000

# apply the first preset (BUSY)
curl "http://mutexsign.local/api/preset?i=0"

# 25-minute focus timer, then stop it
curl "http://mutexsign.local/api/timer?min=25&label=FOC"
curl "http://mutexsign.local/api/timer?min=0"

# with an access key
curl "http://mutexsign.local/api/preset?i=1&key=MYKEY"

# read the state
curl http://mutexsign.local/api/state
```

### `/api/settings` parameters

Send only what you want to change. Values are clamped to their range.

| Parameter | Range |
| --------- | ----- |
| `brightness` | 0-15 |
| `speed` | 1-10 |
| `ledMode` | 0 off, 1 solid, 2 breathe, 3 rainbow, 4 pulse |
| `ledBright` | 0-255 |
| `idleFace` | 0-60 (minutes) |
| `cameo` | 0-600 (seconds) |
| `sleepMin` | 0-120 (minutes) |
| `focusMin` | 1-99 |
| `center`, `encReverse`, `schedOn`, `weekendsOff` | 0 or 1 |
| `hourOn` / `hourOff` | 0-23 / 1-24 |
| `tz` | POSIX time zone string |
| `host` | mDNS hostname (applied after a reboot) |
| `newkey` | New access key; `-` removes the key |

### `/api/state`

Returns JSON with the current `text`, `mode`, `color` (`#RRGGBB`), `preset` (index, or -1), `timerLeft` (seconds), `ip`, `ap` (true in access-point mode), the settings object `s`, the `presets` list (`t` text, `m` mode, `c` color), and the lists of valid `modes`, `faces`, `ledModes` and `ringModes`.

## USB serial

Connect to the ESP32-S3's USB port at **115200 baud** (for example `pio device monitor`, or any serial terminal). Type a command and press Enter; the sign answers `OK`. Commands are case-insensitive; text you send is shown uppercase.

| Command | What it does |
| ------- | ------------ |
| `MSG <text>` | Show text, keeping the current effect and color |
| `SHOW <mode> <RRGGBB> <text>` | Show text with an effect and color |
| `PRESET <n>` | Apply preset `n` (0 is the first) |
| `FACE <expression>` | Show a face expression |
| `MODE <effect>` | Change the effect of the current message |
| `COLOR <RRGGBB>` | Change the color of the current message |
| `BRIGHT <0-15>` | Set display brightness (saved) |
| `TIMER <min> [label]` | Start a focus timer (`TIMER 0` stops it) |
| `WIFI ssid,password` | Save Wi-Fi and reboot |
| `IP` | Print the sign's address (`IP 192.168.x.x` or `AP 192.168.4.1`) |
| `TEST [OFF]` | Light every segment of every character; `TEST OFF` returns to normal |
| `RING [effect\|0-255]` | With no argument lists the ring modes; with a name sets the ring mode; with a number sets the ring brightness |

At boot the sign also prints its status here: the address and `http://<hostname>.local`, and warnings such as `Display 1 not found (0x71) - check A0/A1 solder jumpers` or `Encoder not found (0x36)`.

## Related

[[Web Portal]] · [[Features]] · [[Troubleshooting]]
