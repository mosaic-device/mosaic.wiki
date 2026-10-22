# Hardware Wiring and Power

Wiring and power plan for the **Waveshare ESP32-P4-WIFI6-Touch-LCD-5** ([issue #58](https://github.com/mosaic-device/mosaic/issues/58)). Uses the PoC pin assignments, checked against the board pinout, schematic, and firmware.

## Current setup

- Board powered by a laptop over USB.
- Encoder powered at **3.3V**; owner reports it works. Keep it at 3.3V, not the listing's advertised 5V, to avoid 5V signals entering the P4.
- One **8-LED ring**, powered from the board's 5V header. Data passes through a resistor; its value is not recorded. No level shifter confirmed.
- LED strip not ordered yet. Plan for about **12 LEDs**.

## Parts

| Part              | Product                                                                      |
| ----------------- | ---------------------------------------------------------------------------- |
| Board and speaker | [Waveshare P4 5-inch](https://www.amazon.com/dp/B0GS9HVJTF)                  |
| Encoder           | [JTAREA KY-040 with breakout](https://www.amazon.com/dp/B0D2TW63G1)          |
| Light sensor      | [HiLetgo GY-302 / BH1750](https://www.amazon.com/dp/B00M0F29OS)              |
| LED ring          | [Geekstory 8-LED WS2812B](https://www.amazon.com/dp/B0BYD6MSSX)              |
| LED strip         | [BTF-LIGHTING 5V WS2812B, 60 LEDs/m](https://www.amazon.com/dp/B01CDTED80)   |
| USB-C extension   | [JUXINICE 8-inch right-angle, USB 2.0](https://www.amazon.com/dp/B0D9XKQ5FY) |

## Wiring

**GPIO numbers and physical header pin numbers are different.** Use the board silkscreen to orient the 40-pin header; do not use a Raspberry Pi pinout. All P4 GPIO signals must stay at **3.3V or below**.

| Connection             | GPIO | Physical header pin                                      |
| ---------------------- | ---- | -------------------------------------------------------- |
| Encoder CLK / A        | 5    | 11                                                       |
| Encoder DT / B         | 4    | 14                                                       |
| Encoder SW / button    | 2    | 8                                                        |
| Ring DIN               | 28   | 16                                                       |
| Strip DIN (planned)    | 29   | 20                                                       |
| BH1750 SDA             | 21   | 15                                                       |
| BH1750 SCL             | 22   | 17                                                       |
| Encoder and sensor VCC | —    | 2 or 18: **3.3V**                                        |
| Ring and strip power   | —    | 1 or 3: **5V**                                           |
| Peripheral ground      | —    | Any GND pin, such as 5 or 10                             |
| Speaker                | —    | Dedicated speaker connector; supplied **8Ω, 2W** speaker |

- Join all peripheral grounds to board ground. Use short LED power wires; don't run LED current through sensor/encoder ground wires.
- Encoder inputs need pull-ups to **3.3V**, never 5V. Check the breakout's pin labels before connecting.
- BH1750 uses its own I2C bus on GPIO21/22. Start at 100kHz, address `0x23` (ADDR low) or `0x5C` (ADDR high). Check existing pull-ups before adding any; they must pull to 3.3V.
- Connect LED data to **DIN**, not DOUT. Proposed final series resistor: **330Ω on each data line**.
- Neither speaker lead connects to ground.

### Pin conflicts checked

The peripheral map above does not overlap these board connections:

| Board function            | Reserved GPIOs                       |
| ------------------------- | ------------------------------------ |
| Display                   | 26, 27 and dedicated MIPI lanes      |
| Touch / audio control I2C | 7, 8                                 |
| Audio                     | 9–13, 53                             |
| Hosted Wi-Fi              | 14–19, 54; also reserve 6 for C6 IO2 |
| microSD                   | 39–44                                |
| USB                       | 24, 25 and dedicated USB pins        |

The board's BOOT button uses GPIO35, not encoder GPIO2.

## Final power plan

**One USB-C supply → board → 5V header → ring and short strip.** No separate LED supply is planned.

- Choose a reputable supply explicitly supporting **5V / 3A**, with a suitable cable. The exact adapter is not selected.
- Use the board's **USB-to-UART USB-C input**. Do not feed higher voltages into the board/header.
- Use **30% as the chosen LED brightness ceiling**: it matches the PoC, looks good to the owner, and 80% was too bright. Effects may run dimmer. This is a visual preference, not a measured electrical maximum.
- Keep LEDs off at startup. M2 firmware must enforce the 30% ceiling on every effect, including tests and errors.
- Budget for **8 ring LEDs + 12 strip LEDs**. Cut the strip only at marked cut points and confirm the actual count.
- Proposed protection: **1000µF, 10V capacitor** across LED 5V/GND near the connection, observing polarity; confirm startup/inrush behavior. Size any fuse and wiring for the actual power path. A brightness cap is not short-circuit protection.

Conservative LED estimate, using 60mA per pixel at full white:

| Load               | Full brightness | At 30%    |
| ------------------ | --------------- | --------- |
| Ring: 8 LEDs       | 480mA           | 144mA     |
| Strip: 12 LEDs     | 720mA           | 216mA     |
| **Total: 20 LEDs** | **1.2A**        | **360mA** |

These are estimates, plus idle current. Allow roughly another **0.5A for 2W speaker output** at 80% amplifier efficiency, plus the board, screen and Wi-Fi load.

**Board-header power capacity and total current draw have not been verified.** A 5V/3A supply rating is not a header rating; the schematic's “3A MAX” label applies to the 3.3V regulator. No measurement equipment is currently available. This plan covers USB power only, not battery operation/charging.

## LED data: direct GPIO unless testing shows problems

**Leave out the level shifter if the complete prototype works reliably with direct GPIO data.** Test the ring and strip at 30%, using the intended wire lengths, with screen, Wi-Fi and audio active and through repeated power cycles. Random colors or flickering are reasons to investigate the signal and power wiring.

Direct 3.3V data is not guaranteed by the ring listing; successful testing applies to this assembly, not every replacement LED batch. If needed, a **74AHCT125** powered from the LED 5V rail converts data to 5V. The series resistor alone does not change signal voltage.

```text
GPIO → level shifter → 330Ω resistor → LED DIN
```

No PoC rewire is required by this plan. If fitted, use two channels: one for the ring and one for the strip. For a standard 14-pin part, confirm the manufacturer's pinout:

| Chip pins | Connect to                                       |
| --------- | ------------------------------------------------ |
| 14 / 7    | LED 5V / common GND                              |
| 1 / 2 / 3 | GND / GPIO28 / resistor → ring DIN               |
| 4 / 5 / 6 | GND / GPIO29 / resistor → strip DIN, when fitted |

Fit **100nF between pins 14/7** near the chip and approximately **10kΩ pull-downs on used inputs** to keep data low during reset. Disable unused channels by tying their /OE pins high, tie unused inputs to GND, and leave unused outputs disconnected. Do not drive data into unpowered LEDs or an unpowered shifter. Do not substitute a generic I2C level shifter or a 5V HC buffer.

## Decisions complete

- [x] Parts identified and pin map checked.
- [x] Encoder operation at 3.3V confirmed by the owner.
- [x] Power arrangement chosen: USB-C into the board; LEDs from its 5V header.
- [x] Brightness ceiling chosen: 30%.
- [x] LED data approach chosen: direct GPIO if complete-prototype testing is reliable.

## Before ordering the first PCB

- [ ] Connect the short strip and test everything together at 30%, including white LEDs, screen, Wi-Fi, audio and repeated power cycles. Use the intended wires and USB extension; investigate flickering, resets or unusual heat.
- [ ] Record the actual strip LED count and data resistor value so the PCB matches the tested circuit.
- [ ] Review the schematic and PCB layout: match the physical board revision, check connector orientation and footprints, sensor pull-ups, and power/ground routing and trace sizes. Run the PCB tool's electrical and layout checks, then order a small prototype batch.

## Sources

- [Waveshare pinout and board documentation](https://docs.waveshare.com/ESP32-P4-WIFI6-Touch-LCD-5)
- [Waveshare board schematic](https://github.com/waveshareteam/ESP32-P4-WIFI6-Touch-LCD-5/blob/main/hardware/schematic/ESP32-P4-WIFI6-Touch-LCD-5-Schematic.pdf)
- [Mosaic BSP pin definitions](https://github.com/mosaic-device/mosaic/blob/main/firmware/components/esp32_p4_wifi6_touch_lcd_5/include/bsp/esp32_p4_wifi6_touch_lcd_5.h)
