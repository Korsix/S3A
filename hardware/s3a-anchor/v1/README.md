# S3A Anchor v1

Handheld multi-radio device. 60 × 90 mm, 4 layers, parts on both sides.

> ⚠️ Not manufactured or tested yet. NFC and Wi-Fi matching can only be confirmed by measurement.

| Block | Part |
|---|---|
| MCU | ESP32-S3-PICO-1-N8R2 |
| 2.4 GHz | 2 × SI24R1PATR2.4S modules |
| Sub-GHz | CC1101 |
| NFC | PN532 + separate antenna board |
| IR | 2 × IR26-21C transmitters, TSOP75438 receiver |
| Power | IP5306-I2C charger and 5 V boost, TLV62569 3.3 V buck |
| I/O expander | TCA9555 |
| Display | 2.8" ST7789 (18-pin FPC), GT911 touch (6-pin FPC) |
| LEDs | 49 × XL-1010RGBC-WS2812B (7 × 7) |

## Files

```
easyeda/       Sources: schematic, main PCB, NFC antenna PCB
fabrication/   Gerber_S3A-Anchor.zip, Gerber_S3A-Anchor-NFC-antenna.zip
docs/          Schematic and board images
```

## 1. Order two boards

| Setting | Main board | NFC antenna |
|---|---|---|
| Layers | 4 | 2 |
| Size | 60 × 90 mm | 25 × 25 mm |
| Thickness | 1.6 mm | 1.6 mm or thinner |
| Stackup | JLC04161H-7628 with impedance control | any |
| Stencil | Yes, both sides | No |

RF tracks are 0.36 mm wide, calculated for 50 Ω on that stackup. Another stackup changes this.

All parts are in [BOM_S3A-Anchor.csv](../../../BOM_S3A-Anchor.csv), including the display, battery, antennas, U.FL cables, vibration motor and ferrite sheet. When ordering the display, choose ST7789V, capacitive touch, and the version with the long plug-in FPC. The board is laid out for the 50.0 × 69.2 mm module. The battery must supply at least 3 A.

The listed battery has a different plug, so its wires have to be joined to the JST-PH cable from the BOM. Join them one at a time, insulate each joint and check the polarity on J2 first.

**Before ordering, print the board outline 1:1 and try the display on it.** It sits above components (BZ1, the edge of J6, connectors), so check its height and whether the FPC cables reach.

## 2. Solder

1. Paste and reflow the bottom side first: U1 (ESP32), U6 (CC1101) and the parts around them.
2. Solder the top side with hot air: U5 (PN532), U2 (IP5306), U3 (buck converter) and the LED matrix.
   Keep the bottom side cool so its parts stay in place.
3. Add connectors, SMA sockets and the buzzer last.
4. Leave C68 and C69 empty.
5. The vibration motor connects to pads V+ and V−. If the motor sits on the back of the board, its wires go through the holes next to them.

## 3. Check before connecting a battery

- No short between GND and any of: 5 V, 3.3 V, battery.
- **Battery polarity on J2: pin 1 is GND, pin 2 is plus.** Ready-made JST-PH batteries often have it the other way round.
- Power it from USB-C first, without the battery, and measure 3.3 V.

⚠️ On header J6, pin 1 is **5 V**. All signal pins are **3.3 V only**.

The IP5306 turns off by itself at low load (below about 45 mA). Firmware has to disable this over I2C.

## 4. Tune the antennas

The BOM includes spare values, CT1–CT8 and LT1–LT3. They have no footprint on the board: they are there to swap in while tuning.

| Antenna | Starting point | Parts to swap |
|---|---|---|
| NFC, 13.56 MHz | C12, C13 = 150 pF | 100 or 120 pF. Always the same value in both |
| NFC, fine tuning | C14, C17 = 5.6 pF | 3.9 / 8.2 / 22 / 33 pF, same value in both |
| Wi-Fi, 2.45 GHz | R3 = 6.8 nH | 2.7 / 4.7 / 8.2 nH |
| Wi-Fi, 2.45 GHz | C68, C69 empty | 0.5 / 1 / 1.5 / 2.2 pF |

Tune NFC with the ferrite and battery already in place. Wi-Fi tuning needs a VNA that covers at least 2.5 GHz. Without one, keep the starting values.

## 5. Pin map

See [firmware/README.md](../../../firmware/README.md).

## Notes

EasyEDA reports 4 clearance errors inside the footprints of D4 and D5. They come from the footprint itself and can be ignored.
