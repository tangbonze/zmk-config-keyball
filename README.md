# zmk-config-keyball

**English** · [简体中文](./README.zh-CN.md)

> **Current branch:** **`zmk-vial`** — Official ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial)

Unified ZMK firmware repository for the **Keyball39 / 44 / 61** split keyboard, maintained across three branches: **`zmk-studio`** (default), **`DYA`**, and **`zmk-vial`**.

> **Common across all branches:** **BLE-preferred output** by default via [`tangbonze/zmk-ble-priority`](https://github.com/tangbonze/zmk-ble-priority) (automatic USB fallback whenever BLE is disconnected; `&out OUT_TOG` switches at runtime), plus **USB Raw HID (`0xFF69`)** via [`tangbonze/zmk-control-hid`](https://github.com/tangbonze/zmk-control-hid) for automatic detection, version checking, and one-click DFU in **[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)**.

## Firmware Branches & Comparison

| Branch | ZMK Base | Configurator | Connection | Key Features | Variants |
| --- | --- | --- | --- | --- | --- |
| [`zmk-studio (default)`](https://github.com/tangbonze/zmk-config-keyball/tree/zmk-studio) | Official ZMK `v0.3.0` | [ZMK Studio](https://zmk.studio/) | USB (unlocked by default) | Stable official ZMK release, visual keymap & layer editing, PMW3610 trackball (Auto-Mouse / Scroll / Snipe) | 3 sizes × 4 layouts × OLED/nice!view |
| [`DYA`](https://github.com/tangbonze/zmk-config-keyball/tree/DYA) | `cormoran/zmk` `main+dya` + Zephyr 4.1 | [DYA Studio](https://studio.dya.cormoran.works/) | USB & Web Bluetooth | Runtime macros/combos/tap dance, live trackball tuning (Scroll/Snip layers & speed), BLE profile manager, OS detection & auto default layer, chatter diagnostics, watchdog, battery history, ZMK KeyTester (WebHID) | 3 sizes × 4 layouts × OLED/nice!view |
| **`zmk-vial`** (current) | Official ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial) | [Vial](https://vial.rocks/) / Vial desktop | USB + BLE (Vial desktop) | QMK/Vial-compatible keymap, 16 macros, 8 tap dances, 8 combos, 8 key overrides, runtime trackball settings & keycodes, matrix tester, QMK settings | 3 sizes × 4 layouts × OLED/nice!view |

## About Keyball39 / 44 / 61

Unified firmware repository for the **Keyball** split trackball ergonomic keyboard family (**Keyball39**, **Keyball44**, and **Keyball61**) across **4 trackball layouts** and **2 display variants** (49 firmware targets per branch).

| Item | Detail |
| --- | --- |
| Microcontroller | nice!nano v2 / Pro Micro footprint nRF52840 |
| Models | **Keyball39** / **Keyball44** / **Keyball61** |
| Trackball Layouts | `rb` Right Ball (39/44/61) · `lb` Left Ball (39/44/61) · `db` Dual Ball (36/42/58) · `nb` No Ball (42/46/64) |
| Display | Onboard 0.91" SSD1306 OLED (`_oled`) **or** nice!view adapter (`_niceview`) |
| Split Role | `rb` / `db` / `nb`: **Right = Central** · `lb`: **Left = Central** |
| USB / BLE Name | Product: **`Keyball{39/44/61} by Keebnerd`** · Manufacturer: **`Keebnerd`** · BLE: **`Keyball{39/44/61}`** |

## Firmware Variants (`zmk-vial`)

Download from **[GitHub Releases (`zmk-vial-v1.0.1`)](https://github.com/tangbonze/zmk-config-keyball/releases/tag/zmk-vial-v1.0.1)**, **[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)**, or **GitHub Actions → latest run → Artifacts → `zmk-firmware`**:

| Artifact | Half | Description |
| --- | --- | --- |
| `keyball{39,44,61}_{rb,lb,db,nb}_{left,right}_oled.uf2` | Left / Right | Onboard SSD1306 OLED (24 files) |
| `keyball{39,44,61}_{rb,lb,db,nb}_{left,right}_niceview.uf2` | Left / Right | nice!view adapter (24 files) |
| `settings_reset.uf2` | Either half | Clear saved pairing & runtime settings |

### Flashing Steps
1. Connect one half over USB and double-tap the Reset button to enter UF2 bootloader mode.
2. Drag the matching `.uf2` file onto the mounted USB drive (`rb`/`db`/`nb`: right = central; `lb`: left = central).
3. If the halves fail to pair after switching firmware branches, flash `settings_reset.uf2` on both halves first, then re-flash the normal firmware.

> ⚠️ Always flash each half's matching file (`rb`/`db`/`nb`: right = central; `lb`: left = central). Swapping central/peripheral firmware leaves the keyboard unresponsive.

## Using Vial (ZMK-Vial)

1. Flash both halves (`rb`/`db`/`nb`: right = central; `lb`: left = central).
2. Connect the **central half (right for `rb`/`db`/`nb`, left for `lb`)** (`Keyball{39|44|61} by Keebnerd`) over **USB** and open [Vial](https://vial.rocks/) or the Vial desktop app. For wireless editing, pair over Bluetooth and click **Connect Bluetooth** in a BLE-capable Vial desktop build (`CONFIG_FT_VIAL_BLE=y`).
- **Keyboard name:** `Keyball{39|44|61} by Keebnerd` (BLE: `Keyball{39|44|61}`, USB manufacturer: `Keebnerd`; definition: `config/ft_vial/keyball{39|44|61}_{rb|lb|db|nb}/ft_vial_keyboard.h`)
- **Unlock combo:** Hold the two top-left keys on the left half when Vial asks to unlock

### Vial Features
- Real-time keymap & layer editing (persisted on-keyboard via ZMK runtime keymap settings)
- **16 Macros** (1024 B), **8 Tap Dances**, **8 Combos**, **8 Key Overrides**
- **Trackball tuning** (`ft_vial`): Auto-Mouse (`layer 4`, 700 ms), Scroll (`layer 5`), Snipe (`layer 6`), CPI/axis options & custom trackball keycodes
- Built-in **Matrix tester**, Bluetooth keys (under **User**), and partial QMK settings

## Keymap Layout

All Keyball models share a 7-layer keymap layout (`config/keyball*.keymap`):

| Index | Layer | Contents |
| --- | --- | --- |
| 0 | `QWRT` | Base QWERTY + thumb layer taps |
| 1 | `NUM` | Numbers and left-hand navigation arrows |
| 2 | `SYM` | Shifted symbols and Bluetooth profile controls |
| 3 | `FUN` | `F1`–`F12` function keys |
| 4 | `MOUSE` | Auto-mouse temporary layer (700 ms timeout) + L/M/R click |
| 5 | `SCROLL` | Trackball scroll layer |
| 6 | `SNIPE` | Precision slow-pointer layer |

> Pre-rendered `keymap-drawer` SVG diagrams are not currently generated for this multi-variant repository; inspect `config/keyball*.keymap` directly or edit visually in [KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/).

## Firmware Build

Prebuilt `.uf2` files are available under [GitHub Releases (`zmk-vial-v1.0.1`)](https://github.com/tangbonze/zmk-config-keyball/releases/tag/zmk-vial-v1.0.1), [KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/), or **Actions → latest `zmk-vial` run → Artifacts → `zmk-firmware`**.

To build locally with ZMK `main` + `tangbonze/zmk-vial`:
```bash
west init -l config
west update
west zephyr-export
# Build entries match build.yaml (board: nice_nano//zmk)
```

## Dependencies

- [zmkfirmware/zmk](https://github.com/zmkfirmware/zmk) (`main`)
- [tangbonze/zmk-vial](https://github.com/tangbonze/zmk-vial)
- [tangbonze/zmk-pmw3610-driver](https://github.com/tangbonze/zmk-pmw3610-driver)
- [badjeff/zmk-pmw3610-driver](https://github.com/badjeff/zmk-pmw3610-driver)
- [tangbonze/zmk-control-hid](https://github.com/tangbonze/zmk-control-hid) (`0xFF69` USB Raw HID)
- [tangbonze/zmk-ble-priority](https://github.com/tangbonze/zmk-ble-priority) (BLE-preferred output)

## License

MIT
