# blink — seeed-xiao-rp2350 基线工程

[English](README.md)

Seeed XIAO RP2350 的基线/测试固件，与 `esp32-s3-zero/blink`、
`luatos-esp32c3/blink` 同构：验证本板的 minimal closed loop（LED / 心跳日志 /
USB CDC 串口），并为 serialtap（USB 串口中间件）提供 RP2350 设备验证持续采集。

## 行为

- USER LED（GP25，低电平有效）每秒翻转一次；
- 每 10 秒一条 `heartbeat` 日志（uptime / heap）；开机打印 LED 引脚、板卡
  ID 与 flash 容量；
- `SELFTEST:` 开机自检行（固件版本 / 芯片 / flash / uid）——一行可 grep 的
  开机体检证据，serialtap 按前缀聚合做台架异常发现；
- **看门狗**：RP2350 无 TWDT，使用片上硬件看门狗——8 s 超时，主循环每拍
  `watchdog_update()` 喂狗；卡死即重启自恢复；
- 本板无射频：Web/API OTA 基线属硬件豁免——UF2 / BOOTSEL / picotool 为
  升级路径。

## 构建与烧录

```bash
# 构建（需要 pico-sdk；PICO_SDK_PATH 就绪或由 pico_sdk_import 拉取）
mkdir build && cd build
cmake .. && make -j
```

- **烧录**：按住 **BOOT** 插 USB，把 `build/blink.uf2` 拖到 `RP2350` U 盘；
  或免按键路径——以 **1200 波特**打开 CDC 串口会软重启进 BOOTSEL（本固件
  已实测验证）；
- **串口控制台**：USB CDC（本板无 USB-UART 桥；BOOTSEL 模式下枚举为 U 盘
  而非串口）。

板级事实（LED=GP25、WS2812=GP22 + 电源门控 GP23、2 MB flash）以 pico-sdk
官方板头 `seeed_xiao_rp2350.h` 为准，本工程不硬编码。完整硬件说明见
[根 README](../README.md)。
