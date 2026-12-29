# zmk-config-keyball (zmk-studio)

Unified ZMK firmware repository for **Keyball39**, **Keyball44**, and **Keyball61**.

## Supported Layouts & Variants
- `rb`: Right Ball (39 / 44 / 61 keys, Right Central)
- `lb`: Left Ball (39 / 44 / 61 keys, Left Central)
- `db`: Dual Ball (36 / 42 / 58 keys, Right Central)
- `nb`: No Ball (42 / 46 / 64 keys, Right Central)
- Each layout builds both **OLED (`_oled`)** and **nice!view (`_niceview`)**, plus `settings_reset`.

## Branches
- `zmk-studio`: Official ZMK v0.3.0 (ZMK Studio unlocked + Control HID)
- `zmk-vial`: ZMK main + `tangbonze/zmk-vial` (Vial WebHID/BLE + Trackball + Control HID)
- `DYA`: Cormoran `main+dya` stack (DYA Studio + Runtime Macro/Combo/TapDance/InputProcessor + KeyTester + Control HID)
