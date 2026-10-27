> **Draft for review — 2026-10-27.** Defines the flow for [#57](https://github.com/mosaic-device/mosaic/issues/57). Protocol details belong to [#59](https://github.com/mosaic-device/mosaic/issues/59); working pairing belongs to M3. Decisions below are proposed until the owners review them.

## 1. Starting point

Keep the implemented SoftAP provisioning flow unchanged: save Wi-Fi credentials and the full `wss://` URL, show saved status, reboot, then join Wi-Fi. Saved settings do not mean the server is reachable or the device is paired. Pairing starts when the existing provisioning state machine reports Wi-Fi online.

Use the entered URL, including its port and path. The proposed server route is `/ws/device`, so the owner normally enters `wss://<host>/ws/device`. Do not silently append or replace the saved path. A wrong address is corrected through the existing two-tap setup recovery.

No automatic server discovery is proposed for the MVP. Address entry already exists. Discovery alone does not establish trust, although a discovered hostname could work with valid TLS. Require certificate-chain and hostname validation, with no insecure fallback.

**Current implementation:** provisioning is board-verified (#54). The backend has SQLite and single-admin authentication, but no device transport, pairing records or claim endpoints. `DeviceConnect` exists in `events.proto`, outside its envelope, with no connection-result message. Use [[Admin API Contract]] and current code over older wiki architecture proposals.

## 2. Pair and reconnect

The device uses the same connection entry point for first pairing and later reconnects. Names in this diagram describe outcomes, not finalized protobuf messages.

```mermaid
sequenceDiagram
    participant D as Device
    participant S as Mosaic server
    participant A as Signed-in admin
    Note over D: Saved settings; Wi-Fi online
    D->>D: Create and persist a secret if absent for this URL
    D->>S: Open saved WSS URL; send DeviceConnect
    alt Credential is paired
        S-->>D: Paired; enter connected/home state
    else Credential needs an owner claim
        S-->>D: Pairing pending; code and remaining lifetime
        D->>D: Show code, server host and pairing instructions
        A->>S: Submit displayed code
        S->>S: Atomically bind credential to admin; consume code
        S-->>A: Claimed device and current online/offline status
        S-->>D: Paired, if still connected
        D->>D: Show success; enter connected/home state
    else Request or protocol rejected
        S-->>D: Rejected; actionable reason
        D->>D: Show connection/update error
    end
    Note over D,S: After reboot or network loss: reconnect with saved secret
```

Proposed code: eight random characters from the setup-code alphabet, displayed `XXXX-XXXX`, case-insensitive with an optional dash. Separate from the admin setup code; ten-minute lifetime; single use; unique among live codes. Preserve it through brief reconnects; replace it at expiry while connected. Display the server host alongside it.

Claim uses the existing admin session and write protections. Proposed route: `POST /api/devices/claim`. A valid code can be claimed while the device is offline: the admin sees **paired, offline**, and the device learns on reconnect. Commit ownership before success responses; a lost response does not undo the claim.

Normal reconnect verifies the saved credential without owner action. Network failures retain credentials and retry with bounded backoff; never automatically open setup. Cues must fit #56.

## 3. Failure and recovery outcomes

| Case                                       | Device                                                                    | Admin app                                                                  | Connection / server outcome                                                               |
| ------------------------------------------ | ------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Code expires                               | Replace code when connected; mark an offline code unavailable at expiry   | Explain that the code is no longer valid; ask for the current code         | Expired code cannot claim; issue a fresh code when connected                              |
| Invalid code                               | Keep waiting                                                              | Show a correctable code error                                              | No ownership or credential change                                                         |
| Duplicate or concurrent claim              | Stay paired after the winning claim                                       | Same-owner retry resolves to the same device; conflicting claim fails      | One atomic claim; never create duplicate ownership                                        |
| Wi-Fi or socket loss                       | Show reconnecting/offline; retain saved credential                        | Show offline when detected; distinguish paired from connected              | Retry after Wi-Fi returns; authenticate again; a pending claim remains valid until expiry |
| Server unavailable, bad URL or TLS failure | Show server connection error and recovery option                          | Show unavailable-server feedback if its request fails; no success inferred | Retry transient failures; never bypass TLS or erase pairing                               |
| Malformed request / unsupported version    | Show connection error / update required                                   | No claimed device inferred                                                 | Reject before granting device access; #59 defines reason and retry behavior               |
| Reboot or reflash preserving NVS           | Reconnect normally                                                        | Same device returns online                                                 | Existing credential remains valid                                                         |
| Setup recovery                             | Same URL retains pairing; changed URL requires a new credential and claim | Old server may retain an offline entry                                     | Recovery itself does not erase pairing or revoke the old server's credential              |
| Factory reset / flash erase                | Erase local network and pairing settings; provision and claim again       | Old record remains offline until explicitly removed or replaced            | Lost credential cannot authenticate; MAC alone cannot restore or replace ownership        |
| Admin removes device                       | Show unpaired when notified, or on next reconnect                         | Show removal                                                               | Revoke credential and close authenticated connections; fresh admin claim required         |

Factory-reset controls are separate future work; the existing two-tap recovery is not a factory reset. #88 currently covers feedback settings, not reset policy. Unknown or revoked credentials must never regain paired access merely by reconnecting.

## 4. Credentials and ownership

- **Wi-Fi credentials and server URL:** entered by the owner, already stored in `mosaic_net/settings`. They are not sent to the backend as pairing data.
- **Device credential:** device generates 32 cryptographically random bytes and persists them with the server URL before transmission, separately from provisioning. Storage failure blocks submission. The server stores only a SHA-256 hash; transmit only over verified TLS and never log the secret. Saving first avoids credential-delivery acknowledgement, but #59 still defines claim/connection acknowledgements.
- **Pairing code:** server-issued; pending state in server memory, display state in device RAM. Server restart invalidates codes; reconnect obtains a new one. Claimed credentials persist in SQLite. Bound and rate-limit pending connections and claims.
- **Admin session:** remains the existing server-issued browser cookie and hashed server record. It is never installed on the device; logout or session expiry does not revoke devices.
- **Replacement / revocation:** admin removal revokes credentials even while offline. Changed URL or local reset creates a new credential without revoking the old server record. Replacement requires explicit admin confirmation; a self-reported MAC is not proof of identity. No scheduled credential expiry is proposed. Loss or compromise requires removal and fresh claim; database loss requires re-claiming devices.

NVS encryption is not implemented. Hashing the server copy does not protect a secret extracted from device flash. Removal revokes its existing access; the owner must claim only the intended device during recovery.

## 5. Handoff and review

#59 defines exact envelope additions, required fields and bounds, secret encoding/hash representation, message ordering and acknowledgements, version/error handling, close behavior, heartbeat/retry timing, and C/C# golden-frame checks. Retain committed generated bindings and regenerate them from `@mosaic/protocols`.

Before implementation, extend [[Admin API Contract]] with claim/list/remove requests, responses, errors, retry semantics and limits. Add new error codes there first. M3 implements pairing; #56 owns controls, text, LEDs and sounds. QR handoff is optional follow-up.

- [ ] Firmware reviewer: @JaDiZa (issue #57 assignee; confirm firmware ownership) — connection/recovery states, storage and #56 alignment.
- [ ] Backend reviewer: Dylan / @lewisengr — credential verification, claim atomicity and revocation.
- [ ] Admin reviewer: Bridger / @bridgerdavidson — handoff, errors and retry behavior.

Review is still pending. This draft covers #57's flow, failure and credential requirements; owner sign-off is required before calling the issue done or unblocking #59.

## References

- [Issue #57](https://github.com/mosaic-device/mosaic/issues/57), [protocol #59](https://github.com/mosaic-device/mosaic/issues/59), [interaction model #56](https://github.com/mosaic-device/mosaic/issues/56), [provisioning verification #54](https://github.com/mosaic-device/mosaic/issues/54).
- [SoftAP ADR](https://github.com/mosaic-device/mosaic/blob/main/docs/adr/0001-softap-provisioning.md), [provisioning implementation](https://github.com/mosaic-device/mosaic/tree/main/firmware/main/features/provisioning), [protobuf schema](https://github.com/mosaic-device/mosaic/blob/main/platform/packages/protocols/events.proto).
- [Backend implementation](https://github.com/mosaic-device/mosaic/tree/main/platform/apps/backend), [[Admin API Contract]], [project board](https://github.com/orgs/mosaic-device/projects/1).
