# S3A Port: USB support

![Support and board dummy](images/support-and-dummy.png)

The parts above the USB contacts are lower than the ESP32, so the front of the board is loose in a USB-A socket. This printed support fills that gap. It has pockets for the components and rests on the bare board between them.

## Which file

| File | Use |
|---|---|
| **`stl/s3a-port-support-1.0mm.stl`** | **Start here.** Fits best on a 1.2 mm board |
| `stl/s3a-port-support-1.1mm.stl`, `-1.2mm.stl` | If the 1.0 mm one is loose |
| `fit-test/s3a-port-dummy-1.2mm.stl` | Dummy board to test the fit before ordering PCBs |
| `fit-test/s3a-port-dummy-0.8mm.stl`, `-1.6mm.stl` | Rejected thicknesses: 0.8 mm falls out, 1.6 mm does not go in |
| `s3a-port-dummy-and-supports.3mf` | 1.2 mm dummy and all supports with print settings |

The back edge shows the height: no notch = 1.0 mm, one = 1.1 mm, two = 1.2 mm.

## Print

- 0.1 mm layers, 100 % infill, 0.4 mm nozzle, no supports.
- Smooth side on the bed, pockets facing up, as in the files.
- PLA is fine for testing. Use PETG on a working board, because the ESP32 and the regulator get warm.
- The 1.2 mm dummy and the supports are drawn 0.05 mm smaller per side to allow for filament spread. **Turn off XY and elephant-foot compensation in the slicer**, or it is applied twice.
- If the dummy's corners come out thicker than 1.2 mm, sand them flat. Otherwise the test is wrong.

## Glue

1. Test the board first. The parts underneath are hard to reach afterwards.
2. Turn the support pockets-down, bevelled edge towards the USB tip.
3. Mask the USB contacts with tape. Super glue fumes leave a white film on them.
4. Put two pin-head-sized drops of glue where the support touches bare board: the strip at the tip and the rib in the middle.
5. Press for 30–60 s.
6. Board and support together should measure **about 2.2 mm at the tip**. If your PCB is thicker or thinner than 1.2 mm, change the support height to match.

5-minute epoxy lasts longer than super glue on a dongle that is plugged in often.
