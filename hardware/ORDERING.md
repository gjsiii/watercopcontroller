# Ordering the board

The board is meant to be ordered from [JLCPCB](https://jlcpcb.com/) with their PCB Assembly service, which makes the board and solders on all the small parts. You then add three through-hole parts by hand.

Other manufacturers will work too. The Gerber files are standard; the BOM and pick-and-place files use JLCPCB/LCSC part numbers.

## Files

| File | What it is |
|---|---|
| `fabrication/gerber.zip` | The board itself |
| `fabrication/bom.xlsx` | Parts list for assembly |
| `fabrication/pick-and-place.xlsx` | Where each part goes |
| `schematic.pdf` | The circuit, for reference |
| `easyeda/` | Editable EasyEDA Pro schematic and board files |

## Steps at JLCPCB

1. Upload `gerber.zip` on the JLCPCB order page. The defaults are fine: two layers, 1.6 mm thick. The minimum quantity is five boards.
2. Turn on **PCB Assembly**. Choose **Economic**, **top side**, and how many of the five boards you want assembled (two is the minimum).
3. Upload `bom.xlsx` and `pick-and-place.xlsx` when asked.
4. In the parts list, **untick J1, J2 and J3**. These are the through-hole jack and sockets, which you solder yourself. J4 is a row of spare pads and is left empty.
5. Check that every remaining part shows as in stock. If one does not, see [Substitutions](#substitutions).
6. In the placement preview, check the orientation of the two relays (U1, U2) and the LED (LED1). JLCPCB's engineers also review this, but it is worth a look.

## Parts placed by JLCPCB

| Ref | Part | LCSC no. |
|---|---|---|
| U1, U2 | Toshiba TLP172AM(TPL,E solid-state relay | C2152276 |
| LED1 | Worldsemi WS2812C-2020-V6 addressable LED | C55109522 |
| D1–D5 | SD12C 12 V bidirectional TVS diode | C502534 |
| SW1, SW2 | XKB TS-1187A-B-A-B tactile switch | C318884 |
| R1–R4 | 220 Ω resistor, 0603 | C22962 |
| R5–R10 | 10 kΩ resistor, 0603 | C25804 |
| R11, R12 | 4.7 kΩ resistor, 0603 | C23162 |
| C1–C4 | 100 nF capacitor, 0603 | C14663 |
| C5 | 10 µF capacitor, 0603 | C19702 |

## Parts to buy separately

JLCPCB does not ship loose parts, so order these from [LCSC](https://www.lcsc.com/) or another supplier.

| Ref | Part | LCSC no. | Per board |
|---|---|---|---|
| J1 | Connfly DS1128-09-S8B8S shielded RJ45 jack | C77851 | 1 |
| J2, J3 | HCTL PM254-1-07-Z-8.5 socket, 1×7, 2.54 mm, 8.5 mm tall | C2897370 | 2 |
| | Seeed Studio XIAO ESP32-C6 | | 1 |

If you use a different RJ45 jack, check its footprint against the board first. Jacks are not interchangeable.

The housing is sized for 8.5 mm sockets. Taller sockets will not fit under the lid.

## Soldering

All three parts go on the top of the board, the side with the other components.

1. Solder the two sockets (J2, J3). Plugging the XIAO into them first keeps them straight and correctly spaced while you solder.
2. Solder the RJ45 jack (J1), pressed flat against the board.
3. Trim any leads that stick out more than about 2 mm underneath, so they clear the housing.

## Substitutions

- **LED1.** The data input must accept a 3.3 V signal while the LED runs from 5 V. The WS2812C-2020-V6 does. Several similar-looking parts do not, including the WS2812C-2427 and the older WS2812C-2020-V1/W.
- **Resistors and capacitors.** Any 0603 part of the same value will do.
- **Relays.** A replacement needs the same footprint and pin order, and an LED that turns on fully at about 9 mA.
