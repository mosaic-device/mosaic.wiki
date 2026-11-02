# Hardware Constraints
 
Part of the [[Device Experience Spec]] (#56). What the device physically is, and what that means for the spec. Sources: BOM (STG-455) and Design Review deck, slides 6–9 and 18. For wiring and power details, see [[Hardware Wiring and Power]].
 
## Hardware
 
| Area | What we have | What it means for the spec |
| --- | --- | --- |
| Main unit | Waveshare ESP32-P4 Wi-Fi 6 Touch LCD 5": 720 × 1280 panel, GT911 5-point touch, ES8311 audio codec + speaker, ESP32-C6 radio (Wi-Fi 6, BLE 5) | Screen and speaker are fixed. Touch exists but is secondary (FR-10). |
| Input | KY-040 rotary encoder: A, B and switch only | Turn and press only. **There is no back button**, so back must be a gesture (long press, double press, touch or timeout). |
| Status ring | 8 × WS2812 RGB LEDs around the knob | Addressable. Each LED covers 45°, so the ring can show color, a fill level in eighths, or one position. |
| Ambient strip | 12 × WS2812 RGB LEDs on the back/bottom | Lights the desk behind the device. Best used as one color across the strip. |
| Light sensor | BH1750 (I²C, 3.3 V) | Digital lux sensor, 1–65,535 lx, so a smooth brightness curve is realistic. |
| Layout | Screen left, knob right inside the ring, speaker grille on top, USB-C and strip at the back | The knob sits beside the screen, so focus can follow the hand. Ring feedback appears where the user is touching. |
| UI framework | LVGL 9.4.0 | LVGL's encoder model (focus groups; press toggles navigate/edit) should be the basis of the input contract. |
| Admin side | .NET backend, React admin app (pairing and service connections), Tauri desktop companion, Protobuf over WebSocket | Setup and pairing happen in the admin app, so the device's setup state shows what to do there. |
 

 
At full white, the 20 LEDs can draw about 1.2 A, which fits the planned 5 V / 3 A USB-C supply alongside the board. The strip's brightness cap (see [[Feedback Language]]) keeps it well below that.
 
## Requirements that constrain the spec
 
From the functional requirements
 
| FR | Requirement | Constrains |
| --- | --- | --- |
| FR-9 | Home screen readable at a glance; contrast at least 4.5:1 | Idle/home layout |
| FR-10 | Every screen reachable with the knob alone; touch is secondary | Every state works without touch |
| FR-11 | Alert priorities; focus mode hides non-urgent alerts | Focus mode track; priority field |
| FR-12 | Steady LED colors that never flash; adjustable brightness | No blinking for notifications or errors |
| FR-13 | Every color-coded status also shown by icon or text | Every LED meaning has an on-screen match |
| FR-14 | Privacy mode hides message content | Notification and detail screens |
| FR-15 | Keep last data with a stale indicator; reconnect automatically | Connection track |
| FR-16 | Wi-Fi setup and account linking in 5 minutes or less | Setup flow; walkthrough target |
 
