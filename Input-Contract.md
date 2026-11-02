# Input Contract

## Fixed constraints
- **FR-10**: every screen must be reachable with the knob alone. Touch is a shortcut, never the only way.
- **KY-040 encoder:** turn and press only, there is no back button (TBD)
- **LVGL 9.4:** encoder input moves focus through groups; press toggles between moving focus and editing value.

## Rules (all screens)

| Input | Does |
| --- | --- |
| Turn | Moves focus to the next or previous control on the current screen. Focus wraps from last to first. |
| Short press (under 600 ms) | Activates the focused control, the same as tapping it. |
| Hold (600 ms) | **Back.** Never also counts as a press. Back with nowhere to go does nothing. |
| Touch | Tapping a control does the same as focusing it and pressing. Touch is a shortcut only (FR-10). |
| Sliders and values | Press to start editing, turn to change the value, press again to finish. |

**Focus:** each screen has its own focus group. Turning only moves through the visible screen. Returning to a screen puts focus back where it was.

**Unavailable actions:** the control is dimmed with a short reason in text (for example "Offline" or "Automatic brightness is on"). Turning skips it and tapping it does nothing. If a control becomes unavailable while focused, focus moves to the next available one.

**Confirmations:** "Enter setup mode", and any notification action marked as needing confirmation or destructive, take two presses within 10 seconds. The first press changes the label to "Press again to confirm".

## Per state

| State | Starts focused on | Turn | Press | Back (hold) |
| --- | --- | --- | --- | --- |
| Boot | nothing | nothing | nothing | nothing |
| Setup: waiting for Wi-Fi | nothing (QR and instructions only) | nothing | nothing | nothing |
| Setup: joining Wi-Fi / reaching server / server error | "Enter setup mode" | nothing else to focus | first press asks to confirm, second opens setup | nothing |
| Setup: waiting for pairing | "Enter setup mode" (to change the server) | nothing else to focus | same as above | nothing |
| Setup: update required | nothing | nothing | nothing | nothing |
| Home | first card | cards, then Settings | opens the focused item | nothing |
| Incoming notification | "View" | "View" / "Not now" | activates | same as "Not now" |
| Notification detail | first available action | actions, then Back | runs the action (twice if it needs confirmation) | Home |
| Settings | first control | controls, skipping disabled ones | toggles, or starts and finishes editing a value | Home, with focus on Settings |
| Any state while Offline or Reconnecting | unchanged | unchanged | actions that need the server are disabled with "Offline" | unchanged |