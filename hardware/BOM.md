# Hardware bill of materials

All dimensions are in mm. Model: [`cube.FCStd`](./cube.FCStd) (FreeCAD 1.1).

**Confidence** says how far to trust a row:

- **Official**: measured from the manufacturer's STEP model.
- **Seller**: taken from a shop page or its drawing.
- **Assumed**: the repository does not identify the part. A common one was chosen. Measure yours before printing.

## Electronics

| Qty | Part | L × W × H | Mounting | Other dimensions | Confidence |
|---|---|---|---|---|---|
| 1 | Raspberry Pi Pico W (RP2040), without headers | 51 × 21 × 1 PCB, 3.7 with parts | 4 × ⌀2.1, spacing 47 × 11.4 | USB overhang 1.35 | Official. The Rust firmware also fits a plain Pico, which has the same outline. |
| 1 | OLED 1.3", 64×128, SH1107, SPI: Waveshare 1.3inch OLED Module (C) | 39.5 × 30 × 1.6 PCB | 4 × ⌀3, spacing 34.54 × 25.15 | Panel 36.8 × 17.1, 1.8 above PCB. Active area 29.42 × 14.70. Connector 5.5 behind PCB | Dimensions official. Part assumed from the SH1107 driver and resolution. |
| 1 | ADXL345 accelerometer: GY-291 | 20.4 × 15.8 × 1.6 | 2 × ⌀3, spacing 15 | Hole to edge 2.5 (guess) | Part assumed, outline and spacing seller, thickness assumed |
| 1 | Micro SD module, SPI, 6 pin (Catalex type) | 42 × 23.5 × 1.6 PCB, 50 × 23.5 × 7 with pins | Held in rails, no screws | Right-angle header overhang 8 | Part assumed, 50 × 23.5 × 7 seller, the rest estimated from photos |
| 2 | Push button, momentary, M7 × 0.75 panel mount | ⌀9.5 flange, 28.1 total length | ⌀7.3 hole, nut 9.85 across flats | Cap ⌀6.05 × 4.1. Flange to cap top 12.3 (scaled from drawing). Body ⌀7.95 × 7.3. Terminals 6 | Seller. New part, chosen for this case. |

## Case and fasteners

| Qty | Part | Dimensions | Use |
|---|---|---|---|
| 1 | Shell, 3D printed | 70 × 70 × 67, wall 3 | Print with the display face on the bed |
| 1 | Lid, 3D printed | 70 × 70 × 3 plate | Print with the rails up |
| 4 | M3 × 10 countersunk, self-tapping into plastic | Head ⌀6 max | Lid to shell |
| 4 | M2.5 × 5 | | OLED |
| 4 | M2 × 6 | | Pico W |
| 2 | M3 × 6 | | ADXL345 |

## Notes

- The SD module above has a 3.3 V regulator and is specified for 5 V on VCC. Feed it from `VBUS`.
- The firmware has no button support yet, so no GPIO pins are assigned to the buttons.

## Planned changes

The tables above describe the current model, which is USB powered. The cube will run on battery, so do not
print the case as final yet. See [`docs/main.md`](../docs/main.md) for the reasons and open points.

- **Microcontroller:** replace the Pico W with a SuperMini nRF52840 (nice!nano compatible, about 33 × 18 seller
  dimensions). It needs a new mount and USB cutout. Measure the board first, because clones differ.
- **Buttons:** use 4 instead of 2 (up, down, backward, forward). The case needs two more holes, and each button is
  28.1 long, so check the clearance inside.
- **Battery:** add a single-cell 3.7 V LiPo and a mount for it. The SuperMini has an onboard charger. Capacity and
  dimensions are not chosen.
- **SD module (TODO: remove or keep):** 5 V from `VBUS` is not available on battery. Use a 3.3 V module, or remove the SD card and store
  entries in internal flash.

## Changing the model

Open `cube.FCStd` and edit column B of the `Params` spreadsheet. The case and the component
mock-ups follow. The 3 mm vertical edge radius is the exception: edit it on `ShellOuter` and
`LidPlate`. To print, select `Shell` or `Lid` and use *File > Export*.

## Sources

- [Pico W STEP model](https://datasheets.raspberrypi.com/picow/PicoW-step.zip)
- [Waveshare 1.3inch OLED Module (C)](https://www.waveshare.com/1.3inch-oled-module-c.htm)
- [GY-291](https://www.bastelgarage.ch/acceleration-sensor-adxl345-gy-291)
- [Micro SD module](https://www.bastelgarage.ch/micro-sd-card-reader-modul)
- [M7 push button](https://www.bastelgarage.ch/einbau-drucktaster-schwarz-7mm-2p)
