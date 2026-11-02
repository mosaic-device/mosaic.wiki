# Feedback Language

Part of the [[Device Experience Spec]] (#56). What the status ring, ambient strip and speaker do, and how brightness follows the room.
 
## Rules
 
- **Never flash (FR-12).** Both lights fade smoothly between colors, over about one second.
- **Never color alone (FR-13).** Every light meaning is also shown on screen as an icon or text.
- **Interrupt as little as possible.** The lights only change for notifications; setup, pairing and errors are explained on screen.

## The two lights
 
| | Status ring | Ambient strip |
| --- | --- | --- |
| Hardware | 8 × WS2812 around the knob | 12 × WS2812 on the back/bottom |
| Normally | User's chosen color (default **white**) | User's chosen color (default **white**) |
| During a notification | **Blue** | **Blue** (same as the ring) |
| Stays blue until | You check Activity | You check Activity |
| Follows room light | Yes | Yes |

## Per-state feedback
 
| State | Status ring | Ambient strip | Sound |
| --- | --- | --- | --- |
| Idle / Home | User color | User color, follows room light | None |
| Setup / pairing | User color (may use color for pairing) | User color | Confirmation tone when pairing succeeds |
| New notification | Fades to blue; stays until Activity is checked | Fades to blue; same duration | Soft chime (on by default; can be turned off) |
| New notification, non-urgent, focus mode on | Unchanged  | Unchanged | None |
| Error | User color | User color | None |
 
## Colors
 
| Meaning | Color | Note |
| --- | --- | --- |
| Notification | Blue | Changed from green, which already means "build passed" on the GitHub board |
| Strip default | White | User can pick another preset in Settings |
| Strip presets | User's choice | **Must not include blue**, so a notification always stands out |


**Note:** Colors will be able to be configured by the user

## Ambient brightness

- the **strip** follows the BH1750 light sensor: dimmer in dark room, brighter in daylight.
- proposed limits (to test on hardware): about 5% minimum, about 60% maximum, with gamma corrections so brightness steps look even. The 60% cap keeps it calm and with the power budget.

## Sound

| Event | Sound | Setting |
| --- | --- | --- |
| Notification popup | Soft chime | On by default; user can turn off in Settings |
| Pairing succeeds | Confirmation tone (discuss this) | Always |
| Error | None | The screen explains |
| Everything else | None | |
