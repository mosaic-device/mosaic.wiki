Welcome to the **Mosaic** wiki! Mosaic is an embedded developer dashboard: an ESP32-P4 desk device with a touchscreen, a rotary dial and ambient lighting, plus a C# backend that connects it to GitHub, Discord, Google Calendar and more.

## Planning
- [[Milestone Table]]: Fall 2026 deliverables for the frontend/backend and firmware/hardware teams

## Research
- [[Research on external service integration Platforms|Research on N8n, Home Assistant, Activepieces]]: what we're borrowing for the integration layer
- [[Backend Architecture & Webhooks|Backend Architecture & Webhooks]]: info on the overall backend design

## Design
- [[Device Experience Spec]]: issue #56 (draft), the device's screens, controls, lights and sounds
  - [[State Map]]: boot, setup, idle, notification, detail and settings states and how they connect
  - [[Input Contract]]: touch and dial behavior per state, focus and unavailable actions
  - [[Feedback Language]]: status ring, ambient strip, brightness and speaker cues
  - [[Hardware Constraints]]: screen, dial, LED, light sensor and speaker limits the design works within

## Contracts
- [[Admin API Contract]]: issue #71, the admin app and backend API, errors and sessions
- [[Device Connection and Pairing Flow]]: issue #57 (draft), pairing, reconnect, failure outcomes and credentials
- [[Device Connection Protocol]]: issue #59 (draft), frames, ordering, version behavior and secrets
- [[Notification Delivery Protocol]]: issue #102 (draft), sending a notification to a device and its receipt
- [[GitHub Integration]]: M4, issue #184 (draft), connecting GitHub, which activity notifies, and actions from the device

## Hardware
- [[Hardware Wiring and Power]]: parts, pin connections, power plan and pre-order checks
- [[Carrier PCB]]: the board that connects the encoder, light sensor and LEDs to the header


## Links
- [Repository](https://github.com/mosaic-device/mosaic)
- [Project board](https://github.com/orgs/mosaic-device/projects/)