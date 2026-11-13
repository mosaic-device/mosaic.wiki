# Carrier PCB

The carrier is a 30 × 70 mm board that plugs onto pins 1–20 of the Waveshare board's 40-pin header and gives the encoder, light sensor, LED ring and LED strip each a latching JST-XH connector. It replaces the hand-wired perfboard prototype ([issue #159](https://github.com/mosaic-device/mosaic/issues/159)). The pin map is the one on [[Hardware Wiring and Power]], so the firmware is unchanged.

Design files, checks and ordering steps live in the repository: [`hardware/pcb/`](https://github.com/mosaic-device/mosaic/tree/main/hardware/pcb). This page records what the board is and how it differs from the prototype.

![Carrier PCB, top](https://github.com/mosaic-device/mosaic/blob/50aaa1e7d821ec698bb9feb9276330d831029a69/hardware/pcb/renders/top.jpg?raw=true)

## Fitting

- The 2 × 10 male header (J1) is on the underside and plugs into the Waveshare's female socket at pins 1–20. You solder it yourself; see [Assembly](#assembly).
- Pin 1 is the square pad, marked `1` on the top. It goes at the end of the Waveshare header nearest the corner mounting hole, with the 5V row nearest the board edge. The carrier then lies over the Waveshare board toward its middle.
- Nothing else is on the underside. Every other part is on the top.
- The speaker stays on the Waveshare board's own connector.

## Connectors and cables

Each cable is soldered to its module at one end and crimped into a JST-XH housing at the other. Pre-crimped leads work, so no crimp tool is needed. The pin order follows the module's own order, so the wires don't cross.

| Connector | Pins, from pin 1                               | Module pins                                   |
| --------- | ---------------------------------------------- | --------------------------------------------- |
| ENCODER   | GND, 3.3V, SW (GPIO2), DT (GPIO4), CLK (GPIO5) | KY-040: GND, +, SW, DT, CLK                   |
| LIGHT     | SDA (GPIO21), SCL (GPIO22), GND, 3.3V          | GY-302: SDA, SCL, GND, VCC (ADDR unconnected) |
| LED RING  | 5V, DIN (GPIO28), GND                          | Ring: 5V, DIN, GND; DOUT unused               |
| LED STRIP | 5V, DIN (GPIO29), GND                          | Strip: 5V, DIN, GND                           |

Every pin is labelled on the board, and a triangle marks each connector's pin 1.

## Circuit

- **LED data** goes through a 74AHCT1G125 buffer powered from the LED 5V, so the LEDs get a full 5V signal. A solder jumper per LED output chooses the path: the middle pad comes joined to **BUF** by a thin copper link. To drive an LED straight from the GPIO, cut that link and bridge the middle pad to **GPIO** with solder.
- **330Ω** in each data line, and **10kΩ pull-downs** that hold the data lines low while the P4 boots.
- **1.1A resettable fuse** on the LED 5V. If an LED cable shorts, the LEDs and buffers go dark while the rest of the device keeps running; unplug, fix the short, and it reconnects after about 30 seconds.
- **Two 22µF ceramics** across the LED supply, plus decoupling at each buffer and on the 3.3V rail.
- **No I2C pull-ups**: the GY-302 has its own. **No encoder pull-ups**: the KY-040 has 10kΩ on CLK, DT and SW.
- 3.3V comes from header pin 2. Pin 18 is the same rail on the Waveshare board and is left unconnected, as are pins 4 and 6 (the board's touch and audio I2C).

## Changes from the prototype

| Prototype (perfboard)               | Carrier PCB                                 |
| ----------------------------------- | ------------------------------------------- |
| Jumper wires and pin-header sockets | Keyed, latching JST-XH connectors           |
| LED data straight from the GPIO     | 5V buffer by default; direct GPIO by jumper |
| 220Ω data resistors                 | 330Ω                                        |
| No LED supply protection            | 1.1A resettable fuse                        |
| Bulk capacitor proposed: 1000µF     | Two 22µF ceramics, about 1.25 mm tall       |
| Hand soldered                       | JLCPCB assembles all but the header         |

## Assembly

- JLCPCB places every part except J1, using **Economic PCBA** on the top side: the resistors, capacitors, fuse, buffers and the four JST connectors.
- You solder **J1** on the underside: plastic against the board, short pin ends through to the top, long ends pointing down, pin 1 in the square pad. Any 2.54 mm 2 × 10 male header works, such as LCSC C124359; get a couple of spares.
- Why: placing an underside part needs Standard PCBA. For 5 boards that quoted **$102.25** against **$27.75** for Economic without J1 (November 2026), for 20 easy joints.

The repository's export writes the BOM and placement files for this split, with JLCPCB's part rotations already corrected; the ordering steps are in [`hardware/pcb/`](https://github.com/mosaic-device/mosaic/tree/main/hardware/pcb).

## Revisions

| Revision | Status                                  |
| -------- | --------------------------------------- |
| REV A    | Designed; not yet fabricated or fitted. |

The revision is printed under the wordmark. When the design changes, bump it (REV B, REV C) and add a row here describing what changed, so a physical board can always be matched to its files.

Before ordering REV A, finish the open checks on [[Hardware Wiring and Power]].
