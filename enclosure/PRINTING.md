# Printing the housing

There are two housings. They hold the same board and go together the same way; choose by size.

| | Small | Large |
|---|---|---|
| Face | 54 × 42 mm | 70 × 62 mm |
| Depth | 26 mm | 26 mm |
| Wall screw spacing | 20 mm | 36 mm |

## Files

| File | What it is |
|---|---|
| `enclosure-small.3mf` | Small housing, with the device name and button labels on the lid |
| `enclosure-large.3mf` | Large housing, button labels only |
| `enclosure-large-with-name.3mf` | Large housing, with the device name and button labels |
| `enclosure-small.f3d`, `enclosure-large.f3d` | Fusion 360 designs, if you want to change something |

The Fusion files also contain simple block models of the board and its tall parts, which help when checking a change for fit. They are not meant to be printed.

## Parts

Each housing is four printed parts:

- **Base.** Holds the board and hangs on the wall.
- **Lid.** Snaps onto the base. The lettering and the small window over the light are separate bodies set flush into the lid, so they can be printed in other colours.
- **Two button caps.** They drop into the lid from the inside.

## Printing

The `.3mf` files are Bambu Studio projects set up for a Bambu Lab H2C with a 0.4 mm nozzle and PLA. They already contain the print settings, the colour assigned to each part and the plate layout, so in Bambu Studio you can open one and print. With another printer or slicer, use the notes below.

- **Orientation.** Print the base with its back on the bed. Print the lid face-down, so the lettering comes out flat and crisp against the bed. Print the caps with the round top on the bed.
- **Supports.** None are needed. The top of the cable opening and the small pockets behind the wall-mount slots are short bridges.
- **Colours.** The design assumes one body colour, a contrasting colour for the lettering, red and green for the caps, and white or a translucent filament for the light window.
- **Single-colour printers.** Print the lid in one colour. The lettering will not show, but everything works. For the light, either print the window body in the lid colour and let the light glow through it, or leave the window body out for an open hole.

## Hardware

| Item | Quantity | Notes |
|---|---|---|
| M3 screws, 6 to 8 mm long | 3 | Hold the board to the posts. They thread straight into the printed plastic, so stop when they are snug. |
| Wall screws, #6 or M3.5 pan head | 2 | The head must be no wider than 8 mm and the shank no thicker than 4 mm. |

## Assembly

1. Lower the board into the base with the XIAO already plugged in. The RJ45 jack and the USB-C connector line up with the openings in the bottom wall.
2. Fasten the board with the three M3 screws.
3. Drop the two caps into the lid from the inside: red on the CLOSE side, green on the OPEN side.
4. Holding the lid face-down so the caps stay in place, bring the base down onto it and press until it clicks.
5. Check that each button clicks when pressed and springs back.

To open it again, slide a fingernail or a small flat screwdriver into the notch at the top edge of the lid.

## Mounting

1. Drive two screws into the wall, level with each other and the right distance apart (20 mm for the small housing, 36 mm for the large). Leave about 2 mm of shank showing under each head.
2. Hang the housing on the screw heads and let it slide down until it stops. The cables leave from the bottom.

Mount it where the Wi-Fi signal is reasonable, and avoid fixing it directly to a metal surface, which weakens the XIAO's small antenna.

## Changing the design

The lid has blank areas for your own labels or markings. In most slicers you can add a text or shape part to the lid and give it another colour without touching the Fusion file.
