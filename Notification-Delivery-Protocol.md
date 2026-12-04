> **Approved — 2026-11-06.** Defines notification delivery for [#102](https://github.com/mosaic-device/mosaic/issues/102). It extends the [[Device Connection Protocol]] (#59, [PR #120](https://github.com/mosaic-device/mosaic/pull/120)), whose transport, ordering, close codes, frame limits and version rules all still apply. Approved by the firmware and backend reviewers; the schema below merged to `main` in [PR #122](https://github.com/mosaic-device/mosaic/pull/122). Change it only through a reviewed PR that updates this page too.
>
> **Updated — 2026-12-04.** Notification actions added for [#186](https://github.com/mosaic-device/mosaic/issues/186) in [PR #220](https://github.com/mosaic-device/mosaic/pull/220): schema in section 1, rules in section 5, golden frames in section 6.

This page says how the server sends a notification to a connected device and learns that it arrived. The mock notification in M3 (#106, #109, #112) and GitHub notifications in M4 use the same path. Every integration maps into this one notification shape; how each one maps is M4's work.

**Covered here:** the notification and receipt messages, their field rules, ordering, and what happens when the device is offline or never confirms; and notification actions: how a notification offers them, how the device asks the server to run one, and how the result comes back (section 5).
**Not covered:** where notifications come from or how they are stored and resent (M4's notification service), which actions each integration offers ([[GitHub Integration]] §6), and how the device shows a notification (#56, #112).

## 1. Schema

Part of `platform/packages/protocols/events.proto`, on top of the connection schema from #59. The messages the proof of concept had for notifications are gone; these replace them.

```proto
enum NotificationPriority {
  NOTIFICATION_PRIORITY_UNSPECIFIED = 0;
  NOTIFICATION_PRIORITY_NORMAL = 1;
  NOTIFICATION_PRIORITY_HIGH = 2;
}

message Notification {
  string id = 1 [(nanopb).max_size = 64];
  NotificationPriority priority = 2;
  string source = 3 [(nanopb).max_size = 32];
  string title = 4 [(nanopb).max_size = 128];
  string text = 5 [(nanopb).max_size = 1024];
  int64 occurred_at = 6;
  repeated NotificationAction actions = 7 [(nanopb).max_count = 2];
}

// Display strings are supplied by the integration. The device treats the ID
// as opaque and uses it only with this notification.
message NotificationAction {
  string action_id = 1 [(nanopb).max_size = 32];
  string label = 2 [(nanopb).max_size = 48];
  bool requires_confirmation = 3;
  string running_text = 4 [(nanopb).max_size = 48];
  string success_text = 5 [(nanopb).max_size = 48];
}

// Sent only after paired. A replay keeps all three IDs unchanged.
message NotificationActionRequest {
  string notification_id = 1 [(nanopb).max_size = 64];
  string action_id = 2 [(nanopb).max_size = 32];
  // A device-generated identifier encoded as 32 lowercase hexadecimal digits.
  string request_id = 3 [(nanopb).max_size = 33];
}

enum NotificationActionOutcome {
  NOTIFICATION_ACTION_OUTCOME_UNSPECIFIED = 0;
  NOTIFICATION_ACTION_OUTCOME_SUCCEEDED = 1;
  NOTIFICATION_ACTION_OUTCOME_FAILED_RETRYABLE = 2;
  NOTIFICATION_ACTION_OUTCOME_FAILED_FINAL = 3;
}

// Echoes the request IDs. Failure reasons are plain display text.
message NotificationActionResult {
  string notification_id = 1 [(nanopb).max_size = 64];
  string action_id = 2 [(nanopb).max_size = 32];
  string request_id = 3 [(nanopb).max_size = 33];
  NotificationActionOutcome outcome = 4;
  string reason = 5 [(nanopb).max_size = 96];
}

enum NotificationReceiptStatus {
  NOTIFICATION_RECEIPT_STATUS_UNSPECIFIED = 0;
  NOTIFICATION_RECEIPT_STATUS_STORED = 1;
  NOTIFICATION_RECEIPT_STATUS_DUPLICATE = 2;
  NOTIFICATION_RECEIPT_STATUS_INVALID = 3;
}

message NotificationReceipt {
  string notification_id = 1 [(nanopb).max_size = 64];
  NotificationReceiptStatus status = 2;
}

// BackendToDeviceEnvelope.payload
Notification notification = 4;
NotificationActionResult notification_action_result = 5;

// DeviceToBackendEnvelope.payload
NotificationReceipt notification_receipt = 2;
NotificationActionRequest notification_action_request = 3;
```

Largest messages, from the generated nanopb `_size` constants. Both fit the fixed frame limits in [[Device Connection Protocol]] section 1:

| Direction | Largest message | Frame limit |
| --- | --- | --- |
| Device → server | 135 bytes (a full action request) | 512 bytes |
| Server → device | 1,640 bytes (a notification with every field full and two actions) | 4,096 bytes |

**Left out on purpose.** A link is useless on a device that can't open one. An icon or category isn't needed while the title says what happened ("Build failed"). Each can be added later as a new field without breaking either side.

**No version bump.** No device has shipped protocol 1 yet, so notifications and receipts become part of version 1. From the first release, a device that never sends receipts will look as if it never answers (section 4).

## 2. Ordering

```mermaid
sequenceDiagram
    participant D as Device
    participant S as Server
    Note over D,S: After paired (Device Connection Protocol, section 3)
    S-->>D: notification (id)
    D->>D: Validate and store, then show and chime
    D->>S: notification_receipt (same id, status)
    Note over S: Next notification for this device, if any
```

1. The server sends notifications only after `paired`. A device that receives one earlier drops it, as section 3 of the connection protocol already says.
2. **The device confirms on receipt, not on view.** It sends `notification_receipt` as soon as it has decoded the notification and stored it in its Activity list, before showing it or playing the chime. A receipt never waits for the owner.
3. **One receipt per notification, in arrival order.** The device must accept a notification at any time after `paired`, even straight after another one.
4. **One at a time.** The server keeps at most one unconfirmed notification per device. It sends the next only after a receipt or a timeout (section 4). It may later allow more in flight without changing the device, because rule 3 already requires the device to handle back-to-back notifications.
5. The receipt's `notification_id` links it to its notification.
6. The server ignores a receipt whose `notification_id` it isn't waiting for, such as a late one that arrives after the timeout. The connection stays up.

## 3. Field rules

Proto3 has no required fields, so these rules are enforced by the receiver. The C# bindings enforce no nanopb limits, so **the server must check every limit before sending**. The device checks them again. Nanopb `max_size` counts **UTF-8 bytes including the terminating NUL**, not characters, so non-English text fits fewer characters.

| Field | Rule |
| --- | --- |
| `id` | 1–63 printable ASCII characters, chosen by the server and unique per device. A notification resent to the same device keeps its ID. |
| `priority` | `NORMAL` or `HIGH`. The device treats `UNSPECIFIED` or an unknown value as `NORMAL`. |
| `source` | 1–31 bytes of UTF-8. A short display label for where it came from, such as `GitHub` or `Calendar`. Not an identifier: the device never branches on it. |
| `title` | 1–127 bytes of UTF-8. The server truncates longer text at a character boundary and ends it with `…`. |
| `text` | 0–1,023 bytes of UTF-8, truncated the same way. |
| `occurred_at` | When the event happened, in Unix seconds, set by the producer. Not when it was sent, so a resend after a reconnect still shows the right time. Must be greater than 0. |
| Receipt `notification_id` | The notification's `id`, copied exactly. |
| Receipt `status` | Never `UNSPECIFIED`. The server treats `UNSPECIFIED` or an unknown value as `STORED`, since the notification evidently arrived. |

What the fields are for on the device (#112 decides the screens):

- **`priority`:** `HIGH` interrupts even in focus mode; `NORMAL` waits in Activity while focus mode is on. This is the [[State Map]]'s "urgent OR focus mode off" rule. For example, a failed build is `HIGH`; a review request or comment is `NORMAL`. A `LOW` level can be added later if something should never pop up.
- **`source` and `occurred_at`:** what privacy mode (FR-14) can still show without revealing content, such as "GitHub · 2 min ago", and what the Activity list shows for each item. The device's clock is synced by SNTP; if it isn't synced yet, the device leaves the time out rather than showing a wrong one.

Receipt statuses:

| Status | When the device sends it | What the server does |
| --- | --- | --- |
| `STORED` | The notification is new and is now in the device's list | Delivered |
| `DUPLICATE` | It already holds a notification with this ID, so nothing changed | Delivered. This makes a resend after reconnect safe |
| `INVALID` | It decoded the frame but a field breaks the rules above, such as an empty title or ID | Not delivered, and the server must not resend it. This points to a server bug, so the server logs it |

A frame the device can't decode, such as one that is truncated or has a field over its nanopb limit, has no readable ID, so the device can't send a receipt for it. It drops the frame, keeps the connection open, and the server times out (section 4). The server's own size checks should mean this never happens.

## 4. Offline, timeouts and lost connections

| Case | Server outcome | Connection |
| --- | --- | --- |
| Device not connected or not yet paired | **Offline**, reported immediately; nothing is sent | — |
| Receipt `STORED` or `DUPLICATE` | **Delivered** | Stays up |
| Receipt `INVALID` | **Rejected by device** | Stays up |
| No receipt within **10 seconds** | **No answer** | Stays up. Pings decide whether the link is alive (connection protocol section 6) |
| Connection lost while waiting | **No answer** | Already gone |

- **The server does not close a connection just because a receipt is missing.** A device that answers pings but not notifications has a firmware bug, and closing would only cause a reconnect loop.
- **The delivery path itself never queues or retries.** It reports one of the outcomes above and stops. #106's test notification reports that outcome directly, so the admin sees delivered, offline or no answer (#109).
- **Resending belongs to the producer.** M4's notification service keeps unconfirmed notifications and sends them again after the device's next `paired`, oldest first, with the same IDs. `DUPLICATE` makes that safe when the first copy did arrive.

## 5. Notification actions

Actions joined protocol version 1 in #186. `Notification.actions` is field 7, `notification_action_request` is field 3 of the device envelope, and `notification_action_result` is field 5 of the server envelope. Older peers skip unknown fields and ignore unknown application payloads after `paired`. The application frame and pairing rules in [[Device Connection Protocol]] still apply.

### Fields

- A notification offers zero to two actions. An action has an opaque `action_id` of 1–31 visible ASCII bytes (0x21–0x7e), unique within the notification and unchanged on resend. The order is the display order. Each action includes a label, running text and success text, each 1–47 UTF-8 bytes. These strings contain no ASCII controls, including NUL and DEL. The integration supplies them. `requires_confirmation` defaults to false.
- A request carries the same notification ID and action ID the server sent, plus a device-generated request ID of exactly 32 lowercase ASCII hexadecimal digits. Generate a fresh request ID for each new attempt. Copy all three IDs unchanged when replaying an attempt.
- A result echoes all three IDs. `SUCCEEDED` uses the descriptor's success text. `FAILED_RETRYABLE` and `FAILED_FINAL` carry a plain-text reason of 1–95 UTF-8 bytes with the same character rules as the action label. Success carries no reason. An omitted or unknown outcome or a malformed result cannot signal success or authorize a new attempt.

The server must validate lengths and count before sending because the C# bindings do not enforce nanopb options. String limits above exclude nanopb's terminating NUL. A notification whose action fields fail validation is invalid under the receipt rules in section 3. An undecodable frame is dropped under the same section's decode rules.

### Ordering and recovery

1. Action requests and results travel only after `paired`. The server checks that the authenticated device is entitled to act on the notification and that the action was offered. Provider credentials and targets come from server-side records. For an unknown or unauthorized target, return the same final failure so the response does not reveal whether the target exists. A request without valid correlation IDs is discarded. The notification receipt still confirms storage and can clear pending delivery independently of action availability.
2. Allow one execution in flight per notification. Scope request IDs to the authenticated device. A repeated request ID with the same notification and action joins the in-flight operation or returns the recorded result. Reusing a request ID for a different tuple is invalid. Reject a distinct attempt competing with an active one as retryable without queuing it.
3. The device waits up to 15 seconds from sending a request, measured on a monotonic clock. The receipt deadline and the confirmation window are independent. On timeout or connection loss, leave the running state and show that the result could not be confirmed. Going Back or losing the connection does not cancel accepted work. Ignore results that no longer match the active attempt.
4. Recovery after a lost result is user-initiated and replays the same request ID. A result marked retryable allows a new attempt with a new ID. Require the usual confirmation for each new attempt that needs it. No background retry runs an action.
5. The server records accepted attempts before the provider operation and retains enough state to recognize a replay while the action is available. An expired or unavailable action cannot be executed. After a restart or an ambiguous provider response, reconcile the provider's current state before repeating a write.

### Failure reasons

The result reason is user-facing copy from the integration. Use bounded messages for the failure cases in [[GitHub Integration]] §6, including a retryable reason for a transient connection failure when another attempt is safe. The server checks each result against these rules where it builds it, before it reaches the socket. Provider responses and exception text are unsuitable as display reasons.

## 6. Golden frames

Add these to `platform/packages/protocols/testdata/frames.txt` alongside #59's frames, checked by both the C# and nanopb tests:

| Frame | Kind | Expected result |
| --- | --- | --- |
| `notification` with ID, priority, source, title and time, no text | valid | Decodes |
| `notification` with every string at its limit | valid | Decodes; within the 1,270-byte limit |
| `notification` with no priority | valid | Decodes as `UNSPECIFIED`, which the device treats as `NORMAL` |
| `notification_receipt` for each of the three statuses | valid | Decodes |
| `notification_receipt` with an unknown status | valid | Decodes with the unknown value kept |
| `notification` with a 128-byte title | bad_length | Nanopb fails decoding; C# decodes it, so the server must never send it |
| `notification` with its last byte removed | truncated | Decode fails on both sides |
| `notification` with one Approve action, and with two actions with every string at its limit | valid | Decodes with the actions in order; within the 1,640-byte limit |
| `notification_action_request`, and one with every ID at its limit | valid | Decodes |
| `notification_action_result` for each of the three outcomes | valid | Decodes; failures carry their reason |
| `notification_action_result` with no outcome, and with an unknown outcome | valid | Decodes, but signals neither success nor a new attempt |
| `notification` with three actions, and with a 48-byte action label | bad_length | Nanopb fails decoding; the server must never send it |
| `notification_action_request` with a 33-byte request ID, and `notification_action_result` with a 96-byte reason | bad_length | Nanopb fails decoding |
| `notification_action_result` with its last byte removed | truncated | Decode fails on both sides |

Two of the frames, for reference:

| Frame | Hex |
| --- | --- |
| `notification`: ID `n-0001`, `NORMAL`, source `Mosaic`, title `Test notification`, no text, `occurred_at` 1793903400 (2026-11-05 18:30 UTC) | `222B0A066E2D3030303110011A064D6F73616963221154657374206E6F74696669636174696F6E30A896B3D706` |
| `notification_receipt`: `n-0001`, `STORED` | `120A0A066E2D303030311001` |

## 7. Issue status

| #102 done-when | Status |
| --- | --- |
| Schema covers delivery and receipt, with required fields and size limits | **Done.** Section 1 exactly, on `main`; field rules in section 3 |
| C and C# bindings regenerated | **Done.** Regenerated from clean directories with `pnpm generate-protos`; the **Generated code** CI job checks reproducibility |
| Golden-frame checks in CI | **Done.** The 9 #102 frames in section 6, in `testdata/frames.txt`, checked by the **.NET** and **Firmware host checks** jobs |
| Ordering, offline and never-confirms behavior documented | **Done.** This page |

## 8. Review

- [x] Firmware reviewer: @blakealmanza — receipt timing, duplicate handling and the drop-on-decode-failure rule, for #112.
- [x] Backend reviewer: Dylan / @lewisengr — timeouts, outcomes and server-side limits, for #106.
- [ ] Admin reviewer: @bridgerdavidson — whether the outcomes in section 4 fit #109's result states.

Decisions to confirm in review:

1. Receipts count as delivered once the notification is stored, not once the owner has seen it.
2. One notification in flight per device, with a 10-second receipt timeout.
3. A missing receipt doesn't close the connection.
4. The delivery path doesn't queue; resending is the producer's job and relies on `DUPLICATE`.
5. Two priorities, `NORMAL` and `HIGH`, where `HIGH` breaks through focus mode.
6. `source` is a free-text label rather than a fixed list, so a new integration needs no protocol change.
7. Notifications and receipts join protocol version 1 rather than a version 2, since no device has shipped.

## References

- Issues: [#102](https://github.com/mosaic-device/mosaic/issues/102), [#59](https://github.com/mosaic-device/mosaic/issues/59), [#106](https://github.com/mosaic-device/mosaic/issues/106), [#109](https://github.com/mosaic-device/mosaic/issues/109), [#112](https://github.com/mosaic-device/mosaic/issues/112), [#186](https://github.com/mosaic-device/mosaic/issues/186).
- Wiki: [[Device Connection Protocol]], [[GitHub Integration]], [[State Map]], [[Feedback Language]], [[Hardware Constraints]].
- Code: [`events.proto`](https://github.com/mosaic-device/mosaic/blob/main/platform/packages/protocols/events.proto).
