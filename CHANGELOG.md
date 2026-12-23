# Changelog

## 2026-12-23

### S3A Port
- Board thickness changed from 0.8 mm to **1.2 mm** after a fit test with printed dummies: 1.6 mm did not go in, 0.8 mm fell out.
- LED1 changed to WS2812B-2020-V6 (LCSC C52917434), which is rated from 3.3 V.
- C12 and C13 marked DNP. They are optional antenna-matching parts.
- Bare pads (J1, G0, GND) removed from the BOM.
- Added a printed support for the USB contact area.
- AE1 changed to Walsin RFANT3216120A5T (C127629) and R2 to 6.8 nH (C77110), because LCSC does not sell the Johanson antenna abroad. The footprints are the same, so the Gerbers did not change.
- C4–C7 and C11 changed to C1525. The previous part was not available.

### S3A Anchor
- First published version: schematic, 4-layer PCB, NFC antenna board and BOM.
- Y1 changed to C5444554 (27.12 MHz, 20 pF, same footprint).
- BOM moved to the repo root, with prices, links, shipping and a total.
- Checked schematic against PCB (all nets match), copper connectivity (nothing unconnected or shorted, smallest clearance 0.127 mm), BOM packages against footprints, and the display pinout.
- Antenna-tuning parts are listed in the BOM as CT1–CT8 and LT1–LT3. They have no place on the PCB.
- Added a 3D-printable case for the board, display and battery, closed with M2 screws. Not printed yet.

## 2026-12-16

- First S3A Port files.
