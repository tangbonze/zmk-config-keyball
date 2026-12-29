# zmk-config-keyball

[English](./README.md) · **简体中文**

> **当前分支：** **`DYA`** — `cormoran/zmk` `main+dya` + Zephyr 4.1 + DYA Studio

**Keyball39 / 44 / 61** 分体键盘的统一 ZMK 固件仓库，提供三个分支：**`zmk-studio`**（默认）、**`DYA`** 与 **`zmk-vial`**。

> **全分支通用特性：** 通过 [`tangbonze/zmk-ble-priority`](https://github.com/tangbonze/zmk-ble-priority) 默认启用 **蓝牙优先输出**（BLE 未连接时自动回退 USB，`&out OUT_TOG` 可运行时切换）；内置 [`tangbonze/zmk-control-hid`](https://github.com/tangbonze/zmk-control-hid)（**USB Raw HID `0xFF69`**），支持在 **[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)** 中自动识别机型/分支/版本与一键进 DFU。

## 固件分支与功能对比

| 分支 | ZMK 底座 | 改键工具 | 连接方式 | 核心特性 | 变体 |
| --- | --- | --- | --- | --- | --- |
| [`zmk-studio (默认)`](https://github.com/tangbonze/zmk-config-keyball/tree/zmk-studio) | 官方 ZMK `v0.3.0` | [ZMK Studio](https://zmk.studio/) | USB（默认解锁） | 官方稳定版，可视化改键与层级编辑，PMW3610 轨迹球（自动鼠标/滚轮/狙击） | 3 尺寸 × 4 布局 × 双屏 |
| **`DYA`**（当前） | `cormoran/zmk` `main+dya` + Zephyr 4.1 | [DYA Studio](https://studio.dya.cormoran.works/) | USB 与 Web Bluetooth | 运行时宏/组合键/Tap Dance、轨迹球实时调参（滚轮/狙击层与速度）、BLE 配置档管理、OS 识别与自动默认层、抖键诊断、看门狗、电池历史、ZMK KeyTester 物理矩阵测试 | 3 尺寸 × 4 布局 × 双屏 |
| [`zmk-vial`](https://github.com/tangbonze/zmk-config-keyball/tree/zmk-vial) | 官方 ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial) | [Vial](https://vial.rocks/) / Vial 桌面端 | USB + BLE（Vial 桌面端） | QMK/Vial 兼容改键、16 宏、8 Tap Dance、8 组合键、8 Key Override、轨迹球动态设置与键码、矩阵测试、QMK 设置 | 3 尺寸 × 4 布局 × 双屏 |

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

## 固件变体（`DYA`）

前往 **[GitHub Releases（`DYA-v1.1.0`）](https://github.com/tangbonze/zmk-config-keyball/releases/tag/DYA-v1.1.0)**、**[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)** 或 **GitHub Actions → 最新构建 → Artifacts → `zmk-firmware`** 下载：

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

## 使用 DYA Studio

1. 按主从角色刷写两半固件（`rb`/`db`/`nb` 右手主机；`lb` 左手主机），在 Chrome/Edge（或 Android Chrome / iOS Bluefy）打开 <https://studio.dya.cormoran.works/>。
2. 通过 **USB（Web Serial）** 或 **蓝牙（Web Bluetooth）** 连接 **主机侧（`rb`/`db`/`nb` 为右手，`lb` 为左手）**（`Keyball{39|44|61} by Keebnerd`）。
3. `CONFIG_ZMK_STUDIO_LOCKING=n` 保持 **默认免解锁**。

### DYA 扩展功能
- **键位编辑器**（带实时按键高亮）
- **运行时宏、组合键与 Tap Dance**（浏览器内修改，无需重编译）
- **BLE 连接管理**（重命名、切换、解除配对）
- **OS 识别与自动默认层**
- **设备设置**（待机/休眠时间同步到从机）
- **诊断工具：** 抖键检测、看门狗、电池历史曲线
- **轨迹球实时调参：** CPI、轴向缩放/旋转/翻转、惯性、滚轮/狙击层与速度
- **ZMK KeyTester（WebHID 物理矩阵测试）：** 用 USB 连接主机侧（`rb`/`db`/`nb` 为右手，`lb` 为左手）后打开
  <https://tangbonze.github.io/zmk-keyboard-tester/?config=https://github.com/tangbonze/zmk-config-keyball>

> ⚠️ `cormoran/zmk`（`main+dya`）属于实验性分支；追求极致稳定建议使用默认的 `zmk-studio` 分支。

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

预编译 `.uf2` 可在 [GitHub Releases（`DYA-v1.1.0`）](https://github.com/tangbonze/zmk-config-keyball/releases/tag/DYA-v1.1.0)、[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/) 或 **Actions → 最新 `DYA` 构建 → Artifacts → `zmk-firmware`** 下载。

使用 `cormoran/zmk`（`main+dya`）+ Zephyr 4.1 本地构建：
```bash
west init -l config --mf west-isolated.yml
west update --narrow
west zephyr-export
west zmk-build -d ./build -q
```

## 依赖模块

- [cormoran/zmk](https://github.com/cormoran/zmk)（`main+dya` + Zephyr 4.1）
- DYA Studio 模块：`zmk-driver-pmw3610-with-custom-studio-rpc`、`zmk-module-runtime-input-processor`、`zmk-module-ble-management`、`zmk-module-settings-rpc`、`zmk-feature-custom-settings`、`zmk-feature-os-detection`、`zmk-feature-default-layer`、`zmk-feature-runtime-macro`、`zmk-feature-runtime-combo`、`zmk-feature-runtime-tapdance`、`zmk-feature-device-info`、`zmk-feature-watchdog`、`zmk-module-battery-history`
- [tangbonze/zmk-matrix-tester](https://github.com/tangbonze/zmk-matrix-tester)（WebHID 物理矩阵测试）
- [tangbonze/zmk-control-hid](https://github.com/tangbonze/zmk-control-hid)（`0xFF69` USB Raw HID）
- [tangbonze/zmk-ble-priority](https://github.com/tangbonze/zmk-ble-priority)（默认蓝牙优先）

## 许可证

MIT
