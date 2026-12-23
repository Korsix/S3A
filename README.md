# S3A

S3A (read: *sea*) is an open-source, two-part multi-radio system by Korsix:

- **S3A Anchor**: the main handheld device, with 2.4 GHz, sub-GHz, IR and NFC on one board.
- **S3A Port**: a tiny companion dongle that plugs straight into a USB-A port.

> ⚠️ **Status: untested prototype.** No PCB has been manufactured or powered up yet. The designs passed the checks in EasyEDA and the S3A Port shape was tried in a USB socket with 3D-printed dummies. Order a small batch first.

| | S3A Port | S3A Anchor |
|---|---|---|
| Size | 12 × 18.7 mm | 60 × 90 mm |
| Layers | 2 | 4 |
| Thickness | **1.2 mm** | 1.6 mm |
| MCU | ESP32-S3-PICO-1-N8R2 | ESP32-S3-PICO-1-N8R2 |
| Files | [hardware/s3a-port/v1](hardware/s3a-port/v1) | [hardware/s3a-anchor/v1](hardware/s3a-anchor/v1) |

## S3A Port

![S3A Port, top layer](hardware/s3a-port/v1/docs/pcb-top-layer.png)

The PCB itself is the USB plug: there is no connector, just four contacts on the back of the board. It has native USB, a chip antenna and one RGB LED. A small [3D-printed support](enclosure/s3a-port) glued over the contact area keeps the board tight in the socket.

➡️ [Ordering, assembly and first power-up](hardware/s3a-port/v1/README.md)

## S3A Anchor

![S3A Anchor, top side](hardware/s3a-anchor/v1/docs/pcb-top.png)

- 2 × Si24R1 2.4 GHz modules
- CC1101 sub-GHz transceiver
- PN532 NFC with a separate 25 × 25 mm antenna board
- IR transmitter and receiver
- 2.8" ST7789 display with GT911 touch, 7 × 7 RGB LED matrix, 5-way joystick
- microSD, buzzer, vibration motor output, 12-pin expansion header
- Li-ion charging over USB-C (IP5306)

➡️ [Ordering, assembly, tuning and pin map](hardware/s3a-anchor/v1/README.md)

![S3A Anchor case](enclosure/s3a-anchor/images/case.png)

➡️ [3D-printed case: files, printing and assembly](enclosure/s3a-anchor/README.md) (CAD only, not printed yet)

## Bill of materials

Every row has a price in USD and a link that ships to Poland. Quantities are the minimum order quantities, so spare parts are included.

| BOM | Cost of one unit, including shipping, VAT and import fees |
|---|---|
| [BOM_S3A-Anchor.csv](BOM_S3A-Anchor.csv) | **$270.76** |
| [BOM_S3A-port.csv](BOM_S3A-port.csv) | **$119.18** |

Prices were checked on 23 December 2026. Rows marked *estimate* are not shop quotes. Each total assumes a separate order, so ordering both boards together costs less.

Building both? [hardware/LCSC_order_S3A.csv](hardware/LCSC_order_S3A.csv) is a combined shopping list with shared parts merged. Upload it to the LCSC BOM tool. It covers LCSC parts only: PCBs, display, battery and antennas are in the BOM files.

## Repository layout

```
BOM_S3A-Anchor.csv    Parts, prices and links for the Anchor
BOM_S3A-port.csv      Parts, prices and links for the Port
hardware/
├── LCSC_order_S3A.csv   Combined LCSC shopping list for both boards
├── s3a-port/v1/      EasyEDA source, Gerbers, schematic, build guide
└── s3a-anchor/v1/    EasyEDA source, Gerbers (main board + NFC antenna), schematic, build guide
enclosure/
├── s3a-anchor/       3D-printable screwed case (STL, 3MF, STEP)
└── s3a-port/         3D-printable USB support and fit-test dummies (STL, 3MF)
firmware/             Pin maps and flashing notes (firmware is not written yet)
```

## Opening the sources

The `.json` files in `easyeda/` open in [EasyEDA Standard](https://easyeda.com/editor): *File → Open → EasyEDA*. Export the Anchor BOM from the **schematic**, not from the PCB, otherwise the antenna-tuning parts are left out.

## Responsible use

Use these devices only on computers, cards and radio systems you own or have permission to test. Check which frequencies and transmit powers are allowed in your country.


