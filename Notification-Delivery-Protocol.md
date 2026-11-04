> **Draft for review — 2026-11-04.** Defines notification delivery for [#102](https://github.com/mosaic-device/mosaic/issues/102). It extends the [[Device Connection Protocol]] (#59, [PR #120](https://github.com/mosaic-device/mosaic/pull/120)), whose transport, ordering, close codes and version rules all still apply. Everything here is proposed until the firmware and backend owners review it. The schema below has not been committed yet.

This page says how the server sends a notification to a connected device and learns that it arrived. The mock notification in M3 (#106, #109, #112) and GitHub notifications in M4 use the same path.

**Covered here:** the notification frame's field rules, the device's receipt, ordering, and what happens when the device is offline or never confirms.
**Not covered:** where notifications come from or how they are stored and resent (M4's notification service), the action messages (`IntegrationActionTrigger` and `IntegrationActionResult`, M4), and how the device shows a notification (#56, #112).

## 1. Schema changes

Additions to `platform/packages/protocols/events.proto`. `AiSummaryNotification` and the server's `notification` payload (field 2) already exist and don't change.

```proto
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

// DeviceToBackendEnvelope.payload
NotificationReceipt notification_receipt = 6;
```

Frame size limits stay as they are: 328 bytes device → server, 1,326 bytes server → device. A receipt frame is at most 135 bytes, even with a full `request_id`. The largest legal notification, with every field and all four actions full, is 1,261 bytes with an empty `request_id` (nanopb's `AiSummaryNotification_size` of 1,258 plus 3 bytes of framing), within the server limit.

**No version bump.** No device has shipped protocol 1 yet, so receipts become part of version 1. From the first release, a device that never sends receipts will look as if it never answers (section 4).

## 2. Ordering

```mermaid
sequenceDiagram
    participant D as Device
    participant S as Server
    Note over D,S: After paired (Device Connection Protocol, section 3)
    S-->>D: notification (notification_id)
    D->>D: Validate, store, then show and chime
    D->>S: notification_receipt (same notification_id, status)
    Note over S: Next notification for this device, if any
```

1. The server sends notifications only after `paired`. A device that receives one earlier drops it, as section 3 of the protocol already says.
2. **The device confirms on receipt, not on view.** It sends `notification_receipt` as soon as it has decoded the notification and stored it in its list, before showing it or playing the chime. A receipt never waits for the owner.
3. **One receipt per notification, in arrival order.** The device must accept a notification at any time after `paired`, even straight after another one.
4. **One at a time.** The server keeps at most one unconfirmed notification per device. It sends the next only after a receipt or a timeout (section 4). It may later allow more in flight without changing the device, because rule 3 already requires the device to handle back-to-back notifications.
5. `request_id` is empty in both directions. `notification_id` links a receipt to its notification.
6. The server ignores a receipt whose `notification_id` it isn't waiting for, such as a late one that arrives after the timeout. The connection stays up.

## 3. Field rules

The C# bindings enforce no nanopb limits, so **the server must check every limit before sending**. The device checks them again. Nanopb `max_size` counts **UTF-8 bytes including the terminating NUL**, not characters.

| Field | Rule |
| --- | --- |
| `notification_id` | 1–63 printable ASCII characters, chosen by the server and unique per device. A notification resent to the same device keeps its ID. |
| `title` | 1–63 bytes of UTF-8. The server truncates longer text at a character boundary and ends it with `…`. |
| `summary_text` | 0–511 bytes of UTF-8, truncated the same way. |
| `priority` | `NORMAL` or `HIGH`. The device treats `UNSPECIFIED` or an unknown value as `NORMAL`. |
| `actions` | 0–4. The M3 mock notification has none; the action fields are defined with M4. |
| Receipt `notification_id` | The notification's ID, copied exactly. |
| Receipt `status` | Never `UNSPECIFIED`. The server treats `UNSPECIFIED` or an unknown value as `STORED`, since the notification evidently arrived. |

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
| No receipt within **10 seconds** | **No answer** | Stays up. Pings decide whether the link is alive (protocol section 6) |
| Connection lost while waiting | **No answer** | Already gone |

- **The server does not close a connection just because a receipt is missing.** A device that answers pings but not notifications has a firmware bug, and closing would only cause a reconnect loop.
- **The delivery path itself never queues or retries.** It reports one of the outcomes above and stops. #106's test notification reports that outcome directly, so the admin sees delivered, offline or no answer.
- **Resending belongs to the producer.** M4's notification service keeps unconfirmed notifications and sends them again after the device's next `paired`, oldest first, with the same IDs. `DUPLICATE` makes that safe when the first copy did arrive.

## 5. Golden frames

Add these to `platform/packages/protocols/testdata/frames.txt` alongside #59's frames, checked by both the C# and nanopb tests:

| Frame | Kind | Expected result |
| --- | --- | --- |
| `notification`, title and ID only | valid | Decodes; default priority, no summary or actions |
| `notification`, every field and four actions at their limits | valid | Decodes; 1,261 bytes |
| `notification_receipt` for each of the three statuses | valid | Decodes |
| `notification_receipt` with an unknown status | valid | Decodes with the unknown value kept |
| `notification` with a 64-byte title, or five actions | over_limit | Nanopb fails decoding; C# decodes it, so the server must never send it |
| `notification` with its last byte removed | truncated | Decode fails on both sides |

Two of the frames, for reference:

| Frame | Hex |
| --- | --- |
| `notification`: ID `n-0001`, title `Test notification`, priority `NORMAL` | `121D0A1154657374206E6F74696669636174696F6E180122066E2D30303031` |
| `notification_receipt`: `n-0001`, `STORED` | `320A0A066E2D303030311001` |

## 6. Issue status

| #102 done-when | Status |
| --- | --- |
| Schema covers delivery and receipt, with required fields and size limits | **Proposed** in sections 1 and 3 |
| C and C# bindings regenerated | **Not done.** Waits for #120 to merge, since both change `events.proto` |
| Golden-frame checks in CI | **Not done.** Section 5 lists the frames |
| Ordering, offline and never-confirms behavior documented | **This page,** pending review |

## 7. Review

- [ ] Firmware reviewer: @blakealmanza — receipt timing, duplicate handling and the drop-on-decode-failure rule, for #112.
- [ ] Backend reviewer: Dylan / @lewisengr — timeouts, outcomes and server-side limits, for #106.
- [ ] Admin reviewer: @bridgerdavidson — whether the outcomes in section 4 fit #109's result states.

Decisions to confirm in review:

1. Receipts count as delivered once the notification is stored, not once the owner has seen it.
2. One notification in flight per device, with a 10-second receipt timeout.
3. A missing receipt doesn't close the connection.
4. The delivery path doesn't queue; resending is the producer's job and relies on `DUPLICATE`.
5. Receipts join protocol version 1 rather than a version 2, since no device has shipped.

## References

- Issues: [#102](https://github.com/mosaic-device/mosaic/issues/102), [#59](https://github.com/mosaic-device/mosaic/issues/59), [#106](https://github.com/mosaic-device/mosaic/issues/106), [#109](https://github.com/mosaic-device/mosaic/issues/109), [#112](https://github.com/mosaic-device/mosaic/issues/112).
- Wiki: [[Device Connection Protocol]], [[Backend Architecture & Webhooks]], [[State Map]], [[Feedback Language]].
- Code: [`events.proto`](https://github.com/mosaic-device/mosaic/blob/main/platform/packages/protocols/events.proto).
