## 1. API access

**Same origin, always. No CORS.**

| Environment | Browser loads the admin app from | API calls go to | How |
| --- | --- | --- | --- |
| Dev | `http://localhost:5173` (Vite) | `/api/...` (relative) | The Vite proxy forwards `/api` and `/ws` to `localhost:5000` (`vite.config.ts`) |
| Prod / demo | `https://<tunnel-host>/` (served by Mosaic.Server from `wwwroot/`) | `/api/...` (relative) | Same server, same origin |

- The admin app **only uses relative URLs** (`/api/auth/login`). There is no base URL setting.
- Browser credentials: `fetch` uses the default `credentials: 'same-origin'`, so the session cookie is sent automatically.
- The server **never enables CORS**. The browser only ever sees one origin, so cross-origin access isn't needed, and leaving it off blocks other sites from calling the API.

---

## 2. Endpoints

All JSON is **camelCase**. All request bodies are `application/json`.

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/setup` | public | First-run detection: does an admin exist yet? |
| `POST` | `/api/setup` | public, needs setup code | Create the one admin and log them in |
| `POST` | `/api/auth/login` | public | Log in and set the session cookie |
| `POST` | `/api/auth/logout` | any | End the session; always succeeds |
| `GET` | `/api/auth/session` | **session** | Current admin and session expiry |
| `POST` | `/api/devices/claim` | **session** | Pair the device showing a code (section 5) |
| `GET` | `/api/devices` | **session** | Paired devices and whether each is connected (section 5) |
| `DELETE` | `/api/devices/{id}` | **session** | Remove a device so its credential stops working (section 5) |
| `POST` | `/api/devices/{id}/test-notification` | **session** | Send a test notification and report whether it arrived (section 5) |

### Field rules

| Field | Rule |
| --- | --- |
| `username` | Required. 3 to 32 characters: letters, digits, `.`, `_`, `-`. Case-insensitive: `Bridger` and `bridger` are the same admin. Stored and returned as entered at setup |
| `password` | Required. 12 to 128 characters. No composition rules |
| `setupCode` | Required on `POST /api/setup`. Case-insensitive; the dash is optional |

A broken rule returns `400 validation_failed` with a message under that field in `errors` (section 3).

### `GET /api/setup`

```http
200 OK
{ "setupRequired": true }
```

### `POST /api/setup`

```json
{ "username": "bridger", "password": "mosaic-desk-2026", "setupCode": "K7QF-2M9X" }
```

| Result | Status | Body |
| --- | --- | --- |
| Admin created and logged in | `201` | `{ "admin": { "username": "bridger" } }` + `Set-Cookie` |
| Invalid fields | `400` | `validation_failed` |
| Wrong setup code | `403` | `invalid_setup_code` |
| An admin already exists | `409` | `setup_already_completed` |

Setup logs the owner straight in, so there's no second login step. Once an admin exists, this endpoint returns `409` for every request, with or without a code.

**Order of checks.** The first failing check decides the response:

1. Origin (section 4): `403 forbidden_origin`.
2. Attempts per client (section 4): `429 too_many_requests`.
3. Content type: `415`.
4. An admin already exists: `409 setup_already_completed`. The body is not read.
5. Body over 4 KB: `413` (section 3).
6. Field rules, all fields at once, including a missing `setupCode`: `400 validation_failed`.
7. Setup code: `403 invalid_setup_code` for any code that is present but wrong.
8. All password-check slots busy (section 4): `429 too_many_requests`.
9. Create the admin: `201`. If a concurrent request created the admin first, `409 setup_already_completed`.

`POST /api/auth/login` follows the same pattern: Origin, attempts, content type, then `409 setup_required` before the body is read, then `413`, `400`, the password-check slot, and `401` or `200`.

Validation comes before the code so the owner sees every field problem in one attempt. The field rules are public, so a `400` reveals nothing; only the code is secret.

**Where the setup code comes from:** when the server starts and no admin exists, it generates a one-time 8-character code (no look-alike characters such as `0`/`O` or `1`/`I`) and writes it to the console and log: `No admin account exists. Setup code: K7QF-2M9X`. If `MOSAIC_SETUP_CODE` is set in the environment (`.env` for Docker), the server uses that value instead. The code lives only in memory, changes on every restart until setup is done, and stops working once an admin exists. It exists because the server is reachable on a public tunnel before anyone owns it: whoever can read the server's console is the owner.

### `POST /api/auth/login`

```json
{ "username": "bridger", "password": "mosaic-desk-2026" }
```

| Result | Status | Body |
| --- | --- | --- |
| Success | `200` | `{ "admin": { "username": "bridger" } }` + `Set-Cookie` |
| Missing or empty fields | `400` | `validation_failed` |
| Wrong username **or** password | `401` | `invalid_credentials` (never says which) |
| No admin exists yet | `409` | `setup_required` |

### `POST /api/auth/logout`

No body. Always `204 No Content`, with or without a valid session, and always clears the cookie (section 4). It's a `POST`, never a `GET`, so a link or image tag can't log anyone out.

### `GET /api/auth/session`

```http
200 OK
{ "admin": { "username": "bridger" }, "expiresAt": "2026-10-26T18:00:00Z" }
```

`401 unauthenticated` when the cookie is missing, malformed, expired, or logged out. Every other protected endpoint added later returns the same `401` for the same cases.

---

## 3. Error format

Every error response is **RFC 9457 Problem Details** with `Content-Type: application/problem+json`, plus one extra field, `code`. The one exception is `415` below.

```json
{
  "status": 401,
  "code": "invalid_credentials",
  "title": "Incorrect username or password.",
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
}
```

Validation failures add `errors`, keyed by field name:

```json
{
  "status": 400,
  "code": "validation_failed",
  "title": "Some fields need attention.",
  "errors": { "password": ["Must be at least 12 characters."] }
}
```

| Field | Meaning |
| --- | --- |
| `status` | The HTTP status, repeated |
| `code` | Machine-readable reason. **The admin app branches on this**, never on `title` or `status` alone |
| `title` | One sentence, safe to show the user as-is |
| `errors` | `validation_failed` only: field name to messages |
| `traceId` | Matches the server log entry for this request |

ASP.NET may also include a `type` link; clients ignore it.

**Codes:**

| `code` | Status | When |
| --- | --- | --- |
| `validation_failed` | 400 | Missing or invalid fields |
| `invalid_credentials` | 401 | Login rejected |
| `unauthenticated` | 401 | No valid session on a protected endpoint (missing, malformed, expired, or logged out) |
| `invalid_setup_code` | 403 | Setup code wrong |
| `forbidden_origin` | 403 | Failed the Origin check (section 4) |
| `invalid_pairing_code` | 404 | No pairing code matches (section 5) |
| `device_not_found` | 404 | No paired device has that ID (section 5) |
| `setup_already_completed` | 409 | Setup called when an admin exists |
| `setup_required` | 409 | Login called before setup |
| `pairing_code_used` | 409 | The code paired a device that has since been removed (section 5) |
| `pairing_code_expired` | 410 | The code expired or was replaced by a newer one (section 5) |
| `too_many_requests` | 429 | A rate limit was reached; wait for `Retry-After` (sections 4 and 5) |
| `internal_error` | 500 | Anything unexpected |

**`415 Unsupported Media Type`:** a request body that isn't `application/json`, or JSON in a charset the server can't decode, gets ASP.NET's default `415` with an empty body and no `code`. The admin app always sends JSON, so it never needs to handle this.

**`413 Payload Too Large`:** a setup, login or device claim body over 4 KB gets an empty `413` with no `code`. Real requests are well under 1 KB, so the admin app never needs to handle this. A body that hasn't fully arrived within 10 seconds (`Auth:RateLimits:BodyReadTimeoutSeconds`) gets no response; the server closes the connection.

**`404` with no body:** an `/api` path that doesn't exist gets an empty `404` with no `code`. So does a device path whose `{id}` isn't a whole number (section 5). The device endpoints' `404`s for a well-formed code or `id` (`invalid_pairing_code`, `device_not_found`) always have a Problem Details body, so the admin app can tell them apart.

**Nothing sensitive in errors:** `500` responses contain only `internal_error`, `"Something went wrong."` and the `traceId`. No stack traces or exception messages outside Development. `invalid_credentials` never reveals whether the username exists.

A new error case means adding its code to this table first.

---

## 4. Sessions

**Mechanism: an opaque session token, checked on the server.** The cookie holds a random 32-byte value that means nothing on its own. The server looks it up on every protected request and stores only its hash.

Why not the alternatives: ASP.NET's built-in cookie authentication and Session middleware are listed as **not supported** under Native AOT (Microsoft's ASP.NET Core 10 compatibility table), and a JWT can't be ended by logout without a server-side revocation lookup, which #71 requires.

| Rule | Value |
| --- | --- |
| Idle expiry | 7 days without use ends the session |
| Absolute expiry | 30 days after login, regardless of use |
| Renewal | At most once a day, an authenticated request extends the idle expiry and reissues the cookie with the new `Max-Age` |
| Logout | The server deletes the session, then sends `Set-Cookie: mosaic_session=; Path=/; Max-Age=0` |
| After expiry or logout | The token is rejected with `401 unauthenticated` everywhere |

### Cookie

```
Set-Cookie: mosaic_session=<token>; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=604800
```

| Attribute | Why |
| --- | --- |
| `HttpOnly` | JavaScript can't read it, so injected scripts can't steal it |
| `Secure` | Only sent over HTTPS. **Set from configuration, not from the request scheme**, because Tailscale Funnel ends HTTPS and forwards plain HTTP to the server. Off in Development (`http://localhost`) |
| `SameSite=Strict` | Never attached to requests started by another site. A link to the admin app from elsewhere opens logged out until refresh |
| `Path=/` | The admin app and API share the origin |

### CSRF

Three layers, all required:

1. **`SameSite=Strict`** on the session cookie.
2. **JSON only:** every state-changing endpoint that takes a body rejects requests whose `Content-Type` isn't `application/json` with `415` (section 3). Plain HTML forms on other sites can't send it, and anything that could would need CORS, which is never enabled.
3. **Origin check** on `POST`, `PUT`, `PATCH` and `DELETE`: the `Origin` header must exactly match the server's configured public origin, otherwise `403 forbidden_origin`. A missing `Origin` header also fails.
   - The public origin comes from configuration (`Auth:PublicOrigin`, e.g. `https://<tunnel-host>`), never from the request. Tailscale Funnel forwards plain HTTP, so the request alone would wrongly suggest `http://`.
   - In Development the public origin is `http://localhost:5000`, and `http://localhost:5173` is also allowed, because the Vite proxy (`changeOrigin: true`) rewrites `Host` while the browser still sends Vite's origin.
   - Scripts and `curl` must send a matching `Origin` header.

No antiforgery tokens are needed on top of these.

### Rate limits

`POST /api/setup` and `POST /api/auth/login` each run a deliberately slow password hash, so two limits protect them. Either one returns `429 too_many_requests` with a `Retry-After` header (whole seconds), and the admin app should wait at least that long before letting the user retry.

| Limit | Default | Setting |
| --- | --- | --- |
| Attempts per client, setup and login combined | 10 per minute | `Auth:RateLimits:AttemptsPerMinute` |
| Password checks running at once, all clients | Half the CPU count, at least 1 | `Auth:RateLimits:ConcurrentPasswordChecks` |
| Attempts waiting for a check slot | 16 | `Auth:RateLimits:QueuedPasswordChecks` |

A password-check slot is taken only after the request body has been read, so a slow upload never holds one. Requests rejected by the Origin check don't count. `GET /api/setup` and `POST /api/auth/logout` aren't limited. Device claims have their own attempt limit, and a test notification waits for the previous one to finish (section 5).

**Behind Tailscale Funnel**, every request arrives from the proxy, so the server needs the proxy's address in `ForwardedHeaders:KnownProxies` (environment variable `ForwardedHeaders__KnownProxies__0`) to tell clients apart. It then takes the client address from `X-Forwarded-For`, which Funnel sets to the real client and overwrites if the client sent one, but only on requests from a listed proxy. Use `127.0.0.1` when the server runs on the same machine as `tailscaled`, or Docker's bridge gateway (usually `172.17.0.1`) when it runs in a container. Without it, the per-client limit is one limit shared by every client. Nothing is trusted by default, so a directly exposed server ignores `X-Forwarded-For`. The admin app needs no changes.

### Transport

HTTPS end to end from the browser's point of view: Tailscale Funnel provides the public HTTPS certificate for the demo and staging host. Plain HTTP is only used on `localhost` in Development.

---

## 5. Devices

> **Approved, 2026-11-06.** Added for [#101](https://github.com/mosaic-device/mosaic/issues/101). Written by the admin owner (Bridger) and reviewed by the backend owner (Dylan).

The owner pairs a Mosaic by typing the code it shows, as the [[Device Connection and Pairing Flow]] describes. What the device and server send each other is in the [[Device Connection Protocol]] and the [[Notification Delivery Protocol]]; this section covers only what the admin app calls.

- Every device endpoint needs a session. Without one it returns `401 unauthenticated`, like `GET /api/auth/session`.
- `POST` and `DELETE` go through the Origin check (section 4). Only the claim has a body, so only the claim checks `Content-Type`.
- Logout and session expiry never affect devices. The admin session is never sent to a device.

### Device

```json
{ "id": 3, "pairedAt": "2026-11-06T18:30:00Z", "connected": true }
```

| Field | Meaning |
| --- | --- |
| `id` | A number the server assigns when the device is paired. Never reused, because removed devices are kept as revoked. A removed device that is paired again gets a new `id`, because it pairs with a new secret |
| `pairedAt` | When it was paired. UTC, whole seconds |
| `connected` | `true` when the device has an open, authenticated connection right now |

**Paired and connected are separate.** Every device the API returns is paired: the admin owns it and its credential works. `connected` says whether it's online right now.

- A device claimed while offline is paired with `connected: false`. It learns it was paired when it reconnects.
- A connection that drops without closing still reads `true` for up to about 30 seconds, until the ping timeout notices ([[Device Connection Protocol]] section 6).
- Removed devices are never returned.
- Nothing is pushed to the admin app. It calls `GET /api/devices` again to refresh `connected`.

Devices have no name yet. One can be added later as a new field without breaking clients.

### `POST /api/devices/claim`

```json
{ "code": "K7QF-2M9X" }
```

```http
200 OK
{ "device": { "id": 3, "pairedAt": "2026-11-06T18:30:00Z", "connected": true } }
```

| Field | Rule |
| --- | --- |
| `code` | Required. The server trims spaces from both ends, removes dashes and uppercases it; the result must be exactly 8 characters from the setup-code alphabet (letters and digits except `0`, `1`, `I` and `O`). Anything else is `400 validation_failed`. A well-formed code that matches nothing is `404 invalid_pairing_code` |

The field and the error both use the name `code`, so a format error looks like this:

```json
{
  "status": 400,
  "code": "validation_failed",
  "title": "Some fields need attention.",
  "errors": { "code": ["Enter the 8-character code shown on the device."] }
}
```

| Result | Status | Body |
| --- | --- | --- |
| Device paired, or this code already paired it | `200` | `{ "device": { ... } }` |
| Missing or badly formed `code` | `400` | `validation_failed`, with a message under `code` |
| No code matches | `404` | `invalid_pairing_code` |
| The code paired a device that has since been removed | `409` | `pairing_code_used` |
| The code expired | `410` | `pairing_code_expired` |
| Too many attempts | `429` | `too_many_requests` |

The server saves the pairing before it answers, so a lost response doesn't undo it. A connected device is told it's paired straight away; an offline one finds out when it reconnects. `connected` in the response says which.

**Which code error.** Each `title` says what to do next, so the admin app can show it as-is:

| `code` | When | `title` |
| --- | --- | --- |
| `invalid_pairing_code` | The code was never issued, was mistyped, is from before a server restart (codes live only in memory), or was used or expired more than an hour ago | `No device is showing that code; check it and try again.` |
| `pairing_code_expired` | The code ran out (ten minutes), or the device got a newer code because the old one ran out while it stayed connected | `That code has expired; enter the one the device shows now.` |
| `pairing_code_used` | The code paired a device that was removed afterwards. The device shows a new code once it's back online | `That code was already used; enter the new code the device shows.` |

**Retries.** The server remembers each code that was used or expired for at least an hour, unless it restarts. Claiming a used code again returns `200` with the **same device**, so a retry after a lost response, a double submit and two claims at once all end with one device. After that hour, or after a restart, an old code gets `404 invalid_pairing_code`; `GET /api/devices` shows whether the earlier claim went through.

A new code never matches a live or remembered one, so a remembered code always means the device it paired.

**Conflicting claims.** There is one admin, so no claim can conflict with another owner's. The only conflict is a code whose device was removed after it paired: `409 pairing_code_used`. That is the "conflicting claim" in the [[Device Connection and Pairing Flow]], #104 and #107.

Codes are secrets while they're live: the server never logs them, as with the device secret ([[Device Connection Protocol]] section 8).

**Order of checks.** The first failing check decides the response:

1. Origin (section 4): `403 forbidden_origin`.
2. Session: `401 unauthenticated`.
3. Attempts per client (below): `429 too_many_requests`.
4. Content type: `415`.
5. Body over 4 KB: `413` (section 3).
6. Field rules: `400 validation_failed`.
7. The code: `404 invalid_pairing_code`, `409 pairing_code_used` or `410 pairing_code_expired`.
8. Pair the device: `200`.

**Rate limit.** A code has about 40 bits of randomness and lasts ten minutes, and only a signed-in admin can claim, so this limit is what keeps guessing out of reach. It returns `429 too_many_requests` with `Retry-After`, like the limits in section 4.

| Limit | Default | Setting |
| --- | --- | --- |
| Claim attempts per client | 10 per minute | `Devices:ClaimAttemptsPerMinute` |

Every signed-in attempt counts, whether it succeeds or not. Requests without a session are answered `401` before the limit and don't count, so nobody can use up the admin's attempts without signing in, even where every client shares one limit (section 4, behind Tailscale Funnel). It is counted separately from setup and login, and it tells clients apart the same way (section 4, behind Tailscale Funnel).

### `GET /api/devices`

```http
200 OK
{
  "devices": [
    { "id": 3, "pairedAt": "2026-11-06T18:30:00Z", "connected": true }
  ]
}
```

Sorted by `id`, ascending, so the oldest pairing comes first. With no devices: `{ "devices": [] }`. Not rate-limited.

### `DELETE /api/devices/{id}`

No body.

| Result | Status | Body |
| --- | --- | --- |
| Device removed | `204` | None |
| No paired device has this `id` | `404` | `device_not_found` |

- Removal takes effect at once, even while the device is offline. Its credential stops working and is never accepted again.
- A connected device is told it was removed and is disconnected ([[Device Connection Protocol]] section 3, `CREDENTIAL_REVOKED`). An offline one finds out the next time it connects.
- The device then creates a new secret and shows a new code. Pairing it again creates a new device with a new `id`.
- `404 device_not_found` (title `That device isn't paired with this server.`) covers an `id` that never existed and one already removed. A retry after a lost `204` gets it, so the admin app can treat `device_not_found` here as "already removed".
- An `id` that isn't a whole number matches no route and gets the empty `404` from section 3. The admin app never sends one.

Order of checks: Origin `403`, session `401`, then `404` or `204`.

### `POST /api/devices/{id}/test-notification`

No body. `{id}` is matched as for `DELETE`. Sends one test notification to the device and waits for its receipt, for up to 10 seconds ([[Notification Delivery Protocol]] section 4). Clients must not give up on the request sooner.

```http
200 OK
{ "outcome": "delivered" }
```

| Result | Status | Body |
| --- | --- | --- |
| Sent, or found the device offline | `200` | `{ "outcome": ... }` |
| No paired device has this `id` | `404` | `device_not_found` |
| Another notification to this device is still waiting for its receipt | `429` | `too_many_requests`, with `Retry-After` set to the whole seconds left on that wait (1 to 10) |

| `outcome` | Meaning |
| --- | --- |
| `delivered` | The device stored it (receipt `STORED` or `DUPLICATE`) |
| `offline` | The device isn't connected, or its connection hasn't finished pairing yet, so nothing was sent |
| `no_answer` | No receipt within 10 seconds, or the connection dropped while waiting |
| `rejected` | The device refused it as invalid (receipt `INVALID`). This points to a server bug, so the server logs it |

An offline or silent device is a `200`, not an error: the request worked, and `outcome` says what happened to the notification. An error means the request itself failed. Nothing is queued or resent; a test notification that doesn't arrive is dropped.

The server fills in every field of the notification:

| Field | Value |
| --- | --- |
| `id` | New for each send |
| `priority` | `NORMAL` |
| `source` | `Mosaic` |
| `title` | `Test notification` |
| `text` | `Sent from the admin app.` |
| `occurred_at` | When the request arrived |

Order of checks: Origin `403`, session `401`, `404`, `429`, then `200`.

---

## Decisions (2026-10-19)

| Decision | Chosen |
| --- | --- |
| API access | Same origin, relative `/api` URLs, Vite proxy in dev, no CORS |
| Endpoints | The five above; keep `username`; `GET /api/setup` stays separate from the session check |
| Error format | Problem Details + `code`, with the eight codes above |
| Session mechanism | Opaque server-side token (not JWT, not ASP.NET cookie auth) |
| Expiry | 7 days idle, 30 days absolute, renewal at most daily |
| SameSite | `Strict` |
| CSRF | SameSite + JSON-only + Origin check |
| Field rules | Username 3 to 32 (letters, digits, `.`, `_`, `-`); password 12 to 128 |
| First-run claim | Generated setup code logged at startup, `MOSAIC_SETUP_CODE` override |

## Decisions (2026-10-21)

| Decision | Chosen |
| --- | --- |
| Username case | Case-insensitive match; stored and returned as entered |
| `POST /api/setup` check order | Origin/content type, then `409`, then `400`, then `403`, then create |
| Non-JSON request body | ASP.NET's default `415`, empty body, no `code` |
| Origin check | Exact match against the configured `Auth:PublicOrigin`; missing `Origin` fails; Development also allows `http://localhost:5173` |
| Rate limits | `429 too_many_requests` with `Retry-After`: 10 attempts per client per minute, plus a cap on concurrent password checks |

## Decisions (2026-10-22)

| Decision | Chosen |
| --- | --- |
| Body size | Setup and login bodies over 4 KB get an empty `413`, no `code` |
| Body read time | A body not received within 10 seconds closes the connection |
| Early state checks | Setup's `409 setup_already_completed` and login's `409 setup_required` are answered before the body is read |
| Password-check slots | Taken only around hashing, after the body is read |

## Decisions (2026-11-06)

| Decision | Chosen |
| --- | --- |
| Device endpoints | Claim, list, remove and test notification. No single-device `GET` and no device names in M3 |
| Device status | Every returned device is paired; `connected` says whether it's online now. No push; the admin app re-fetches |
| Device IDs | Server-assigned numbers, never reused. Pairing again after removal gives a new ID |
| Code errors | `404 invalid_pairing_code`, `410 pairing_code_expired`, `409 pairing_code_used` |
| Claim retries | Used and expired codes are remembered for at least an hour (until a restart); a used code returns the same device. New server work in #104: today `PairingCodes` forgets a code as soon as it is used or expires |
| Conflicting claims | One admin, so the only conflict is a used code whose device was removed: `409 pairing_code_used` |
| Error titles | The new codes' `title`s say what to do next and are shown as-is |
| Claim limit | 10 signed-in attempts per client per minute, counted separately from setup and login and checked after the session |
| New codes | Never match a live or remembered code. New server work in #104 alongside claim retries |
| Removal | `DELETE` revokes even while offline; `404 device_not_found` for a missing or already removed device |
| Test notification | `200` with `outcome` (`delivered`, `offline`, `no_answer`, `rejected`); one waiting per device, otherwise `429` |
| Codes table | Adds the `too_many_requests` row that section 4 already used |

## References

- ASP.NET Core Native AOT compatibility: https://learn.microsoft.com/aspnet/core/fundamentals/native-aot
- RFC 9457, Problem Details for HTTP APIs: https://www.rfc-editor.org/rfc/rfc9457
- OWASP Session Management Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- OWASP CSRF Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- Wiki: [[Device Connection and Pairing Flow]] (#57), [[Device Connection Protocol]] (#59), [[Notification Delivery Protocol]] (#102).
- Issues that build on section 5: backend [#104](https://github.com/mosaic-device/mosaic/issues/104), [#105](https://github.com/mosaic-device/mosaic/issues/105), [#106](https://github.com/mosaic-device/mosaic/issues/106); admin app [#107](https://github.com/mosaic-device/mosaic/issues/107), [#108](https://github.com/mosaic-device/mosaic/issues/108), [#109](https://github.com/mosaic-device/mosaic/issues/109).
