> **Approved — 2026-11-06.** Defines the protocol for [#59](https://github.com/mosaic-device/mosaic/issues/59) on top of the [[Device Connection and Pairing Flow]] (#57). The firmware review approved it on #59, and the schema below merged to `main` in [PR #120](https://github.com/mosaic-device/mosaic/pull/120); see [section 9](#9-issue-status). Change it only through a reviewed PR that updates this page too.

This page says what the device and server send each other to connect, pair and reconnect. It does not repeat why the flow works that way or what the owner sees; those are in #57 and #56.

**Covered here:** connection, pairing outcomes, rejection, version handling and dead-connection detection.
**Not covered:** notification delivery and confirmation (#102, see [[Notification Delivery Protocol]]), admin HTTP routes and errors (#101), and integration payloads (M4).

## 1. Transport

- The device opens its saved `wss://` URL exactly as entered, normally `wss://<host>/ws/device`, after validating the certificate chain and hostname. There is no `ws://` or insecure fallback.
- Each WebSocket **binary** message holds exactly one protobuf envelope: `DeviceToBackendEnvelope` from the device, `BackendToDeviceEnvelope` from the server. Compression is off.
- **Frame limits are fixed numbers, part of protocol version 1.** They are deliberately larger than any message today, so a field added under section 7 still fits an older peer's buffer and gets skipped as unknown, instead of the frame being refused before it is read:

| Direction | Frame limit | Largest message today | Over the limit |
| --- | --- | --- | --- |
| Device → server | 512 bytes | 135 bytes (a full `notification_action_request`) | Server closes with `1009` |
| Server → device | 4,096 bytes | 1,640 bytes (a full `notification` with two actions) | Device closes and reconnects with backoff |

- Each side accepts any frame up to its limit and leaves field checks to the decoder: nanopb still rejects a known field over its `max_size`, and the server still checks each field against its nanopb limit.
- Each generated nanopb `_size` must stay at or under its frame limit, and both sides check this at build or test time. A schema change that would go over it needs a version bump (section 7). The limits never go down.

- The server ignores cookies on this route and rejects any upgrade that has an `Origin` header with `403`. The device sends none, and this stops a web page from using up pending pairing slots.
- **Handshake limit.** The server limits how many connections may be waiting for their handshake reply at once (`Devices:MaxHandshakes`, 64 by default). Past it, the upgrade gets HTTP `503` before the WebSocket opens. That is a failed upgrade under section 5: the device keeps its credential and retries with backoff. A connection's place is freed once it has `paired` or `pairing_pending`, or when it ends.
- **Upgrade credential (optional).** A device with a saved credential for this server URL may send it on the upgrade as `Mosaic-Device-Credential: <secret as 64 hex digits>`, over verified TLS only and never in the URL. If that secret is paired, the device has a seat of its own, one handshake at a time per credential, and gets in while anonymous clients fill the limit. An unknown or revoked secret waits with everyone else. When the header is present, `connect` must carry the same secret, or the server sends `rejected` with `MALFORMED_REQUEST` and closes with `1008`. A malformed or repeated header gets `400`. A device without a saved credential sends no header and pairs as before.

## 2. Schema

`platform/packages/protocols/events.proto` holds only these messages. They replace the messages copied from the proof of concept, which were never validated. `buf lint` passes and `buf generate` produces both bindings.

```proto
message DeviceToBackendEnvelope {
  oneof payload {
    DeviceConnect connect = 1;
  }
}

message BackendToDeviceEnvelope {
  oneof payload {
    PairingPending pairing_pending = 1;
    DevicePaired paired = 2;
    ConnectionRejected rejected = 3;
  }
}

message DeviceConnect {
  uint32 protocol_version = 1;
  bytes auth_secret = 2 [(nanopb).max_size = 32, (nanopb).fixed_length = true];
}

message PairingPending {
  string code = 1 [(nanopb).max_size = 9];
  uint32 expires_in_seconds = 2;
}

message DevicePaired {}

enum ConnectionRejectReason {
  CONNECTION_REJECT_REASON_UNSPECIFIED = 0;
  CONNECTION_REJECT_REASON_MALFORMED_REQUEST = 1;
  CONNECTION_REJECT_REASON_UNSUPPORTED_VERSION = 2;
  CONNECTION_REJECT_REASON_CREDENTIAL_REVOKED = 3;
  CONNECTION_REJECT_REASON_SERVER_BUSY = 4;
}

message ConnectionRejected {
  ConnectionRejectReason reason = 1;
}
```

There is no request ID. Each connection has one request and one reply, so nothing needs correlating. There is no MAC address either: it was self-reported, never identity, and nothing displayed it.

## 3. Message ordering

```mermaid
sequenceDiagram
    participant D as Device
    participant S as Server
    D->>S: TLS and WebSocket upgrade
    D->>S: connect
    alt Credential is paired
        S-->>D: paired
        Note over D,S: Application frames allowed
    else Credential is unknown
        S-->>D: pairing_pending (code, seconds left)
        opt Code expires while connected
            S-->>D: pairing_pending (new code)
        end
        Note over S: Admin claims the code, ownership committed
        S-->>D: paired
        Note over D,S: Application frames allowed
    else Rejected
        S-->>D: rejected (reason)
        S-->>D: Close
    end
```

1. `connect` is the device's first frame on every connection, for first pairing and every reconnect. The server closes with `1008` if it doesn't arrive within 10 seconds.
2. The device sends nothing else until it gets a reply. No reply within 10 seconds counts as a failed attempt.
3. The server replies to `connect` with exactly one of `paired`, `pairing_pending` or `rejected`.
4. Application frames need `paired` first, in both directions. **Until the handshake completes, any frame that isn't the expected one is a protocol error, not an unknown payload.** That includes an empty envelope and one whose payload this side doesn't know, because both decode with no payload selected and can't be told apart.
   - **Server:** the first frame must be `connect`. Any other first frame, any frame before `paired` (including a second `connect`), and an empty or unknown payload all get `rejected` with `MALFORMED_REQUEST`, then close with `1008`. This is safe for future versions because `connect` never changes (section 7).
   - **Device:** until it has a reply, it drops any frame other than `paired`, `pairing_pending` or `rejected`, and its 10-second reply deadline keeps running. While pending, it drops anything except `pairing_pending`, `paired` or `rejected`. It never answers a dropped frame.
5. The server sends `paired` to a waiting device only after ownership is committed. If the device has gone, the claim stands and it learns on reconnect.
6. If the device reconnects with an unclaimed credential before the code expires, it gets the **same code** and the time left. After a server restart or expiry it gets a new code.
7. If the admin removes a connected device, the server sends `rejected` with `CREDENTIAL_REVOKED`, then closes.
8. If a credential connects while it already has a connection, the newer one wins and the server closes the older one. That older socket is usually already dead.

**No separate acknowledgements.** The device doesn't confirm `paired` or `pairing_pending`. Every reconnect re-sends `connect`, and the reply is always the current truth, so a frame lost with its connection is recovered on the next connect. Claim success depends on the saved ownership row, not on reaching the device.

## 4. Required fields

Proto3 has no required fields, so these rules are enforced by the receiver. An absent field reads as its zero value. A violation in `connect` gets `MALFORMED_REQUEST`.

| Field | Rule |
| --- | --- |
| `connect.protocol_version` | `1`. Zero is treated as unsupported. |
| `connect.auth_secret` | Exactly 32 bytes. Nanopb rejects any other length; C# doesn't, so the server checks it. |
| `pairing_pending.code` | 8 characters from the setup-code alphabet, uppercase, **no dash**. The device adds the dash when it displays `XXXX-XXXX`. |
| `pairing_pending.expires_in_seconds` | 1–600, counted from when the frame is sent. The device counts down on its monotonic clock because its wall clock may not be synced yet. |
| `rejected.reason` | Not `UNSPECIFIED`. A device that gets `UNSPECIFIED` or a value it doesn't know treats it as `SERVER_BUSY`. |

Nanopb `max_size` on a string includes the terminating NUL, so `code` holds at most 8 characters. The C# bindings enforce no limits, so **the server must check the frame size and these lengths itself**.

## 5. Rejections and closing

| Reason | When | Device behavior | Then |
| --- | --- | --- | --- |
| `UNSUPPORTED_VERSION` | Version is 0 or not supported | Show "update required", keep credential | Stop retrying until reboot |
| `MALFORMED_REQUEST` | Bad fields or wrong order | Show connection error, keep credential | Retry with backoff |
| `CREDENTIAL_REVOKED` | Credential was removed by the admin | Delete credential and paired state, create and save a new secret, show unpaired | Reconnect straight away, without backoff |
| `SERVER_BUSY` | Pending limit reached, or a temporary server failure | Show connection error, keep credential | Retry with backoff |

The server checks version first, then fields, then the credential. A revoked credential never gets a code; an unknown one does. An unknown credential is not a rejection, which is also why a paired device whose server lost its database ends up back at pairing.

The protobuf reason decides what the device does. WebSocket close codes are only for logs:

| Close code | Used for |
| --- | --- |
| `1000` | After `CREDENTIAL_REVOKED`, or a connection replaced by a newer one |
| `1001` | Server shutting down |
| `1003` | A text frame was received |
| `1008` | After any other rejection, or no `connect` in time |
| `1009` | Frame over the size limit |
| `1011` | Unexpected server error |

A close with no `rejected` frame, a TLS failure and a failed upgrade all count as network failures. They keep the credential and retry with backoff. They never open setup.

## 6. Liveness and retry

**Dead connections use WebSocket ping/pong, not a protobuf heartbeat.** Both sides already support it and it needs no schema change. This replaces the proposed *Heartbeat* message on [[Backend Architecture & Webhooks]].

| Setting | Value | Applies to |
| --- | --- | --- |
| Ping interval | 15 s | Both sides, independently |
| Pong timeout | 15 s | Both sides; a dead connection is noticed within about 30 s |
| Reconnect backoff | 1 s doubling to a 60 s cap, ±25% jitter | Device |
| Backoff reset | After `paired` or `pairing_pending` is received | Device |
| Show **Offline** | After 5 failed attempts in a row, usually under a minute; keeps retrying | Device, for the [[State Map]] Connection track |

Pings run on pending connections too, so the server can free a pending slot. All of these values still need checking on the board and through Tailscale Funnel.

Implementation notes:

- **Server:** `WebSocketAcceptContext` has `KeepAliveInterval` and `KeepAliveTimeout`. Confirmed on .NET 10.
- **Firmware:** `esp_websocket_client` isn't a dependency yet, so #110 adds it. Size its receive buffer to the 4,096-byte frame limit, check at compile time that `BackendToDeviceEnvelope_size` fits in it, and check that a frame always reaches the decoder whole.

## 7. Version behavior

- `protocol_version` is the version on the wire. It is **1**. The protobuf package name, `mosaic.device.v1`, isn't sent and doesn't change the wire format.
- **No version bump** for adding a field or a new `oneof` case. Both sides must tolerate them: unknown fields are skipped, and **after `paired`** an envelope with an unknown or empty payload is ignored and the connection stays up. Before `paired`, section 3 item 4 applies instead.
- **Bump the version** when a field changes meaning, a required field is added, the ordering in section 3 changes, or a message could outgrow its frame limit (section 1).
- The server keeps a list of supported versions. For the MVP that is `{1}`. Dropping a version gives older devices "update required".
- **Never change:** `connect` (field 1), `DeviceConnect.protocol_version`, `rejected` (field 3) and `ConnectionRejected.reason`. A future server needs these to tell an old device to update.
- From this schema on, keep existing field numbers and Nanopb limits, as the [protocols README](https://github.com/mosaic-device/mosaic/blob/main/platform/packages/protocols/README.md) already says. Reserve the number of any removed field.

## 8. Security-sensitive values

| Value | Where it lives | Rule |
| --- | --- | --- |
| Device secret | Device: persisted with the server URL, separate from provisioning settings. In transit: `auth_secret`, and optionally the `Mosaic-Device-Credential` upgrade header (section 1), verified TLS only. | 32 random bytes from a CSPRNG, saved before first send and sent as-is. Never put it in the URL or log the upgrade header. |
| Secret hash | Server: SQLite | SHA-256 of the 32 bytes. Used for lookup. No plain copy is stored. |
| Pairing code | Server memory; device RAM and screen | Anyone holding a live code can claim the device. Single use, ten minutes, rate-limited at claim. About 40 bits of randomness, so the rate limit is what protects it. Keep it out of logs. |
| Wi-Fi credentials | Device only | Never sent to the server. |

**Never log a device frame or envelope.** The generated C# `ToString()` includes `auth_secret`; this was confirmed against the proposed bindings. Log the message type and reject reason instead. The same applies to hex dumps in firmware debug output.

## 9. Issue status

#59 closed when PR #120 merged on 2026-11-06.

| #59 done-when | Status |
| --- | --- |
| Schema defines the outcomes | **Done.** Section 2 exactly, on `main`; `buf lint` passes. |
| C and C# bindings regenerated | **Done.** Regenerated from clean directories with `pnpm generate-protos`; the **Generated code** CI job checks reproducibility. |
| Cross-language golden frames in CI | **Done.** 14 frames in `platform/packages/protocols/testdata/frames.txt`, checked by the **.NET** and **Firmware host checks** jobs. |
| Protocol document | **Done.** This page, approved in the firmware review. |

### Golden-frame plan

1. Add `platform/packages/protocols/testdata/frames.txt`, a reviewable text file with one frame per line: direction, name and hex. It holds test values only.
2. Add a C# test in `platform/tests/Mosaic.Server.Tests`, which the **.NET** job already runs.
3. Add a nanopb host test under `firmware/components/device_protos/tests` and run it from **Firmware host checks**. Update `docs/ci.md`.
4. For each valid frame, both sides decode it, check the expected fields, re-encode it and compare the bytes.

| Frame | Expected result |
| --- | --- |
| `connect` valid | Decodes |
| `paired` | Decodes, empty payload still selected |
| `pairing_pending` | Decodes |
| `rejected` for each of the four reasons | Decodes |
| Unknown payload case | Decodes with no payload |
| Truncated frame | Decode fails on both sides |
| Secret not 32 bytes, or code over its limit | Nanopb fails decoding. C# decodes it, so the server must reject it against the field's nanopb limit (#103) |

Three of the frames. Both the C# and nanopb bindings decode them and re-encode the same bytes:

| Frame | Hex |
| --- | --- |
| `paired` | `1200` |
| `rejected`, `CREDENTIAL_REVOKED` | `1A020803` |
| `pairing_pending`, `K7QF2M9X`, 600 s | `0A0D0A084B375146324D395810D804` |

Separately, `buf.yaml` has a `breaking` rule set, but CI runs only `buf lint`. Adding `buf breaking` would enforce section 7. It would flag this schema's removals against `main`, so add it once the schema has merged.

## 10. Review

- [x] Firmware reviewer: @JaDiZa — ordering, rejection behavior, timing and buffer limits. Approved on #59, 2026-11-06; the fixed frame limits in section 1 answer the buffer question raised there.
- [ ] Backend reviewer: Dylan / @lewisengr — validation, connection replacement, keep-alive and secret handling.

Decisions to confirm in review:

1. Ping/pong rather than a protobuf heartbeat (section 6).
2. No device acknowledgement of `paired` (section 3).
3. A revoked device creates a new secret and asks for a code straight away, as #111 requires. The server must keep the revoked hash so the old secret can't return.
4. `UNSUPPORTED_VERSION` stops retrying until reboot, because the [[Input Contract]] gives that screen no controls.
5. `SERVER_BUSY` is added beyond the #57 outcomes, because #103 limits pending connections and that limit can only apply after the upgrade.
6. Fixed frame limits with headroom (512 bytes up, 4,096 down) rather than the generated sizes, so adding a field never makes an older peer refuse the frame (section 1).
7. **Added for [#133](https://github.com/mosaic-device/mosaic/issues/133), firmware review pending on [#163](https://github.com/mosaic-device/mosaic/issues/163):** the handshake limit and the optional upgrade credential (section 1). The header carries the same secret as `connect`, so it exposes nothing new over verified TLS. A challenge or signed proof would need a round trip before the upgrade. The server implements it; the firmware sends it under #163.

## References

- Issues: [#59](https://github.com/mosaic-device/mosaic/issues/59), [#57](https://github.com/mosaic-device/mosaic/issues/57), [#102](https://github.com/mosaic-device/mosaic/issues/102), [#103](https://github.com/mosaic-device/mosaic/issues/103), [#110](https://github.com/mosaic-device/mosaic/issues/110), [#111](https://github.com/mosaic-device/mosaic/issues/111).
- Wiki: [[Device Connection and Pairing Flow]], [[Admin API Contract]], [[State Map]], [[Input Contract]].
- Code: [`events.proto`](https://github.com/mosaic-device/mosaic/blob/main/platform/packages/protocols/events.proto), [protocols README](https://github.com/mosaic-device/mosaic/blob/main/platform/packages/protocols/README.md), [CI guide](https://github.com/mosaic-device/mosaic/blob/main/docs/ci.md).
