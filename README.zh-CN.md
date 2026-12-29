# zmk-config-keyball

[English](./README.md) · **简体中文**

> **当前分支：** **`zmk-vial`** — 官方 ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial)

**Keyball39 / 44 / 61** 分体键盘的统一 ZMK 固件仓库，提供三个分支：**`zmk-studio`**（默认）、**`DYA`** 与 **`zmk-vial`**。

> **全分支通用特性：** 通过 [`tangbonze/zmk-ble-priority`](https://github.com/tangbonze/zmk-ble-priority) 默认启用 **蓝牙优先输出**（BLE 未连接时自动回退 USB，`&out OUT_TOG` 可运行时切换）；内置 [`tangbonze/zmk-control-hid`](https://github.com/tangbonze/zmk-control-hid)（**USB Raw HID `0xFF69`**），支持在 **[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)** 中自动识别机型/分支/版本与一键进 DFU。

## 固件分支与功能对比

| 分支 | ZMK 底座 | 改键工具 | 连接方式 | 核心特性 | 变体 |
| --- | --- | --- | --- | --- | --- |
| [`zmk-studio (默认)`](https://github.com/tangbonze/zmk-config-keyball/tree/zmk-studio) | 官方 ZMK `v0.3.0` | [ZMK Studio](https://zmk.studio/) | USB（默认解锁） | 官方稳定版，可视化改键与层级编辑，PMW3610 轨迹球（自动鼠标/滚轮/狙击） | 3 尺寸 × 4 布局 × 双屏 |
| [`DYA`](https://github.com/tangbonze/zmk-config-keyball/tree/DYA) | `cormoran/zmk` `main+dya` + Zephyr 4.1 | [DYA Studio](https://studio.dya.cormoran.works/) | USB 与 Web Bluetooth | 运行时宏/组合键/Tap Dance、轨迹球实时调参（滚轮/狙击层与速度）、BLE 配置档管理、OS 识别与自动默认层、抖键诊断、看门狗、电池历史、ZMK KeyTester 物理矩阵测试 | 3 尺寸 × 4 布局 × 双屏 |
| **`zmk-vial`**（当前） | 官方 ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial) | [Vial](https://vial.rocks/) / Vial 桌面端 | USB + BLE（Vial 桌面端） | QMK/Vial 兼容改键、16 宏、8 Tap Dance、8 组合键、8 Key Override、轨迹球动态设置与键码、矩阵测试、QMK 设置 | 3 尺寸 × 4 布局 × 双屏 |

## 关于 Keyball39 / 44 / 61

**Keyball** 分体轨迹球人体工学键盘家族（**Keyball39**、**Keyball44**、**Keyball61**）统一固件仓库，覆盖 **4 种轨迹球布局** 与 **2 种屏幕方案**（每分支共 49 个构建目标）。

| 项目 | 说明 |
| --- | --- |
| 微控制器 | nice!nano v2 / Pro Micro 兼容 nRF52840 |
| 机型 | **Keyball39** / **Keyball44** / **Keyball61** |
| 轨迹球布局 | `rb` 右球（39/44/61）· `lb` 左球（39/44/61）· `db` 双球（36/42/58）· `nb` 无球（42/46/64） |
| 显示 | 板载 0.91" SSD1306 OLED（`_oled`）**或** nice!view 扩展板（`_niceview`） |
| 主从角色 | `rb` / `db` / `nb`：**右手 = 主机** · `lb`：**左手 = 主机** |
| USB / BLE 名称 | 产品名：**`Keyball{39/44/61} by Keebnerd`** · 厂商名：**`Keebnerd`** · 蓝牙短名：**`Keyball{39/44/61}`** |

## 固件变体（`zmk-vial`）

前往 **[GitHub Releases（`zmk-vial-v1.0.1`）](https://github.com/tangbonze/zmk-config-keyball/releases/tag/zmk-vial-v1.0.1)**、**[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)** 或 **GitHub Actions → 最新构建 → Artifacts → `zmk-firmware`** 下载：

| 产物文件 | 对应半边 | 说明 |
| --- | --- | --- |
| `keyball{39,44,61}_{rb,lb,db,nb}_{left,right}_oled.uf2` | 左手 / 右手 | 板载 SSD1306 OLED（24 个文件） |
| `keyball{39,44,61}_{rb,lb,db,nb}_{left,right}_niceview.uf2` | 左手 / 右手 | nice!view 扩展板（24 个文件） |
| `settings_reset.uf2` | 任意半边 | 清除已保存的配对与运行时设置 |

### 刷写步骤
1. 用 USB 连接单半主控，双击 Reset 按钮进入 UF2 刷写盘模式。
2. 将对应的 `.uf2` 文件拖入磁盘（`rb`/`db`/`nb` 右手主机；`lb` 左手主机）。
3. 切换固件分支后若两半无法配对，请先在两半上刷写 `settings_reset.uf2`，再重新刷写正常固件。

> ⚠️ 请务必刷入对应半边的固件（`rb`/`db`/`nb` 右手主机；`lb` 左手主机），主从刷反会导致键盘无响应。

## 使用 Vial（ZMK-Vial）

1. 按主从角色刷写两半固件（`rb`/`db`/`nb` 右手主机；`lb` 左手主机）。
2. 通过 **USB** 连接 **主机侧（`rb`/`db`/`nb` 为右手，`lb` 为左手）**（`Keyball{39|44|61} by Keebnerd`）并打开 [Vial](https://vial.rocks/) 或 Vial 桌面端。无线改键可在支持 BLE 的 Vial 桌面端配对后点击 **Connect Bluetooth**（`CONFIG_FT_VIAL_BLE=y`）。
- **键盘名称：** `Keyball{39|44|61} by Keebnerd`（BLE：`Keyball{39|44|61}`，USB 厂商：`Keebnerd`；定义文件：`config/ft_vial/keyball{39|44|61}_{rb|lb|db|nb}/ft_vial_keyboard.h`）
- **解锁组合键：** Vial 提示解锁时，按住左手左上角两个按键

### Vial 特性
- 实时键位与层级编辑（通过 ZMK 运行时键位存储持久化）
- **16 组宏**（1024 B）、**8 组 Tap Dance**、**8 组组合键**、**8 组 Key Override**
- **轨迹球动态设置**（`ft_vial`）：自动鼠标（第 4 层，700 ms）、滚轮（第 5 层）、狙击（第 6 层）、CPI/轴向与专用键码
- 内置 **矩阵测试（Matrix tester）**、蓝牙键码（位于 **User** 分类）及部分 QMK 设置

## 键位布局

全部 Keyball 型号共用 7 层键位结构（`config/keyball*.keymap`）：

| 索引 | 层名 | 内容 |
| --- | --- | --- |
| 0 | `QWRT` | 基础 QWERTY + 拇指切层键 |
| 1 | `NUM` | 数字与左手方向键 |
| 2 | `SYM` | 符号与蓝牙配置档控制 |
| 3 | `FUN` | `F1`–`F12` 功能键 |
| 4 | `MOUSE` | 自动鼠标临时层（700 ms 超时）+ 左/中/右键 |
| 5 | `SCROLL` | 轨迹球滚轮层 |
| 6 | `SNIPE` | 精准狙击降速层 |

> 本多变体仓库暂未预生成 `keymap-drawer` SVG 图，可直接查看 `config/keyball*.keymap` 或在 [KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/) 中可视化编辑。

## 固件构建

预编译 `.uf2` 可在 [GitHub Releases（`zmk-vial-v1.0.1`）](https://github.com/tangbonze/zmk-config-keyball/releases/tag/zmk-vial-v1.0.1)、[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/) 或 **Actions → 最新 `zmk-vial` 构建 → Artifacts → `zmk-firmware`** 下载。

使用 ZMK `main` + `tangbonze/zmk-vial` 本地构建：
```bash
west init -l config
west update
west zephyr-export
# 构建目标见 build.yaml（board: nice_nano//zmk）
```

## 依赖模块

- [zmkfirmware/zmk](https://github.com/zmkfirmware/zmk)（`main`）
- [tangbonze/zmk-vial](https://github.com/tangbonze/zmk-vial)
- [tangbonze/zmk-pmw3610-driver](https://github.com/tangbonze/zmk-pmw3610-driver)
- [badjeff/zmk-pmw3610-driver](https://github.com/badjeff/zmk-pmw3610-driver)
- [tangbonze/zmk-control-hid](https://github.com/tangbonze/zmk-control-hid)（`0xFF69` USB Raw HID）
- [tangbonze/zmk-ble-priority](https://github.com/tangbonze/zmk-ble-priority)（默认蓝牙优先）

## 许可证

MIT
