# Intro

This document is for the planning of the upcoming project **Time Tracking Cube**

## Goals

- The cube should track time spent on doing tasks, which can be specified by setting it to one side and starting the timer.

- The cube runs on battery.

- The user can connect to the cube over Bluetooth Low Energy (BLE) and read out its data. A Web Bluetooth page
  (Chrome or Edge) can act as the client, so no native app is required.

## Microcontroller

The current firmware targets the RP2040 (Raspberry Pi Pico W). It has no BLE or battery support yet.

| Board                                     | Status   | Reason                                                                                      |
| ----------------------------------------- | -------- | ------------------------------------------------------------------------------------------- |
| SuperMini nRF52840 (nice!nano compatible) | Planned  | Low-power BLE and an onboard LiPo charger. Needs a port from `embassy-rp` to `embassy-nrf`. |
| Raspberry Pi Pico W / WH                  | Fallback | Runs the current firmware. Needs an external charger and newer Embassy crates for BLE.      |

Both are supported by [TrouBLE](https://github.com/embassy-rs/trouble), the BLE host for Embassy. On the Pico W,
bytes written to the cube can arrive corrupted unless the `cyw43` SPI clock is lowered
([#573](https://github.com/embassy-rs/trouble/issues/573)).

## Open points

- Storage: keep the SD card with a 3.3 V module, or store entries in internal flash.
- Clock: the firmware has no real time source. The BLE client could set the time when it connects.
- Standby current: some SuperMini boards are reported to draw about 1 mA. Measure it before choosing the battery.
- Battery: capacity and dimensions are not chosen.
