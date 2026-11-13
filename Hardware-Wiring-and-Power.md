# Hardware Wiring and Power

Wiring and power plan for the **Waveshare ESP32-P4-WIFI6-Touch-LCD-5** ([issue #58](https://github.com/mosaic-device/mosaic/issues/58)). Uses the PoC pin assignments, checked against the board pinout, schematic, and firmware. The peripherals connect through the [[Carrier PCB]], which follows this pin map.

## Current setup

- Board powered by a laptop over USB.
- Peripherals plug into the [[Carrier PCB]] (REV A, designed, not yet fabricated), which replaces the hand-wired perfboard. The perfboard used 220Ω data resistors and drove the LEDs straight from the GPIO.
- Encoder powered at **3.3V**; owner reports it works. Keep it at 3.3V, not the listing's advertised 5V, to avoid 5V signals entering the P4.
- One **8-LED ring**, powered from the board's 5V header.
- LED strip not yet obtained or tested. Plan for about **12 LEDs**.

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
| Encoder and sensor VCC | —    | 2 or 18: **3.3V** (the carrier uses 2)                   |
| Ring and strip power   | —    | 1 or 3: **5V**                                           |
| Peripheral ground      | —    | Any GND pin, such as 5 or 10                             |
| Speaker                | —    | Dedicated speaker connector; supplied **8Ω, 2W** speaker |

- Join all peripheral grounds to board ground. Use short LED power wires; don't run LED current through sensor/encoder ground wires.
- Encoder inputs need pull-ups to **3.3V**, never 5V. Check the breakout's pin labels before connecting.
- BH1750 uses its own I2C bus on GPIO21/22. Start at 100kHz, address `0x23` (ADDR low) or `0x5C` (ADDR high). Check existing pull-ups before adding any; they must pull to 3.3V.
- Connect LED data to **DIN**, not DOUT. The carrier has **330Ω on each data line**.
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
- Protection on the carrier: a **1.1A resettable fuse** on the LED 5V and **two 22µF ceramics** across it. A large electrolytic would only add height and a bigger surge from USB at plug-in, and each LED has its own 100nF. A brightness cap is not short-circuit protection; the fuse is.

Conservative LED estimate, using 60mA per pixel at full white:

| Load               | Full brightness | At 30%    |
| ------------------ | --------------- | --------- |
| Ring: 8 LEDs       | 480mA           | 144mA     |
| Strip: 12 LEDs     | 720mA           | 216mA     |
| **Total: 20 LEDs** | **1.2A**        | **360mA** |

These are estimates, plus idle current. Allow roughly another **0.5A for 2W speaker output** at 80% amplifier efficiency, plus the board, screen and Wi-Fi load.

**Board-header power capacity and total current draw have not been verified.** A 5V/3A supply rating is not a header rating; the schematic's “3A MAX” label applies to the 3.3V regulator. No measurement equipment is currently available. This plan covers USB power only, not battery operation/charging.

## LED data: 5V buffer, direct GPIO selectable

WS2812B data needs about 0.7 × VDD to read as high, about 3.5V on a 5V supply, so 3.3V GPIO data is marginal even when it works on the bench. The carrier drives each LED output through a **74AHCT1G125** powered from the fused LED 5V:

```text
GPIO → 74AHCT1G125 → jumper (BUF) → 330Ω → LED DIN
```

- **10kΩ pull-downs** keep each data line low while the P4 boots, so the LEDs don't latch random colors.
- Because the buffer shares the LEDs' fused supply, data is never driven into unpowered LEDs.
- If the buffer causes trouble, each output's jumper can be switched to drive the LEDs straight from the GPIO, as the prototype did. The steps are on [[Carrier PCB]].

## Decisions complete

- [x] Parts identified and pin map checked.
- [x] Encoder operation at 3.3V confirmed by the owner.
- [x] Power arrangement chosen: USB-C into the board; LEDs from its 5V header.
- [x] Brightness ceiling chosen: 30%.
- [x] LED data approach chosen: 5V buffer by default, direct GPIO selectable by jumper.
- [x] [[Carrier PCB]] designed (REV A).

## Before ordering the first PCB

- [ ] Connect the short strip and test everything together at 30%, including white LEDs, screen, Wi-Fi, audio and repeated power cycles. Use the intended wires and USB extension; investigate flickering, resets or unusual heat.
- [ ] Record the actual strip LED count.
- [x] Record the data resistor value: **330Ω** on the carrier.
- [x] Review the schematic and PCB layout: board revision, connector orientation and footprints, sensor pull-ups, power/ground routing and trace sizes. ERC and DRC pass in the repository and in CI.
- [ ] Order a small prototype batch.

## Sources

- [Waveshare pinout and board documentation](https://docs.waveshare.com/ESP32-P4-WIFI6-Touch-LCD-5)
- [Waveshare board schematic](https://github.com/waveshareteam/ESP32-P4-WIFI6-Touch-LCD-5/blob/main/hardware/schematic/ESP32-P4-WIFI6-Touch-LCD-5-Schematic.pdf)
- [Carrier PCB design files](https://github.com/mosaic-device/mosaic/tree/main/hardware/pcb)
- [Mosaic BSP pin definitions](https://github.com/mosaic-device/mosaic/blob/main/firmware/components/esp32_p4_wifi6_touch_lcd_5/include/bsp/esp32_p4_wifi6_touch_lcd_5.h)
