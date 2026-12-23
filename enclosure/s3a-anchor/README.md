# S3A Anchor: case

![S3A Anchor case, front and back](images/case.png)

A screwed two-part case for the Anchor board, the 2.8" 50 × 69.2 mm display and the Akyga 3500 mAh battery. Size: 69 × 99 × 27 mm without antennas. The joystick stands out another 4 mm.

> ⚠️ **Not printed yet.** The fit was only checked in CAD. Measure your parts and make a trial print first. The case has not been drop-tested, and nobody qualified has reviewed the battery compartment.

## Parts

| File | Print |
|---|---|
| `stl/front_shell.stl` | 1× |
| `stl/back_shell.stl` | 1× |
| `stl/battery_tray.stl` | 1×, separates the battery from the board |
| `stl/light_grid.stl` | 1×, **white**, diffuser for the LED matrix |
| `stl/side_key.stl` | **3×** |
| `stl/header_cap.stl` | 1×, snap-in cover for the 12-pin header |
| `stl/thumb_cap_2.2mm.stl` | 1×, cap for the joystick. **Start with this size** |
| `stl/thumb_cap_2.1mm.stl`, `stl/thumb_cap_2.3mm.stl` | If the 2.2 mm cap wobbles too much, use 2.1. If it does not go on, use 2.3 |
| `s3a-anchor_case.3mf` | All parts, laid out with print settings (only the 2.2 mm joystick cap) |
| `step/s3a-anchor_assembly.step` | Full assembly with simplified electronics |
| `step/*.step` | Each printed part, for editing |

You also need:

- 4 × M2×8 and 1 × M2×5 socket-head screws
- 4 × M2 heat-set inserts, 4 mm long, and 1 × 3 mm long. The holes are 3.2 mm: check the size your inserts need
- soft foam tape: 3 mm (display) and 2 mm double-sided (battery)
- a JST-PH plug lead, heat-shrink tube, thin double-sided tape, a little epoxy
- a 30 × 30 mm piece of 0.2 mm polyester insulating film

## Print

- 0.4 mm nozzle, 3 walls, 25 % infill (tray 40 %; light grid 2 walls, 100 %; keys, header cap and joystick cap 100 % at 0.12 mm layers). No supports are planned.
- Moving and mating parts already have at least 0.2 mm of clearance per side. **Turn off XY compensation in the slicer**, or it is applied twice.
- **PETG for the finished device.** PLA is only for the trial print: it softens at about 55 °C.

## Measure first

These sizes are assumptions. If yours differ, change the model before the final print.

| What | Assumed |
|---|---|
| Battery | at most 68 × 55 × 6.7 mm |
| Display | 50 × 69.2 mm, up to 4.1 mm thick |
| Room for the folded display cables | about 1.5 mm |
| USB-C connector shell | 8.95 × 3.16 mm, standing out 1 mm past the board edge. Size taken from the 3D model |
| Grip of your USB-C plug | at most 12.35 × 6.5 mm, for the plug to go fully in |
| Side switch height | 1.8 mm |
| Joystick stem (SW1, Alps SKRHABE010) | 1.96 mm square with rounded corners, 2 mm long. Taken from the 3D model, not from the maker's drawing |
| SMA axis | 2 mm behind the front face of the board |

## Assemble

1. Test the soldered board on the bench, then disconnect all power.
2. Press the inserts into the front shell with a soldering iron at 220–240 °C: four in the corners, the short one next to the joystick.
3. Glue in the light grid by its side tabs and drop in the three keys.
4. Solder the motor and NFC antenna wires. The motor goes on the back of the board, just above its wire holes, and may stand out 3.3 mm at most.
5. Connect the radio modules to J7 and J8 with U.FL cables. Plug in the display and fold its cables under it in a gentle curve.
6. Choose the joystick cap size on the bare board first. Rest the front shell face down on two strips, because the joystick stands out. Drop the cap into its opening from the inside, flange up, then put in the board and display so that the stem enters the cap. Check that the USB-C connector sits in the middle of its opening, then fasten the board with the M2×5 screw.
7. Glue the NFC antenna into its pocket in the back shell, with the ferrite sheet towards the battery. Trim its solder joints to 0.3 mm and cover the whole board with one smooth piece of insulating film. Nothing may stand more than 0.5 mm above the ferrite: the battery is only 1.9 mm away.
8. Stick the battery to the back shell with 2 mm foam tape. **Leave the 1 mm gap in front of it empty**: the cell needs room to swell.
9. Fit the tray, plug in the battery, tape its wires flat, away from the seam, close the case so that the small lip on the back shell sits under the USB-C connector, and tighten the four M2×8 screws crosswise, only until they stop. Then try a USB-C plug: it must go in fully, without force.
10. Fit the antennas: 433 MHz in the middle, 2.4 GHz on both sides. Do not transmit without them.
11. Snap the header cap into the header opening whenever the header is not in use.

## Battery safety

- The Akyga cell comes with a JST-BEC plug and the board has JST-PH. When changing it, **cut, solder and insulate one wire at a time**. A shorted Li-Po can catch fire.
- Check polarity with a multimeter before plugging it in. BAT+ is the J2 contact closer to the USB-C edge.
- An inner wall is meant to block straight objects pushed through the IR holes from reaching the battery. It has not been tested, so do not poke anything into them.
- Supervise the first few charges, on a surface that does not burn.
- The cell must lie loosely. Never force the case shut, and do not use a dented or swollen cell.

## Known limits

- The flange is meant to keep the joystick cap from falling out. Changing the cap means opening the case and taking out the board. Notches on the cap show the size: one = 2.1 mm, two = 2.2 mm, three = 2.3 mm.
- The joystick stands out, so it can be pressed in a pocket. The switch under it is small: do not lean on it.
- Without the header cap, the expansion header J6 is open on the left side, and its 5 V and GND pins are next to each other. Its snap fit has not been tested.
- All 49 LEDs at full white may heat the closed case. Limit their brightness in firmware.
- The IR LEDs and receiver look out through open holes about 10 mm deep, which narrows the beam and lets dust in. An IR-pass film can cover them.
- The upper board hole is under the display, so it only takes a locating pin.
