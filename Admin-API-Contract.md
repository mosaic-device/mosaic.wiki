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
| `setup_already_completed` | 409 | Setup called when an admin exists |
| `setup_required` | 409 | Login called before setup |
| `internal_error` | 500 | Anything unexpected |

**`415 Unsupported Media Type`:** a request body that isn't `application/json`, or JSON in a charset the server can't decode, gets ASP.NET's default `415` with an empty body and no `code`. The admin app always sends JSON, so it never needs to handle this.

**`413 Payload Too Large`:** a setup or login body over 4 KB gets an empty `413` with no `code`. Real requests are well under 1 KB, so the admin app never needs to handle this. A body that hasn't fully arrived within 10 seconds (`Auth:RateLimits:BodyReadTimeoutSeconds`) gets no response; the server closes the connection.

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

A password-check slot is taken only after the request body has been read, so a slow upload never holds one. Requests rejected by the Origin check don't count. `GET /api/setup` and `POST /api/auth/logout` aren't limited.

**Behind Tailscale Funnel**, every request arrives from the proxy, so the server needs the proxy's address in `ForwardedHeaders:KnownProxies` (environment variable `ForwardedHeaders__KnownProxies__0`) to tell clients apart. It then takes the client address from `X-Forwarded-For`, which Funnel sets to the real client and overwrites if the client sent one, but only on requests from a listed proxy. Use `127.0.0.1` when the server runs on the same machine as `tailscaled`, or Docker's bridge gateway (usually `172.17.0.1`) when it runs in a container. Without it, the per-client limit is one limit shared by every client. Nothing is trusted by default, so a directly exposed server ignores `X-Forwarded-For`. The admin app needs no changes.

### Transport

HTTPS end to end from the browser's point of view: Tailscale Funnel provides the public HTTPS certificate for the demo and staging host. Plain HTTP is only used on `localhost` in Development.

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

## References

- ASP.NET Core Native AOT compatibility: https://learn.microsoft.com/aspnet/core/fundamentals/native-aot
- RFC 9457, Problem Details for HTTP APIs: https://www.rfc-editor.org/rfc/rfc9457
- OWASP Session Management Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- OWASP CSRF Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
