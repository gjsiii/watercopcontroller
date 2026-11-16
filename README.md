# WaterCop Controller

A small board and 3D-printed housing that connect a WaterCop automatic water shut-off valve to [Home Assistant](https://www.home-assistant.io/) through [ESPHome](https://esphome.io/).

It plugs into the valve's own RJ45 accessory jack. It reports whether the valve is open or closed, lets you open or close it from Home Assistant, and has a status light and two buttons on the box itself.

Everything needed to build one is in this repository: the schematic, the board manufacturing files, the parts list, the firmware, and the housing.

> **Status: designed, not yet proven.** The housing has been printed. The circuit board has not been manufactured or tested yet, and the firmware has been checked by ESPHome's validator but has not run on hardware. Treat the design as a draft and check it against your own valve before relying on it. For context, an earlier version of this controller, with a different board and the firmware this one is based on, has run the same kind of valve without a fault for more than three years.

<!-- Photos of a finished unit will replace or join these renderings. -->
![Housing, front](docs/images/housing-large-front.png)
![Housing, small version](docs/images/housing-small.png)
![Board, top](docs/images/board-top.png)
![Board, underside](docs/images/board-bottom.png)

## What it does

- **Reports the valve position** to Home Assistant as a valve entity plus two sensors (open, closed).
- **Opens and closes the valve** from Home Assistant, including from automations.
- **Shows the position on a light:** green for open, red for closed, blinking amber while the valve is moving or its position is unknown.
- **Has two buttons, CLOSE and OPEN.** Each must be held for two seconds, so a bump does nothing.
- **Runs from USB-C** through a plug-in Seeed XIAO ESP32-C6.

## What you need

| Item | Notes |
|---|---|
| A WaterCop valve with the RJ45 accessory jack | Designed against the WaterCop Classic manual. Check your model's manual before building; see [Compatibility](#compatibility). |
| The circuit board | Order it assembled from JLCPCB with the files in [`hardware/fabrication`](hardware/fabrication). See [`hardware/ORDERING.md`](hardware/ORDERING.md). |
| Seeed Studio XIAO ESP32-C6 | With its pin headers soldered on. |
| One RJ45 jack and two 7-pin sockets | Through-hole parts you solder yourself. Part numbers are in the ordering guide. |
| A printed housing | Two sizes in [`enclosure`](enclosure). See [`enclosure/PRINTING.md`](enclosure/PRINTING.md). |
| Three M3 screws, two wall screws | Sizes are in the printing guide. |
| An Ethernet patch cable and a USB-C power supply | The cable must be wired straight through (not a crossover). |
| Home Assistant with ESPHome | To build and install the firmware. |

Soldering is limited to the jack and the two sockets. All the small surface-mount parts are placed by the board manufacturer.

## Building one

1. **Order the board.** Follow [`hardware/ORDERING.md`](hardware/ORDERING.md). Buy the jack, the sockets and the XIAO at the same time.
2. **Print the housing.** Follow [`enclosure/PRINTING.md`](enclosure/PRINTING.md).
3. **Solder the three through-hole parts** onto the top of the board: the RJ45 jack (J1) and the two sockets (J2, J3).
4. **Install the firmware** on the XIAO before fitting it; see [Firmware](#firmware).
5. **Plug the XIAO into the sockets** with its USB-C connector facing the same edge as the RJ45 jack.
6. **Test on the bench first.** Power it over USB-C with no valve connected. The light should blink amber and the device should appear in Home Assistant.
7. **Connect the valve** with the patch cable and confirm the light and Home Assistant agree with the valve's real position. Then try OPEN and CLOSE while you are standing next to the valve.
8. **Fit it in the housing** and hang it on the wall with the cables leaving downwards.

## How it works

The WaterCop's accessory jack carries two things: a pair of contacts that tell you where the valve is, and two inputs that make it move.

**Moving the valve.** The WaterCop supplies 5 V on pin 7. Connecting pin 7 to pin 6 for a moment opens the valve; connecting it to pin 5 closes it. The board does this with two solid-state relays (Toshiba TLP172AM). Each relay is switched by light inside the part, so the ESP32 and the WaterCop share no electrical connection on these lines. The firmware closes a relay for one second and never closes both at once.

**Reading the position.** The board sends 3.3 V out on pin 3 through a resistor. The WaterCop returns it on pin 4 when the valve is open and on pin 2 when it is closed. Each return line has a pull-down resistor, a series resistor and a small capacitor in front of the ESP32.

**Protection.** All six cable lines have a 12 V transient-suppression diode.

### RJ45 pins (T568B numbering)

| Pin | Use | Connected to |
|---|---|---|
| 1 | Not used | |
| 2 | Status: closed | GPIO1 (XIAO D1) |
| 3 | Status common | 3.3 V through 220 Ω |
| 4 | Status: open | GPIO0 (XIAO D0) |
| 5 | Control: close | Relay U2, driven by GPIO22 (D4) |
| 6 | Control: open | Relay U1, driven by GPIO21 (D3) |
| 7 | 5 V from the WaterCop | Both relays |
| 8 | Not used | |

### XIAO ESP32-C6 pins

| XIAO pin | GPIO | Use |
|---|---|---|
| D0 | 0 | Input: valve open |
| D1 | 1 | Input: valve closed |
| D2 | 2 | Status light data |
| D3 | 21 | Output: open valve |
| D4 | 22 | Output: close valve |
| D8 | 19 | OPEN button |
| D9 | 20 | CLOSE button |
| D5, D6, D7, D10 | 23, 16, 17, 18 | Spare, brought out to pads J4 with 3.3 V and ground |

The full schematic is in [`hardware/schematic.pdf`](hardware/schematic.pdf) (also as an [image](hardware/schematic.png)).

## Firmware

The ESPHome configuration is [`firmware/esp-watercop.yaml`](firmware/esp-watercop.yaml).

1. Copy [`firmware/secrets.example.yaml`](firmware/secrets.example.yaml) to `secrets.yaml` and fill in your Wi-Fi details and your own keys.
2. Add `esp-watercop.yaml` to your ESPHome dashboard, or build it from the command line with `esphome run esp-watercop.yaml`.
3. The first installation has to go over USB-C. After that, updates work over Wi-Fi.

In Home Assistant the device provides a valve named "WaterCop Shutoff" and two sensors, "Valve Open" and "Valve Closed".

Things you may want to change are at the top of the file: `pulse_time` (how long a control contact stays closed; the WaterCop manual asks for one to three seconds) and `button_hold` (how long a button must be held).

## The board

- 49 × 38 mm, two layers, all parts on top.
- Three 3.2 mm mounting holes for M3 screws.
- A QR code on the underside links back to this repository.
- Designed in EasyEDA Pro. The editable project is in [`hardware/easyeda`](hardware/easyeda) if you want to change it.

## The housing

Two sizes are provided. Both hold the same board, snap shut without screws and hang on two screw heads.

| | Small | Large |
|---|---|---|
| Face | 54 × 42 mm | 70 × 62 mm |
| Depth | 26 mm | 26 mm |
| Buttons and light | Upper left of the face | Centred on the face |
| Wall screws | 20 mm apart | 36 mm apart |

The small one is about as compact as the board allows. The large one is easier to notice on a wall. Both leave blank areas on the lid if you want to add your own markings.

## Compatibility

The pinout comes from the WaterCop Classic installation manual and from an earlier controller that ran on the same valve. Other WaterCop models may use the jack differently. Before connecting anything, compare the pin table above with the manual for your valve.

## Background

This is the second version. The first worked, but it was a prototype: stacked boards, mechanical relays and none of the protection or isolation a device left alone in a house should have. This version was redesigned from the start so that it would be worth sharing.

## Repository layout

```
hardware/      schematic, EasyEDA project, manufacturing files, ordering guide
enclosure/     Fusion 360 and 3MF files for both housings, printing guide
firmware/      ESPHome configuration and an example secrets file
docs/images/   renderings and photos
```

## Disclaimers

**Use at your own risk.** This device controls the water supply to a building. A fault in the board, the firmware, your Wi-Fi or Home Assistant could leave the valve open when you wanted it closed, or closed when you needed water. Do not make it your only protection against leaks, and keep the valve's own controls accessible. The design is provided as-is, without warranty of any kind; see the [licence](LICENSE).

**No affiliation.** This is an independent hobby project. It is not affiliated with, endorsed by or supported by the makers of WaterCop, Home Assistant, ESPHome or Seeed Studio. Their names are used only to say what this project works with.

## Licence

Released under the [MIT Licence](LICENSE). You are welcome to build it, change it and share your changes.
