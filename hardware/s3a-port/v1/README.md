# S3A Port v1

A USB-A dongle where the PCB is the plug. 12 × 18.7 mm, 2 layers.

> ⚠️ Not manufactured or tested yet.

| Block | Part |
|---|---|
| MCU | ESP32-S3-PICO-1-N8R2 (8 MB flash, 2 MB PSRAM), native USB |
| Power | NCP167BMX330TBG 3.3 V LDO |
| Protection | USBLC6-2P6 on D+ / D− |
| Antenna | Johanson 2450AT18A100E with an optional matching network |
| LED | WS2812B-2020-V6 |

## Files

```
easyeda/       EasyEDA sources: schematic and PCB
fabrication/   Gerber_S3A-port.zip
docs/          Schematic, PCB images, USB-A edge footprint
```

All parts, prices and links are in [BOM_S3A-port.csv](../../../BOM_S3A-port.csv).

## 1. Order the PCB

| Setting | Value |
|---|---|
| Layers | 2 |
| **Thickness** | **1.2 mm** |
| Surface finish | ENIG (gold), because the contacts wear |
| Stencil | Recommended: U1, U2 and D1 are too fine for an iron alone |

Measure the finished board. A 1.2 mm PCB usually varies by about ±10 %, and that changes the fit.

## 2. Solder

1. Apply paste through the stencil and place all parts on the top side.
2. **Leave C12 and C13 empty.** They are only for antenna matching. R2, R3 and R4 stay 0 Ω.
3. Reflow on a hot plate or with hot air. Check U1 for bridges.
4. Keep solder joints below 0.7 mm so the printed support sits flat. Keep the USB contacts on the back clean.

## 3. Check before plugging in

With a multimeter:

- No short between 5 V and GND, or between 3.3 V and GND.
- Contact order. Looking **at the contacts with the tip pointing up**, left to right: **5 V, D−, D+, GND**. Compare it with a normal USB-A plug.

## 4. First power-up

Use an old USB hub or a charger-only port first, not your main computer. Insulate the component side: it faces the metal shell of the socket.

To enter the bootloader, connect the **G0** pad to the **GND** pad on the back, plug the board in, then disconnect them. See [firmware](../../../firmware/README.md).

## 5. Fit the support

Once the board works, glue on the [printed support](../../../enclosure/s3a-port/README.md) and cover U1 with thin Kapton tape. Do not cover the USB contacts.

## Notes

- C4–C7 and C11 are listed in the BOM as C1525. The part in the schematic (C53084459) is not available on LCSC. Both are 100 nF, 0402.
- EasyEDA reports two unfinished connections (G19 and G20). They are the duplicate pins of D1, joined inside the chip, so they can be ignored.
- LED1 is powered from GPIO34. Limit its brightness: full white is about 36 mA, close to what one GPIO can supply.
- Radio range has not been measured. The antenna has little free space around it.
