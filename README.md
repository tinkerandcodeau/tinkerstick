# TinkerStick

A joystick remote for Home Assistant, by Tinker & Code. You push the stick in one
of 8 directions or press it, and Home Assistant runs the action you chose. A
16-LED ring lights the direction you push and can show levels or colours sent by
your automations. It runs ESPHome, needs no cloud, and is powered over USB-C.

Setup page and web installer: https://tinkerandcodeau.github.io/tinkerstick/

## Hardware

ESP32-C3 Super Mini, HW-504 joystick, 16 × WS2812 ring.

| Part | Pin | C3 |
|---|---|---|
| Joystick | VCC (labelled +5V) | **3V3** |
| Joystick | VRx / VRy / SW | GPIO0 / GPIO1 / GPIO4 |
| Ring | 5V / DIN | 5V (USB) / GPIO10 |
| All | GND | GND |

## Repository layout

| Path | What it is |
|---|---|
| `tinkerstick-esp32c3.yaml` | Board file: pins, version, update URL, stick and ring tuning |
| `common/tinkerstick-core.yaml` | Shared config: stick, ring, events, settings, Wi-Fi onboarding, updates |
| `tinkerstick-blueprint.yaml` | Blueprint for **Flat** mode: one action per direction and press |
| `tinkerstick-channels-blueprint.yaml` | Blueprint for **Channels** mode: 4 channels, each with scroll, left/right and presses |
| `static/index.html` | Setup page with the USB web installer (GitHub Pages) |
| `scripts/` | Write the OTA and web-installer manifests |
| `.github/workflows/` | `ci.yml` builds every push; `release.yml` builds and publishes releases |

## Releasing (same process as TinkerRing)

1. Bump `firmware_version` in `tinkerstick-esp32c3.yaml` and push to `main`.
2. On GitHub, publish a release tagged `v<firmware_version>`, for example `v0.1.0`.
   The workflow refuses a tag that doesn't match. The release title becomes the
   update summary shown in Home Assistant.
3. `release.yml` compiles the firmware, attaches the `.factory.bin` and `.ota.bin`
   to the release, and publishes the setup page and manifests to GitHub Pages.

The Pages site also keeps the OTA files of the last 5 releases. A stick that
checked before a new release can still install the version it was offered.

Each stick checks
`https://tinkerandcodeau.github.io/tinkerstick/firmware/tinkerstick-esp32c3/manifest.json`
once a day. Home Assistant's **Firmware** entity then offers the update.

To rebuild an existing release: Actions → Release → Run workflow, then enter the tag.

### One-time GitHub setup

- The repository must be **public**, because devices and Home Assistant fetch
  the manifest and the blueprint without signing in.
- Settings → Pages → Source: **GitHub Actions**.
- Settings → Actions → General: **Read and write permissions**.

## Flashing a unit

Use the **Connect** button on the setup page (Chrome or Edge, USB-C data cable),
or flash locally:

```bash
pip install -r requirements.txt
esphome run tinkerstick-esp32c3.yaml
```

No Wi-Fi details are compiled in, so one binary works for every unit. Each unit
names itself `tinkerstick-xxxxxx` from its MAC address. Keep the stick centred
while it boots, because it calibrates the centre at startup.

## Modes

Choose the mode with the stick's **Mode** setting in Home Assistant, then use the
matching blueprint.

**Flat** (default): each push and press is its own action.

| Input | Event |
|---|---|
| 8 directions | `up`, `up_right` … `up_left` |
| Held (after 0.5 s, every 0.25 s) | `<dir>_repeat` |
| Stick press | `click`, `double_click`, `long_press` |

**Channels** works like the IKEA BILRESA, and like the original JoyDeck's media mode.

1. Push **up, right, down or left** to select that channel (`ch_enter_<dir>`).
   The ring keeps that quarter lit in the channel's colour: blue, green, orange
   or purple.
2. In the channel, **up/down** scroll (`ch_up` / `ch_down`, repeating while
   held as `ch_up_repeat` / `ch_down_repeat`). **Left/right** fire `ch_left` /
   `ch_right`. **Click** and **double-click** fire `ch_click` / `ch_double_click`.
3. A **long press** goes back to channel selection (`ch_exit`). This also happens
   after **Channel timeout** seconds of no use (0 = never).

The **Channel** sensor shows the selected channel (`up`, `right`, `down`, `left`,
or `none`). While selecting a channel, diagonals and presses still send their
flat events. Inside a channel, diagonals do nothing. Change the channel colours
with the `ch_*_color` substitutions.

## What Home Assistant sees

| Entity | Use |
|---|---|
| **TinkerStick** (event, the device's main entity, e.g. `event.tinkerstick_820130`) | The events listed under Modes |
| **Direction** (text) | Current direction or `centre` |
| **Mode** (select) | Flat or Channels |
| **Channel** (text) | Selected channel in Channels mode, `none` while selecting, `off` in Flat mode |
| **Channel timeout** (number) | Seconds before a channel deselects itself (0 = never) |
| **Accent** (light) | Colour and brightness of the ring feedback. Off = no feedback |
| **Dead zone** (number) | How far to push before a direction counts (default 0.45) |
| **Recalibrate centre** (button) | Re-zero the stick |
| **Firmware** (update) | New releases |
| **Stick button**, **Restart** | Diagnostics |

Automations can draw on the ring:

- `esphome.tinkerstick_xxxxxx_show_level` (`level` 0–100) shows a bar for 1.5 s.
- `esphome.tinkerstick_xxxxxx_show_color` (`red`, `green`, `blue`, `duration_ms`;
  0 = until the stick is next used) shows a solid colour.

## Status

`esphome config` passes on ESPHome 2026.12.1. The first CI build is also the
first full compile of the lambdas, so check that it is green before flashing a
batch.

## Licence and case

The firmware is original to Tinker & Code. It started from the JoyDeck C3
experiment, but no DGVeLab code is used. The JoyDeck case parts are DGVeLab's
(Maker License: no commercial use). They are not part of this repository, and
the TinkerStick needs its own case before it is sold.
