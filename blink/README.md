# blink — seeed-xiao-rp2350 baseline project

[中文文档](README.zh.md)

Baseline/test firmware for the Seeed XIAO RP2350, sibling of
`esp32-s3-zero/blink` and `luatos-esp32c3/blink`: it validates this board's
minimal closed loop (LED / heartbeat logging / USB CDC serial) and gives
serialtap (USB-serial middleware) an RP2350 device to validate continuous
capture against.

## Behavior

- The USER LED (GP25, active-low) toggles once per second;
- A `heartbeat` log line (uptime / heap) every 10 seconds; on boot it prints
  the LED pin, board id and flash size;
- A `SELFTEST:` boot self-test line (fw version / chip / flash / uid) — one
  grep-able line that serialtap aggregates for bench anomaly discovery;
- **Watchdog**: RP2350 has no TWDT, so the on-chip hardware watchdog is used
  — 8 s timeout, fed by `watchdog_update()` every loop iteration; a stall
  reboots the board;
- No radio on this board: the Web/API OTA baseline is hardware-exempt —
  UF2 / BOOTSEL / picotool is the upgrade path.

## Build and flash

```bash
# build (pico-sdk required; PICO_SDK_PATH set or fetched via pico_sdk_import)
mkdir build && cd build
cmake .. && make -j
```

- **Flash**: hold **BOOT** while plugging USB, then drag `build/blink.uf2`
  onto the `RP2350` mass-storage drive; or use the hands-free path — opening
  the CDC port at **1200 baud** soft-reboots into BOOTSEL (verified with
  this firmware);
- **Serial console**: USB CDC (this board has no USB-UART bridge; in BOOTSEL
  mode it enumerates as a drive, not a serial port).

Board facts (LED=GP25, WS2812=GP22 + power gate GP23, 2 MB flash) come from
the pico-sdk official board header `seeed_xiao_rp2350.h` — nothing is
hardcoded here. See the [root README](../README.md) for the full hardware
notes.
