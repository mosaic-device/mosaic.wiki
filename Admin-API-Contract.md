> **Status: draft for discussion** between the backend owner (Dylan) and the admin app owner (Bridger). Once we agree, the final version gets committed to the repo (#71 requires it there, likely `docs/admin-api.md`) and linked from #62, #63 and #65. This page is where we argue about it first.

Covers everything #71 asks for: how the admin app reaches the API in dev and prod, the M1 endpoints, one error format, and the session rules. Device pairing (#57, #59) and integrations are out of scope.

Each section has a **Proposal**, the **options** we could pick instead, and what we need to **decide** in the meeting.

---

## 1. How the admin app reaches the API

**Proposal: same origin, always. No CORS.**

| Environment | Where the browser loads the admin app | Where API calls go | How |
| --- | --- | --- | --- |
| Dev | `http://localhost:5173` (Vite) | `/api/...` (relative) | The Vite proxy already forwards `/api` and `/ws` to `localhost:5000` (`vite.config.ts`) |
| Prod / demo | `https://<tunnel-host>/` (served by Mosaic.Server from `wwwroot/`) | `/api/...` (relative) | Same server, same origin |

- The admin app **only ever uses relative URLs** (`/api/auth/login`). No base URL config, no environment variables for the API address.
- `fetch` uses the default `credentials: 'same-origin'`, so the session cookie rides along automatically.
- The server **never enables CORS** (cross-origin resource sharing: permission for *other* websites to call our API). Since the browser always sees one origin, we don't need it, and leaving it off is one less way in.

**Decide:** agree to same-origin + no CORS.

---

## 2. M1 endpoints

All JSON is **camelCase**. All request bodies are `application/json`.

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/setup` | public | Has the first-run setup happened yet? |
| `POST` | `/api/setup` | public (needs setup code) | Create the one admin. Logs them in. |
| `POST` | `/api/auth/login` | public | Log in. Sets the session cookie. |
| `POST` | `/api/auth/logout` | any | End the session. Always succeeds. |
| `GET` | `/api/auth/session` | **session** | Who am I, and when does my session expire? This is the "useful protected endpoint" #63 asks for. |

### `GET /api/setup`

```http
200 OK
{ "setupRequired": true }
```

### `POST /api/setup`

```json
{ "username": "bridger", "password": "correct horse battery", "setupCode": "K7QF-2M9X" }
```

| Result | Status | Body |
| --- | --- | --- |
| Admin created, logged in | `201` | `{ "admin": { "username": "bridger" } }` + `Set-Cookie` |
| Bad input | `400` | `validation_failed` (see section 3) |
| Wrong setup code | `403` | `invalid_setup_code` |
| An admin already exists | `409` | `setup_already_completed` |

Setup logs the owner straight in, so there's no second login step right after creating the account.

### `POST /api/auth/login`

```json
{ "username": "bridger", "password": "correct horse battery" }
```

| Result | Status | Body |
| --- | --- | --- |
| Success | `200` | `{ "admin": { "username": "bridger" } }` + `Set-Cookie` |
| Bad input (empty fields) | `400` | `validation_failed` |
| Wrong username **or** password | `401` | `invalid_credentials` (never says which one) |
| No admin exists yet | `409` | `setup_required` |
| Too many attempts | `429` | `too_many_attempts` + `Retry-After` header |

### `POST /api/auth/logout`

No body. Always `204 No Content`, even with no session or an already-expired one, and always clears the cookie. Logout is a `POST`, never a `GET`, so a link or an image tag can't log you out.

### `GET /api/auth/session`

```http
200 OK
{ "admin": { "username": "bridger" }, "expiresAt": "2026-10-26T18:00:00Z" }
```

`401` with `unauthenticated` when the cookie is missing, malformed, expired, or was logged out.

**Decide:** paths and shapes. Open questions:
- Keep `username`, or go password-only for a single owner? (Proposal: keep it. It matches #62's "without revealing which field failed" and doesn't box us in.)
- Merge `GET /api/setup` into `GET /api/auth/session` (one call on app start instead of two)? Proposal: keep them separate. They answer different questions and it's one extra tiny request.

---

## 3. One error format

**Proposal: RFC 9457 Problem Details** (`Content-Type: application/problem+json`), the standard ASP.NET Core already speaks through `Results.Problem` and `Results.ValidationProblem`, plus one extra field, `code`.

```json
{
  "status": 401,
  "code": "invalid_credentials",
  "title": "Incorrect username or password.",
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
}
```

Validation errors add `errors`, keyed by field name:

```json
{
  "status": 400,
  "code": "validation_failed",
  "title": "Some fields need attention.",
  "errors": { "password": ["Must be at least 12 characters."] }
}
```

**Rules:**
- The admin app branches on **`code`**, never on `title` text. `title` is safe to show a user as-is.
- `500` responses say only `internal_error` and `"Something went wrong."`, plus the `traceId` so we can find it in the server log. No stack traces or exception messages outside Development.
- Every error type comes from this list. Adding a code means updating this page.

| `code` | Status | When |
| --- | --- | --- |
| `validation_failed` | 400 | Missing or invalid fields |
| `invalid_credentials` | 401 | Login rejected |
| `unauthenticated` | 401 | No valid session on a protected endpoint |
| `invalid_setup_code` | 403 | Setup code wrong |
| `forbidden_origin` | 403 | Failed the CSRF origin check (section 4) |
| `setup_already_completed` | 409 | Setup called twice |
| `setup_required` | 409 | Login before setup |
| `too_many_attempts` | 429 | Rate limit hit |
| `internal_error` | 500 | Anything unexpected |

**Options instead:** a custom `{ "error": { "code", "message" } }` shape. Simpler to read, but we'd fight the framework, which already emits Problem Details for things like model binding failures.

**Decide:** Problem Details + `code`, and the code list.

---

## 4. Sessions

### The constraint

Microsoft's Native AOT support table (ASP.NET Core 10) lists **JWT Authentication as supported**, and **"Other Authentication" (which includes the built-in cookie auth handler) and Session middleware as not supported**. So the built-in cookie login isn't an option for us. That leaves two real choices:

| | **A. Opaque session token in SQLite** (proposal) | **B. JWT in an HttpOnly cookie** |
| --- | --- | --- |
| What's in the cookie | A random 32-byte value that means nothing by itself | A signed token containing the admin's identity and expiry |
| How the server checks it | Hash it, look it up in a `sessions` table | Verify the signature, no lookup |
| Logout actually ends the session | **Yes**, delete the row | **No**, unless we also keep a revoked-token list, which is a lookup table again |
| Change expiry / kick everyone out | Update or delete rows | Rotate the signing key |
| AOT | Plain code: `RandomNumberGenerator`, `SHA256`, Microsoft.Data.Sqlite | `JwtBearer` is supported, plus wiring it to read from a cookie |
| Extra moving parts | One table, one small middleware | Signing key management, clock skew, revocation list |

**Why A:** #71 explicitly requires "logout invalidation" and says not to assume the old JWT choice. JWT's main advantage is skipping the database lookup, which matters at scale, not for one owner and one SQLite file that's already open. With A, logging out really logs you out.

### Proposal details (option A)

- **Token:** 32 random bytes from `RandomNumberGenerator`, base64url-encoded, in a cookie named `mosaic_session`.
- **Storage:** the `sessions` table stores the **SHA-256 hash** of the token, never the token itself, so a copied database file can't be used to log in. Columns: `token_hash`, `admin_id`, `created_at`, `expires_at`, `last_seen_at`.
- **Checking it:** a small endpoint filter (or middleware) on the protected `/api` route group looks up the hash and attaches the admin to the request. It's our own code, so there's nothing for AOT to break.
- **Expiry:** sliding **7 days idle**, with an **absolute cap of 30 days** after login. Active use keeps you logged in; walking away for a week logs you out.
- **Renewal:** at most once a day, any authenticated request pushes `expires_at` forward and reissues the cookie with the new `Max-Age`. Not on every request, to avoid a database write each time.
- **Logout:** delete the row, then send `Set-Cookie: mosaic_session=; Max-Age=0`.
- **Later:** changing the password deletes all of that admin's sessions.

### Cookie attributes

```
Set-Cookie: mosaic_session=<token>; Path=/; HttpOnly; Secure; SameSite=Strict; Max-Age=604800
```

| Attribute | Why |
| --- | --- |
| `HttpOnly` | JavaScript can't read it, so injected scripts can't steal it |
| `Secure` | Only sent over HTTPS. **Set from config, not the request scheme**: Tailscale Funnel ends HTTPS and forwards plain HTTP to the laptop, so the server never sees `https`. Off in Development (`http://localhost`). |
| `SameSite=Strict` | The browser never attaches it to requests started by another site |
| `Path=/` | Simple; the admin app and API share the origin |

**Option:** `SameSite=Lax` instead of `Strict`. `Lax` means clicking a link to the admin app from somewhere else (Discord, an email) arrives logged in. `Strict` makes it arrive logged out until a refresh. For an admin page you open from a bookmark, `Strict` costs nothing.

### CSRF

CSRF (cross-site request forgery) is another website tricking your browser into sending a request to our API, with our cookie attached. Three layers, all cheap:

1. **`SameSite=Strict`** on the cookie (above).
2. **JSON only.** Every state-changing endpoint requires `Content-Type: application/json`. A plain HTML form on another site can't send that, and anything that could would need CORS, which we never enable.
3. **Origin check** on `POST`, `PUT`, `PATCH` and `DELETE`: the `Origin` header must match our own origin, or the request gets `403 forbidden_origin`. In Development, also allow `http://localhost:5173`, because the Vite proxy (`changeOrigin: true`) rewrites the `Host` header but the browser still sends Vite's origin.

No antiforgery tokens needed on top of this.

**Decide:** option A vs B, the expiry numbers, `Strict` vs `Lax`, and the three CSRF layers.

---

## 5. Passwords and login protection

**Password hashing (proposal):** PBKDF2-HMAC-SHA256 through the built-in `Rfc2898DeriveBytes.Pbkdf2`, 600,000 iterations (OWASP's current figure for PBKDF2-SHA256), a 16-byte random salt, compared with `CryptographicOperations.FixedTimeEquals`. Store it as one string with the parameters in it (`pbkdf2-sha256$600000$<salt>$<hash>`) so we can raise the iteration count later without breaking old hashes. Built-in, so AOT-safe and no new package.

| Option | Notes |
| --- | --- |
| **Built-in PBKDF2** (proposal) | No dependency, AOT-safe, well understood |
| ASP.NET Identity's `PasswordHasher` | Also PBKDF2, but pulls in the Identity package; check it for AOT warnings first |
| Argon2id (third-party library) | OWASP's first choice, but means a native or third-party dependency to vet for AOT |

**Rules:**
- Password: 12 to 128 characters, no "must contain a symbol" rules (current NIST guidance favors length over composition).
- Username: 3 to 32 characters: letters, digits, `.`, `_`, `-`.
- Wrong username and wrong password take the same time: if the username doesn't exist, still run a hash against a dummy value so response timing doesn't reveal which usernames exist.

**Rate limiting:** ASP.NET's built-in rate limiter (AOT-supported) on `POST /api/auth/login` and `POST /api/setup`, returning `429 too_many_attempts` with `Retry-After`. Catch: behind Tailscale Funnel, every request may appear to come from `127.0.0.1`, so a per-IP limit quietly becomes a global one. For a single owner that's fine. Proposal: a **global 10 attempts per minute** on login, so we don't pretend it's per-IP.

### The first-run claim problem

When the server starts with no admin while it's exposed on the public tunnel, **whoever finds the URL first can create the admin account** and own the device. "Only allow setup from localhost" doesn't fix it, because Funnel and Docker traffic both arrive looking local.

**Proposal: a one-time setup code.** On startup with no admin, the server generates a short code and prints it to the console and the log (`Setup code: K7QF-2M9X`), the same pattern Jupyter uses for its first-login token. If `MOSAIC_SETUP_CODE` is set in `.env`, use that instead (handy for Docker and demos). The setup form asks for it, and the code stops working once setup completes.

**Decide:** hashing choice, password rules, rate limit numbers, and the setup code.

---

## 6. How the admin app uses this

```mermaid
flowchart TD
    A[App loads] --> B{GET /api/setup}
    B -- setupRequired: true --> C[Setup screen<br/>username, password, setup code]
    B -- setupRequired: false --> D{GET /api/auth/session}
    D -- 200 --> E[Admin shell]
    D -- 401 --> F[Login screen]
    C -- 201 --> E
    F -- 200 --> E
    E -- any 401 unauthenticated --> F
```

- Protected routes check the session in TanStack Router's `beforeLoad`. On `401 unauthenticated` from **any** endpoint, the app clears cached data and sends the user to `/login?redirect=<where they were>`.
- Until #62 and #63 land, the admin app runs against **mocks that return exactly the examples on this page** (MSW, Mock Service Worker). When the real endpoints are ready, the mocks turn off and nothing else changes. That's why the examples above need to be exact.

**Question for Dylan:** can the server publish its OpenAPI document (`Microsoft.AspNetCore.OpenApi`) so the admin app can generate TypeScript types from it (`openapi-typescript`)? Then a renamed field becomes a compile error on the frontend instead of a bug at the demo.

---

## 7. Meeting checklist

- [ ] Same origin, relative `/api` URLs, no CORS
- [ ] Endpoint paths, request and response shapes
- [ ] Keep `username`? Keep `GET /api/setup` separate?
- [ ] Problem Details + `code`, and the code list
- [ ] Sessions: opaque token in SQLite (A) or JWT (B)
- [ ] Expiry: 7 days idle, 30 days max, renew at most daily
- [ ] `SameSite=Strict` or `Lax`; the three CSRF layers
- [ ] Password hashing, password and username rules
- [ ] Rate limit numbers
- [ ] One-time setup code
- [ ] OpenAPI-generated TypeScript types
- [ ] Who commits the final contract to the repo, and where

## Not in this contract

Device pairing and device credentials (#57, #59), integration settings (M4, M5), password change and reset, multiple admins.

## References

- ASP.NET Core Native AOT compatibility table: https://learn.microsoft.com/aspnet/core/fundamentals/native-aot
- RFC 9457, Problem Details for HTTP APIs: https://www.rfc-editor.org/rfc/rfc9457
- OWASP Password Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- OWASP Session Management Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- OWASP CSRF Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- MDN, `Set-Cookie`: https://developer.mozilla.org/docs/Web/HTTP/Headers/Set-Cookie
