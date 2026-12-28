# Intro

This document is for the planning of the upcoming project **Time Tracking Cube**

## Goals

- The cube should track time spent on doing tasks, which can be specified by setting it to one side and starting the timer.

- The cube runs on battery.

- The user can connect to the cube over Bluetooth Low Energy (BLE) and read out its data. A Web Bluetooth page
  (Chrome or Edge) can act as the client, so no native app is required.

## User interface

The cube has an OLED menu, navigated with four buttons: up, down, backward and forward.

| Button   | Timer screen         | Menu                   |
| -------- | -------------------- | ---------------------- |
| Up       | Not decided          | Previous item          |
| Down     | Not decided          | Next item              |
| Backward | Start/stop the timer | Go back one level      |
| Forward  | Open the menu        | Open or confirm item   |

Backward at the top level of the menu returns to the timer screen. The timer keeps running while the menu is open.

The firmware has no button or menu support yet.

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

- [ ] TODO: decide the fate of the SD card. Either remove it and store entries in internal flash (preferred), or keep
  it with a 3.3 V module. Decide before the case is redesigned.
- Clock: the firmware has no real time source. The BLE client could set the time when it connects.
- Standby current: some SuperMini boards are reported to draw about 1 mA. Measure it before choosing the battery.
- Battery: capacity and dimensions are not chosen.
