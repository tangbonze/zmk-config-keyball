# zmk-config-keyball

**English** · [简体中文](./README.zh-CN.md)

> **Current branch:** **`DYA`** — `cormoran/zmk` `main+dya` + Zephyr 4.1 + DYA Studio

Unified ZMK firmware repository for the **Keyball39 / 44 / 61** split keyboard, maintained across three branches: **`zmk-studio`** (default), **`DYA`**, and **`zmk-vial`**.

> **Common across all branches:** **BLE-preferred output** by default via [`tangbonze/zmk-ble-priority`](https://github.com/tangbonze/zmk-ble-priority) (automatic USB fallback whenever BLE is disconnected; `&out OUT_TOG` switches at runtime), plus **USB Raw HID (`0xFF69`)** via [`tangbonze/zmk-control-hid`](https://github.com/tangbonze/zmk-control-hid) for automatic detection, version checking, and one-click DFU in **[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)**.

## Firmware Branches & Comparison

| Branch | ZMK Base | Configurator | Connection | Key Features | Variants |
| --- | --- | --- | --- | --- | --- |
| [`zmk-studio (default)`](https://github.com/tangbonze/zmk-config-keyball/tree/zmk-studio) | Official ZMK `v0.3.0` | [ZMK Studio](https://zmk.studio/) | USB (unlocked by default) | Stable official ZMK release, visual keymap & layer editing, PMW3610 trackball (Auto-Mouse / Scroll / Snipe) | 3 sizes × 4 layouts × OLED/nice!view |
| **`DYA`** (current) | `cormoran/zmk` `main+dya` + Zephyr 4.1 | [DYA Studio](https://studio.dya.cormoran.works/) | USB & Web Bluetooth | Runtime macros/combos/tap dance, live trackball tuning (Scroll/Snip layers & speed), BLE profile manager, OS detection & auto default layer, chatter diagnostics, watchdog, battery history, ZMK KeyTester (WebHID) | 3 sizes × 4 layouts × OLED/nice!view |
| [`zmk-vial`](https://github.com/tangbonze/zmk-config-keyball/tree/zmk-vial) | Official ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial) | [Vial](https://vial.rocks/) / Vial desktop | USB + BLE (Vial desktop) | QMK/Vial-compatible keymap, 16 macros, 8 tap dances, 8 combos, 8 key overrides, runtime trackball settings & keycodes, matrix tester, QMK settings | 3 sizes × 4 layouts × OLED/nice!view |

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

## Firmware Variants (`DYA`)

Download from **[GitHub Releases (`DYA-v1.1.0`)](https://github.com/tangbonze/zmk-config-keyball/releases/tag/DYA-v1.1.0)**, **[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)**, or **GitHub Actions → latest run → Artifacts → `zmk-firmware`**:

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

## Using DYA Studio

1. Flash both halves (`rb`/`db`/`nb`: right = central; `lb`: left = central) and open <https://studio.dya.cormoran.works/> in Chrome/Edge (or Android Chrome / iOS Bluefy).
2. Connect to the **central half (right for `rb`/`db`/`nb`, left for `lb`)** (`Keyball{39|44|61} by Keebnerd`) via **USB (Web Serial)** or **Bluetooth (Web Bluetooth)**.
3. `CONFIG_ZMK_STUDIO_LOCKING=n` keeps Studio **unlocked by default**.

### DYA Extended Features
- **Keymap Editor** with live key highlighting
- **Runtime Macros, Combos & Tap Dance** edited in browser without reflashing
- **BLE Connection Management** (rename, switch, unpair profiles)
- **OS Detection & Automatic Default Layer**
- **Device Settings** (idle/sleep timeouts synced to peripheral half)
- **Diagnostics:** chatter detection, watchdog, battery history
- **Live Trackball Tuning:** CPI, axis scaling/rotation/inversion, inertia, scroll/snipe layers & speeds
- **ZMK KeyTester (WebHID Physical Matrix):** connect the central half (right for `rb`/`db`/`nb`, left for `lb`) via USB and open
  <https://tangbonze.github.io/zmk-keyboard-tester/?config=https://github.com/tangbonze/zmk-config-keyball>

> ⚠️ `cormoran/zmk` (`main+dya`) is experimental; if stability matters most, use the default `zmk-studio` branch.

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

Prebuilt `.uf2` files are available under [GitHub Releases (`DYA-v1.1.0`)](https://github.com/tangbonze/zmk-config-keyball/releases/tag/DYA-v1.1.0), [KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/), or **Actions → latest `DYA` run → Artifacts → `zmk-firmware`**.

To build locally with `cormoran/zmk` (`main+dya`) + Zephyr 4.1:
```bash
west init -l config --mf west-isolated.yml
west update --narrow
west zephyr-export
west zmk-build -d ./build -q
```

## Dependencies

- [cormoran/zmk](https://github.com/cormoran/zmk) (`main+dya` + Zephyr 4.1)
- DYA Studio modules: `zmk-driver-pmw3610-with-custom-studio-rpc`, `zmk-module-runtime-input-processor`, `zmk-module-ble-management`, `zmk-module-settings-rpc`, `zmk-feature-custom-settings`, `zmk-feature-os-detection`, `zmk-feature-default-layer`, `zmk-feature-runtime-macro`, `zmk-feature-runtime-combo`, `zmk-feature-runtime-tapdance`, `zmk-feature-device-info`, `zmk-feature-watchdog`, `zmk-module-battery-history`
- [tangbonze/zmk-matrix-tester](https://github.com/tangbonze/zmk-matrix-tester) (WebHID physical matrix)
- [tangbonze/zmk-control-hid](https://github.com/tangbonze/zmk-control-hid) (`0xFF69` USB Raw HID)
- [tangbonze/zmk-ble-priority](https://github.com/tangbonze/zmk-ble-priority) (BLE-preferred output)

## License

MIT
