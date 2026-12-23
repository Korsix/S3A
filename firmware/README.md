# Firmware

🚧 No firmware yet. This page lists what the hardware expects.

Both boards use the **ESP32-S3-PICO-1-N8R2**: 8 MB flash, 2 MB quad-SPI PSRAM, native USB.

## Flashing

Arduino IDE settings: board *ESP32S3 Dev Module*, flash 8 MB, PSRAM *QSPI*, *USB CDC On Boot* enabled.

- **S3A Port:** connect the G0 pad to GND, plug the board in, release, upload. Unplug and plug in again to start the program.
- **S3A Anchor:** hold SW3 (GPIO0) while the device powers on from USB-C, release, upload.

## S3A Port pins

| Function | GPIO |
|---|---|
| USB D− / D+ | 19 / 20 |
| LED data | 35 |
| LED power (set HIGH first) | 34 |
| Bootloader pad G0 | 0 |

Keep the LED at about 30–50 % brightness, since a GPIO powers it.

## S3A Anchor pins

Taken from the PCB netlist. Check them on the first board.

### Shared buses

| Bus | GPIO |
|---|---|
| SPI (display, microSD, CC1101, both Si24R1) | SCK 12, MOSI 11, MISO 13 |
| I2C (PN532, TCA9555, touch, IP5306 through a level shifter) | SDA 5, SCL 6 |

### ESP32

| Function | GPIO |
|---|---|
| Display CS / DC | 10 / 8 |
| Display backlight | 7 |
| Touch INT | 33 |
| microSD CS | 16 |
| CC1101 CS / GDO0 / GDO2 | 15 / 47 / 4 |
| Si24R1 no. 1 (U7) CE / CSN | 17 / 9 |
| Si24R1 no. 2 (U8) CE / CSN | 18 / 14 |
| PN532 IRQ | 41 |
| TCA9555 INT | 42 |
| IR transmit / receive | 2 / 38 |
| LED matrix data | 39 |
| Buzzer | 40 |
| Vibration motor | 21 |
| Battery voltage (ADC) | 1 |
| Boot button SW3 | 0 |
| USB D− / D+ | 19 / 20 |

### TCA9555 expander

| Function | Pin |
|---|---|
| Joystick SW1, pins 1 / 3 / 4 / 6 / 2 | P00 / P01 / P02 / P03 / P04 |
| Button SW4 | P05 |
| Si24R1 IRQ, U7 / U8 | P06 / P07 |
| Display reset | P10 |
| PN532 reset | P11 |
| microSD card detect | P12 |
| Touch reset | P13 |
| Expansion header J6, pin 11 | P14 |
| IP5306 interrupt | P15 |

### Expansion header J6

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Signal | **5 V** | GND | 3.3 V | 43 | 44 | 48 | 34 | 35 | 36 | 37 | P14 | GND |

Signal pins are 3.3 V only.

SW2 is the IP5306 power key and is not connected to the ESP32.

### Remember

- Disable the IP5306 low-load shutdown over I2C, or the device turns itself off.
- Limit the LED matrix brightness in software.
