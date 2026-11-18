> How the Mosaic backend is structured in .NET, where it and its database run (starting with a laptop and Docker), and how events from external services, webhooks in particular, flow through it to the device and back.

> **Repo baseline this page is written against:** `main` @ `96d284e` (scaffold only: the server serves static admin assets; no API, WebSocket, auth or database yet), plus the open `feat/firmware-provisioning` branch and PR #50 (Node 24 pin). Paths, commands and names below match that baseline.

---

## Overview

- **One backend process** ("Platform Service" in our architecture diagram): ASP.NET Core Minimal APIs on .NET 10, built so it can be published with Native AOT, using **SQLite** for storage. It serves the admin app, the device WebSocket, webhook endpoints, and the integration workers.
- **For now it runs on a teammate's laptop.** `pnpm server:dev:funnel` starts it behind Tailscale Funnel (see the [server README](https://github.com/mosaic-device/mosaic/blob/main/platform/apps/server/README.md#reach-the-server-from-a-device)). Hosting it anywhere else is out of scope for now; `Dockerfile.aot` builds an image that could move to a cloud VM later, and only the URL would change.
- **The device only accepts a `wss://` backend URL** (provisioning ADR 0001: the setup portal rejects anything else). A laptop backend therefore needs a **public HTTPS tunnel** in front of it (section 4.4). We use **Tailscale Funnel**: it's $0, gives a stable hostname, and needs no domain (comparison with Cloudflare Tunnel in 4.5). The same tunnel also delivers GitHub webhooks, so one setup solves both problems.
- **Only one of our three services needs inbound webhooks:**

  | Service | How events reach us | Works on a laptop behind NAT? |
  | --- | --- | --- |
  | **GitHub** | **Inbound webhook** (GitHub POSTs to us) | Only through a tunnel or forwarder |
  | **Discord** | **Outbound** Gateway WebSocket (we connect to Discord) | Yes |
  | **Google Calendar** | **Polling** with `syncToken` (its push notifications require a public HTTPS domain) | Yes |
  | **Weather** (Open-Meteo) | **Polling** | Yes |

- **Every webhook goes through the same pipeline:** verify the signature, deduplicate, store, return `202` quickly, process in the background, normalize into a Notification and/or widget state, then push to the device over the WebSocket.
- **GitHub on a laptop:** webhooks arrive through the same HTTPS tunnel as the device. `gh webhook forward` is a quick option for local development, and **polling is the fallback** so a tunnel hiccup during the demo means a short delay, not a failure.

---

## 1. Big picture

This is our existing architecture diagram, mapped to concrete backend parts:

| Diagram arrow | Backend component | Transport |
| --- | --- | --- |
| External Integration → Platform Service ("Events") | `Integrations/*` adapters: webhook endpoints, Discord gateway client, pollers | HTTPS webhook in · WebSocket out · HTTPS polling |
| Platform Service → External Integration ("Actions") | Each adapter's `ExecuteAsync` (approve PR, react in Discord) | HTTPS REST calls out |
| Admin Dashboard ↔ Platform Service ("Configuration") | `/api/*` Minimal API endpoints + static React files | HTTP JSON + cookie auth |
| Platform Service ↔ Database ("Settings") | `Persistence/*`: SQLite repositories + migrations | In-process (Microsoft.Data.Sqlite) |
| Platform Service → Device ("Notifications") | `Realtime/DeviceHub` | WebSocket + Protobuf (`events.proto`) |
| Device → Platform Service ("Actions") | `DeviceHub` → `ActionDispatcher` → adapter | WebSocket + Protobuf |
| Platform Service → Desktop Companion ("Computer Actions") | Device sends `DeviceActionTrigger` (`DaemonActionId`: `OPEN_URL`, `TOGGLE_MUTE`, `OPEN_IDE`, `LOCK_SCREEN`) → `Realtime/CompanionHub` relays it (post-MVP) | Device→server Protobuf, server→companion WebSocket + JSON |

**Protocol names:** this page uses the message names from `platform/packages/protocols/events.proto` (`mosaic.device.v1`): `DeviceConnect`, `DeviceToBackendEnvelope` / `BackendToDeviceEnvelope` (with `request_id`), `IntegrationActionTrigger`, `IntegrationActionResult`, `NotificationAction` (`requires_confirmation`, `destructive`), `DeviceTelemetry`. Names in *italics* below (*Notification*, *StateUpdate*, *AmbientCommand*, *Heartbeat*) are **proposed in #18 (protocol v1)** and don't exist yet. Today the only notification message is `AiSummaryNotification`, and `DeviceConnect` isn't in the envelope `oneof` yet.

```mermaid
flowchart LR
    subgraph External
        GH[GitHub]
        DC[Discord]
        GC[Google Calendar]
        WX[Open-Meteo]
    end

    subgraph Platform["Mosaic.Server (one process, one container)"]
        direction TB
        WH[Webhook endpoints<br/>/api/webhooks/*]
        INB[(Webhook inbox)]
        ADP[Integration adapters<br/>GitHub · Discord · Calendar · Weather]
        CORE[Core<br/>Notifications · Widget state · Action dispatcher]
        HUB[DeviceHub<br/>/ws/device]
        API[Admin API<br/>/api/*]
        DB[(SQLite<br/>/data/mosaic.db)]
    end

    GH -- webhook POST --> WH --> INB --> ADP
    DC <-- gateway WS --> ADP
    ADP -- poll --> GC
    ADP -- poll --> WX
    ADP --> CORE --> HUB
    HUB -- Protobuf frames --> DEV[ESP32-P4 device]
    DEV -- actions --> HUB --> CORE --> ADP
    ADP -- REST actions --> GH
    ADMIN[React admin] --> API --> DB
    CORE --> DB
    ADP --> DB
```

---

## 2. Backend software architecture (.NET)

### 2.1 Shape: a modular monolith, not microservices

A four-person team, one device, one deployable. We grow the **existing** `Mosaic.Server` project (`platform/apps/server/`, net10.0, `IsAotCompatible=true`, already referencing `Google.Protobuf`) by adding feature folders, plus one test project. Avoid a 4-project "Clean Architecture" split: it adds ceremony without benefit at this size, and every extra project is more AOT surface to check.

**Already in the repo:** `Program.cs` (static files from `wwwroot/` + SPA fallback that deliberately 404s `/api`, `/ws` and `/assets`), `Generated/DeviceProtocol/` (`Events.cs`, `Nanopb.cs`), `appsettings*.json`, and `scripts/smoke-server.py`, which asserts that routing behavior. **Everything else in the tree below is proposed**, with the issue that introduces it.

```text
platform/apps/server/            # existing project: Mosaic.Server.csproj, namespace Mosaic.Server
├─ Program.cs                     # existing; becomes the composition root (DI, middleware, endpoint mapping)
├─ Mosaic.Server.csproj           # existing (net10.0, IsAotCompatible); add PublishAot later
├─ wwwroot/                       # gitignored; filled by `pnpm build:admin-assets`
├─ AppJsonContext.cs              # System.Text.Json source-generation context (AOT)
│
├─ Admin/                         # /api/auth, /api/devices, /api/connections, /api/settings   (#42, #44)
│   ├─ AuthEndpoints.cs
│   └─ ...
├─ Devices/                       # device registry, pairing codes, device settings            (#23, #44)
├─ Realtime/
│   ├─ DeviceHub.cs               # /ws/device: handshake, heartbeat, per-device send queue     (#31)
│   └─ CompanionHub.cs            # /ws/companion (post-MVP)
├─ Notifications/                 # NotificationService, WidgetStateStore, AmbientRules        (#32)
├─ Actions/                       # ActionDispatcher: device action → adapter → result
├─ Integrations/                                                                                 (#9)
│   ├─ Abstractions/              # IIntegration, IIntegrationContext, ActionDescriptor, ...
│   ├─ IntegrationSupervisor.cs   # BackgroundService: runs/restarts each connection's RunAsync
│   ├─ Webhooks/                  # shared inbox + signature verification + processor
│   ├─ GitHub/                                                                                   (#10)
│   ├─ Discord/                                                                                  (#13)
│   ├─ GoogleCalendar/                                                                           (#12)
│   └─ Weather/
├─ Persistence/                                                                                  (#22, #23)
│   ├─ Migrations/*.sql           # embedded, numbered: 0001_init.sql, 0002_...
│   ├─ MigrationRunner.cs
│   └─ *Repository.cs
├─ Security/                      # credential encryption (AES-GCM), password hashing          (#24)
└─ Generated/DeviceProtocol/      # existing; buf-generated from events.proto via `pnpm generate-protos`. Never hand-edit (AGENTS.md).

platform/tests/Mosaic.Server.Tests/   # proposed: xUnit + WebApplicationFactory + fixture payloads; add to platform/Mosaic.slnx
```

Repo rules from `AGENTS.md` that this structure follows: keep the server Native-AOT-compatible; generate bindings only from `@mosaic/protocols`; add tests and CI only with real behavior (no empty suites).

**Rule of thumb:** a feature folder may depend on `Integrations/Abstractions`, `Notifications`, and `Persistence`. Adapters never talk to `DeviceHub` directly; they publish through `IIntegrationContext`. This keeps each integration testable on its own with fixture payloads.

### 2.2 .NET building blocks (all Native-AOT-friendly)

| Need | Use | Notes |
| --- | --- | --- |
| Host | `WebApplication.CreateSlimBuilder` | The AOT-oriented builder. The current scaffold uses `CreateBuilder`; switch when we enable `PublishAot`. |
| HTTP API | **Minimal APIs** with `MapGroup("/api/...")` | No MVC controllers (not AOT-supported). |
| JSON | **System.Text.Json source generation** (`AppJsonContext`) | Register every DTO; reflection-based serialization breaks under AOT. |
| Device/companion connections | Built-in **`UseWebSockets()`** | Not SignalR. The ESP32 speaks raw WebSocket + Protobuf. |
| Protobuf | `Google.Protobuf` 3.33.2 + generated `Events.cs` (namespace from package `mosaic.device.v1`) | Already in the repo; regenerate with `pnpm generate-protos` (needs buf.build access). |
| Database | **Microsoft.Data.Sqlite** + hand-written SQL (or Dapper.AOT) | Plain Dapper and EF Core aren't reliably AOT-safe. |
| Migrations | Embedded `.sql` files + `schema_migrations` table | Run at startup before endpoints are mapped. |
| Background work | **`BackgroundService`** + **`System.Threading.Channels`** | Webhook processing, pollers, Discord gateway, retention job (`PeriodicTimer`). |
| Outbound HTTP | **`IHttpClientFactory`** typed clients + `Microsoft.Extensions.Http.Resilience` | Retries/backoff for GitHub/Google/Discord REST. Check for trim warnings when adding it. |
| Admin auth | JwtBearer reading the token from an HttpOnly cookie | JWT auth is AOT-supported; cookie/session middleware isn't. |
| Secrets at rest | `AesGcm` with a key from an env var | Service tokens are *encrypted* (we need them back), not hashed. |
| Webhook signatures | `HMACSHA256.HashData` + `CryptographicOperations.FixedTimeEquals` | Constant-time compare. |
| Config | `appsettings.json` + env vars (`Mosaic__Section__Key`) + `.env` in Docker | Never commit secrets. |
| Health | `/healthz` (`MapHealthChecks`) | Used by Docker `healthcheck`. Map it before `MapFallback` (the existing SPA fallback would otherwise answer browser requests). |
| Static admin app | Existing `Program.cs` logic: `wwwroot/` next to the binary when published, else the content root | Filled by `pnpm build:admin-assets` (`scripts/copy-admin-assets.mjs`) **before** `dotnet publish`. No Node at runtime. |
| API contract for admin | Built-in OpenAPI document → generated TS types | Replaces the shared TypeScript/Zod types we gave up by leaving Node. |
| Tests | xUnit + `WebApplicationFactory` | Tests run JIT; only the published app is AOT. |

### 2.3 Core runtime components

- **`DeviceHub`** (singleton, #31):
  - accepts `/ws/device` (under the `/ws` prefix that the admin Vite proxy and the SPA fallback already reserve) and requires `DeviceConnect` as the first frame;
  - keeps a `ConcurrentDictionary<deviceId, DeviceConnection>`;
  - gives each connection its own outbound **Channel** so only one send happens at a time, because a `WebSocket` allows only one concurrent `SendAsync`;
  - runs the heartbeat timer;
  - on (re)connect, sends a **snapshot**: current widget state and unread notifications.
- **`NotificationService`:** dedupes on `(source, external_id)`, writes to `notifications`, picks an ambient light rule, and hands the frame to `DeviceHub`.
- **`WidgetStateStore`:** upserts `widget_state` rows with `updated_at`/`stale_after` and pushes `StateUpdate` frames.
- **`ActionDispatcher`:** receives `IntegrationActionTrigger` from the device, looks up the notification and its integration, calls `ExecuteAsync`, writes `action_log`, and replies with `IntegrationActionResult`. It uses the envelope's `request_id` so a retried action runs only once.
- **`IntegrationSupervisor`** (`BackgroundService`): for each enabled connection, runs `RunAsync` (poll loop, gateway connection, or nothing for pure-webhook integrations). It restarts crashed loops with backoff and sets `needs_reauth` when an adapter reports an auth failure.

---

## 3. How webhooks work in our application

### 3.1 Background: what a webhook is

A webhook is the service calling **us**. When something happens (for example, a PR review is requested), GitHub sends an HTTPS `POST` with a JSON payload to a URL we registered. Compared with polling, it's instant and costs nothing in rate limits. The catch is that **our backend must be reachable from the internet** at that URL.

### 3.2 The generic inbound pipeline (every webhook-based integration)

```mermaid
sequenceDiagram
    autonumber
    participant GH as GitHub
    participant EP as POST /api/webhooks/github/{connectionId}
    participant DB as SQLite (webhook_deliveries)
    participant Q as Channel (in-memory queue)
    participant P as WebhookProcessor (BackgroundService)
    participant A as GitHubAdapter
    participant N as NotificationService
    participant H as DeviceHub
    participant D as Device

    GH->>EP: POST payload + X-Hub-Signature-256 + X-GitHub-Delivery + X-GitHub-Event
    EP->>EP: read raw body, verify HMAC (constant time)
    alt bad signature
        EP-->>GH: 401
    else valid
        EP->>DB: INSERT delivery (UNIQUE delivery_id)
        alt duplicate delivery
            EP-->>GH: 200 (already handled)
        else new
            EP->>Q: enqueue delivery id
            EP-->>GH: 202 Accepted (well under GitHub's 10 s timeout)
        end
    end
    Q->>P: next delivery
    P->>A: Handle(event type, payload)
    A->>A: relevant to me? map to NotificationDraft and/or widget state
    A->>N: PublishEvent / PublishState (through IIntegrationContext)
    N->>DB: dedupe on (source, external_id), insert notification
    N->>H: BackendToDeviceEnvelope{notification}
    H->>D: Protobuf frame over WebSocket
    P->>DB: mark delivery processed_at (or error)
```

What each step protects against:

| Step | Why |
| --- | --- |
| Verify the signature on the **raw bytes** | Anyone can POST to a public URL; the HMAC proves it came from GitHub. Hash the body *before* any JSON parsing. |
| Store and deduplicate on the delivery id | GitHub retries and "Redeliver" resend the same delivery; it must not notify twice. |
| Return `202` quickly, process in the background | GitHub marks deliveries that take longer than 10 s as failed. Device and DB work happens after the response. |
| Persist before processing (**inbox pattern**) | If the server restarts mid-processing, unprocessed rows are re-queued at startup, so nothing is lost. |
| Filter for relevance in the adapter | A repo webhook fires for *everyone's* activity; only "review requested **from me**", "CI failed on **my** PR", and so on become notifications. |
| Normalize into Notification / widget state | Firmware never sees GitHub JSON, only our protocol. Adding Discord later doesn't change the device. |

### 3.3 Endpoint sketch

```csharp
// Integrations/Webhooks/GitHubWebhookEndpoint.cs (sketch, not final)
app.MapPost("/api/webhooks/github/{connectionId}", async (
    string connectionId, HttpRequest request,
    ConnectionStore connections, WebhookInbox inbox, CancellationToken ct) =>
{
    using var buffer = new MemoryStream();
    await request.Body.CopyToAsync(buffer, ct);
    var body = buffer.ToArray();

    var secret = await connections.GetWebhookSecretAsync(connectionId, ct); // decrypted
    if (secret is null) return Results.NotFound();

    var expected = "sha256=" + Convert.ToHexStringLower(HMACSHA256.HashData(secret, body));
    var actual = request.Headers["X-Hub-Signature-256"].ToString();
    if (!CryptographicOperations.FixedTimeEquals(
            Encoding.ASCII.GetBytes(expected), Encoding.ASCII.GetBytes(actual)))
        return Results.Unauthorized();

    var isNew = await inbox.TryAddAsync(new WebhookDelivery(
        Provider: "github",
        ConnectionId: connectionId,
        DeliveryId: request.Headers["X-GitHub-Delivery"].ToString(),
        EventType: request.Headers["X-GitHub-Event"].ToString(),
        Body: body), ct);

    return isNew ? Results.Accepted() : Results.Ok();
});
```

### 3.4 GitHub specifics

> **Superseded for GitHub:** M4 polls GitHub's notifications with a device-flow OAuth token instead of receiving webhooks. See [[GitHub Integration]]. The webhook pipeline below stays as a reference for services that do push webhooks.


**Connecting (admin app → backend):**
1. The user pastes a **fine-grained PAT** and picks repos. *Test connection* calls `GET /user` and stores the login, which drives the "is this for me?" filter.
2. The backend generates a random webhook secret, stores it **encrypted**, and **creates the repo webhook through the API** (`POST /repos/{owner}/{repo}/hooks`) with the public URL and the events below. On disconnect it deletes the webhook.
3. PAT permissions: Pull requests (read/write), Contents (write, for merge), Checks/Commit statuses (read), Webhooks (read/write).

**Events we subscribe to and how they map:**

| GitHub event (`X-GitHub-Event`) | Condition | Becomes |
| --- | --- | --- |
| `pull_request` | `action = review_requested` and the requested reviewer is me | **Notification** (high): "Review requested: #42 …" with actions *Approve* / *Open* |
| `pull_request` | `action = closed` and `merged = true` on my PR | Notification (normal): "#42 merged" |
| `pull_request_review` | Review submitted on my PR | Notification: "Changes requested" / "Approved" |
| `workflow_run` (or `check_suite`) | `conclusion = failure` on my PR or the default branch | Notification (high) + **ambient: red pulse** |
| `workflow_run` | `conclusion = success` after a failure | Notification (normal) + ambient: green |
| any of the above | always | **Widget state** `github.summary` recomputed (open PRs, reviews waiting, CI status) |

**Actions from the device (REST calls out):**

| Device action | GitHub API | Safety |
| --- | --- | --- |
| Approve | `POST /repos/{o}/{r}/pulls/{n}/reviews` with `{"event":"APPROVE"}` | `requires_confirmation` |
| Merge | `PUT /repos/{o}/{r}/pulls/{n}/merge` (squash) | `requires_confirmation` + `destructive` |

GitHub won't let you approve your own PR, so the demo needs a **second GitHub account** that opens the PRs.

**Polling fallback** (used when no public URL exists, and as a safety net):
- Every 60 s, call `GET /notifications` and the "my open PRs / review requests" searches.
- Send `If-None-Match` with the stored **ETag**. Unchanged results come back as `304 Not Modified`, and GitHub doesn't count those against the rate limit.
- The same adapter mapping produces the same Notifications. Dedupe on `(source, external_id)` means webhook + polling together never double-notify.

### 3.5 Discord and Google Calendar (no inbound webhooks)

- **Discord:** the `DiscordAdapter.RunAsync` opens an **outbound** WebSocket to the Discord Gateway as the bot, identifies with intents for guild messages and message content, keeps the heartbeat, and resumes on disconnect.
  - Mentions of the configured user in servers the bot belongs to become Notifications.
  - Actions (react, quick reply) are REST calls out. Replies post **as the bot**.
  - Bots can't see your personal DMs.
  - Works from a laptop with no setup because we initiate the connection.
- **Google Calendar:** polling every 1–5 min.
  - Use `events.list` with a `syncToken` (incremental: only changes since the last call), or poll the calendar's secret iCal URL.
  - It updates the `gcal.next_event` widget and schedules a "meeting in 5 min" notification.
  - Google's push channels (`events.watch`) need a publicly reachable HTTPS URL on a verified domain, so they're out of scope while we're on a laptop.

---

## 4. Where the backend and database live (for now: a laptop + Docker)

**Today in the repo:** `Dockerfile.aot` builds the server's Linux Native AOT image; there's no compose file. Day to day, the server runs directly on the laptop with `pnpm server:dev:funnel`. The hosting decision is in 4.5. The compose sketch below is a possible shape if we containerize the laptop setup.

### 4.1 What runs where

```text
┌────────────────────────── Host laptop (Windows/macOS) ───────────────────────────┐
│  Docker Desktop                                                                  │
│  ┌──────────────── container: mosaic-server ────────────────┐                    │
│  │  Mosaic.Server  (listens on :8080)                       │  ◄── host :5000     │
│  │   ├─ /            admin React app (static files)         │                    │
│  │   ├─ /api/*       admin API + webhook endpoints          │                    │
│  │   └─ /ws/device   device WebSocket                       │                    │
│  │  /data/mosaic.db  ◄── named volume "mosaic-data"         │                    │
│  └──────────────────────────────────────────────────────────┘                    │
│  Tailscale Funnel (tailscale funnel 5000) ─────────────► http://localhost:5000   │
└──────────────────────────────────────────────────────────────────────────────────┘
        ▲ public HTTPS: https://<machine>.<tailnet>.ts.net   ▲ https (outbound)
        │   ├─ wss://<tunnel-host>/ws/device   ◄── ESP32-P4 device (any network)
        │   └─ https://<tunnel-host>/api/webhooks/github/…  ◄── GitHub
        │                                                     │ GitHub, Discord, Google, Open-Meteo
```

- **The database is a single SQLite file** at `/data/mosaic.db` inside a **Docker named volume**. It survives container restarts and image rebuilds; only `docker volume rm` deletes it.
  - Use a *named volume*, not a bind mount to a Windows folder. SQLite's file locking and performance are unreliable across the Windows↔Linux file-sharing layer.
  - To inspect or back up: `docker compose exec mosaic-server sqlite3 /data/mosaic.db` (if sqlite3 is in the image), or copy it out with `docker compose cp mosaic-server:/data/mosaic.db ./backup.db`.
- **Ports:** map host `5000` → container `8080` (the default HTTP port in .NET 10 container images). Port 5000 matches the repo's existing conventions: `pnpm server:dev` and the admin `vite.config.ts` proxy of `/api` and `/ws` to `localhost:5000`. Frontend development works unchanged against the container.

### 4.2 Dockerfile and compose file (sketches)

The image has to reproduce the repo's publish recipe: **build the admin app, copy it into `wwwroot/`, then `dotnet publish`**. `scripts/smoke-server.py` can run against the published output as a container smoke test.

```dockerfile
# Dockerfile (repo root). Build context must be the repo root (pnpm workspace + platform/)
FROM node:24-bookworm-slim AS admin             # Node 24 LTS, matching .nvmrc (PR #50)
WORKDIR /src
RUN corepack enable && corepack prepare pnpm@12.8.1 --activate
COPY . .
RUN pnpm install --frozen-lockfile && pnpm build:admin-assets   # → platform/apps/server/wwwroot

FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY --from=admin /src .
RUN dotnet publish platform/apps/server/Mosaic.Server.csproj -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app .
ENTRYPOINT ["./Mosaic.Server"]
```

Generated outputs (`tokens/dist`, `Generated/DeviceProtocol`, `events.pb.*`) are committed, so the image build needs no buf.build access. Add a `.dockerignore` (`node_modules`, `**/bin`, `**/obj`, `firmware/build`, `.env`).

```yaml
# compose.yaml (repo root)
services:
  mosaic-server:
    build: .
    image: ghcr.io/mosaic-device/mosaic-server:dev
    ports:
      - "5000:8080"
    env_file: .env                # MOSAIC_ENCRYPTION_KEY, JWT key, etc. (.env is already in .gitignore)
    environment:
      ConnectionStrings__Db: "Data Source=/data/mosaic.db"
      ASPNETCORE_ENVIRONMENT: Development
    volumes:
      - mosaic-data:/data
    healthcheck:
      test: ["CMD", "/app/healthcheck"]   # or curl if the base image includes it
      interval: 30s
    restart: unless-stopped
volumes:
  mosaic-data:
```

### 4.3 Two ways to run it (both are normal)

| Mode | Command | Who / when |
| --- | --- | --- |
| **Inner loop** (fast edits, debugger) | `pnpm server:dev` + `pnpm admin:dev` (the repo README's commands) | Software pair while writing backend/admin code |
| **Production-like** | `docker compose up --build` | **Firmware pair** (a backend without installing .NET), end-to-end tests, demo rehearsals |

Both use the same port (5000), so the device and admin app don't care which one is running.

### 4.4 Getting the device to reach the laptop

**Constraint from the firmware:** provisioning (ADR 0001, `feat/firmware-provisioning`) stores the backend URL entered in the device's setup portal, and `settings_validation.cpp` **accepts only `wss://` URLs** (7–192 characters). It's syntax-checked only, never contacted during setup. So `ws://192.168.x.x:5000/ws/device` can't be provisioned. Two ways to satisfy it:

| Option | How | Pros | Cons |
| --- | --- | --- | --- |
| **A. Public HTTPS tunnel** (chosen) | A tunnel agent on the laptop gives a public `https://` hostname → `localhost:5000`. Provision the device with `wss://<tunnel-host>/ws/device`. We use **Tailscale Funnel** (stable `*.ts.net` name, $0; see 4.5 for why not Cloudflare Tunnel). | Valid public TLS certificate, which the ESP32 trusts through ESP-IDF's CA certificate bundle. Works on **any** network, including campus Wi-Fi with client isolation. **Also delivers GitHub webhooks** (4.6). Same `wss://` shape as the future cloud deployment. | Device traffic goes out to the internet and back (fine at this scale). Needs a stable hostname, or you re-provision when it changes. Exposes the laptop's port 5000 publicly, so auth on every endpoint and webhook signature checks are mandatory. Verify WebSocket stability over Funnel with real hardware on the board (#110). |
| **B. Allow `ws://` for development builds** (rejected) | The firmware pair adds a dev-only Kconfig switch that relaxes the `wss://` check; provision `ws://<laptop-LAN-IP>:5000/ws/device`. | No third-party service; lowest latency. | Changes a firmware decision (needs the firmware pair and an ADR amendment). Same-network only (campus Wi-Fi isolation blocks it, so a hotspot or travel router is needed). The `DeviceConnect` secret travels unencrypted on the LAN. Windows Firewall rule for TCP 5000; the IP changes between networks. |

**Option B is rejected:** it sends the device secret unencrypted and would reverse the TLS-only rule approved in #57 and #59. Keeping `wss://` on the local network with a team certificate authority built into the firmware was also considered; it works without internet access, but adds key and certificate management that Funnel avoids.

**The device's Wi-Fi needs direct internet access.** An open network or one with a password works, including our campus Wi-Fi, a phone hotspot or home Wi-Fi; networks with a sign-in page or a username login don't. The device and the laptop don't need to share a network.

The URL path is **`/ws/device`** (match it in the portal's placeholder, currently `wss://example.com/device`), the URL is never hardcoded, and the laptop must stay awake ("never sleep when plugged in" for demos).

### 4.5 Choosing the tunnel: Tailscale Funnel vs Cloudflare Tunnel

> **Decision (2026-11-09): use Tailscale Funnel.** The server runs on a laptop; the device reaches it at `wss://<machine>.<tailnet>.ts.net/ws/device` from any network with direct internet access. Hosting elsewhere is out of scope for now; revisit if we buy a domain or move to the cloud (4.7).

Both are *reverse tunnels*: a small agent on the laptop opens an **outbound** connection to the provider's edge, and the provider gives us a public HTTPS hostname that forwards to `http://localhost:5000`. Neither needs router port-forwarding or a public IP, and both terminate TLS with a publicly trusted certificate, which is what the ESP32's `wss://` requirement needs.

**How they differ:**

| | **Tailscale Funnel** ✅ recommended | **Cloudflare Tunnel** |
| --- | --- | --- |
| **Cost for us** | **$0** (free personal plan) | Tunnel is $0, but a **stable hostname requires a domain on Cloudflare** (~$10/yr). Free quick tunnels exist but change URL every run. |
| **Public URL** | `https://<machine>.<tailnet>.ts.net`, stable as long as the machine name stays the same | `https://mosaic.<our-domain>` (named tunnel), or a random `https://<words>.trycloudflare.com` (quick tunnel, new each run, meant for testing) |
| **TLS certificate** | Publicly trusted (Let's Encrypt), issued automatically | Publicly trusted (Cloudflare edge) |
| **Setup** | Install Tailscale on the demo laptop, sign in, allow Funnel for that machine in the admin console, run `tailscale funnel 5000` | Install `cloudflared`; add a domain to Cloudflare (change nameservers); `cloudflared tunnel create`, route a DNS name, write a config file, run the tunnel |
| **Time to working URL** | Minutes | An hour or more (domain purchase + DNS propagation) |
| **WebSockets** | Yes | Yes |
| **Who controls it** | One person's Tailscale account (the demo-laptop owner) | Whoever owns the Cloudflare account and domain (can be shared with the team) |
| **Exposed ports** | Public on 443, 8443 or 10000 only (we only need 443) | Any local service via config |
| **Traffic limits** | Modest bandwidth, enough for notifications, webhooks and the admin app | Generous; designed for production sites |
| **Extra features** | Private tailnet access for teammates (SSH or admin app without exposing it) | WAF, access policies (Cloudflare Access), caching, analytics |
| **Moving to the cloud later** | New machine means a new `ts.net` hostname, unless the VM takes over the same machine name. Re-provision the device URL once. | **Hostname never changes:** run `cloudflared` on the VM instead of the laptop; the device and GitHub webhook keep working |
| **Lock-in / portability** | Tied to Tailscale's `ts.net` domain | Tied to our own domain, which is portable to any host or provider |

**Why Tailscale Funnel:**

1. **It meets the budget goal: $0 with no domain.** It's the only option that's both free and gives a stable hostname. Cloudflare's free path (quick tunnels) changes URL every run, so that's out.
2. **A stable URL matters because of how the device is provisioned.** The backend URL is typed into the device's setup portal once and stored in NVS (ADR 0001). Changing it means going through recovery mode and setup again. A URL that changes every session would turn every dev session and the demo into a re-provisioning chore.
3. **Fastest path to M2 (Oct 30).** Funnel is a few commands on one laptop. Cloudflare needs a domain purchase, nameserver changes and DNS propagation before the first device connection, which is schedule risk for no functional gain this semester.
4. **One hostname serves both needs.** The device connects to `wss://<host>/ws/device` and GitHub posts to `https://<host>/api/webhooks/github/<id>`. Funnel covers both, so there's no second mechanism to maintain.
5. **Its limits don't affect us.** One device, a few webhooks per hour, and an admin app used by four people fit well within Funnel's bandwidth. We only need port 443.
6. **It's easy to undo.** Switching to Cloudflare later is a config change plus re-provisioning the device URL once. No backend code depends on which tunnel we use.

**Trade-offs we accept:**

- **Single owner.** The tunnel lives in the demo-laptop owner's Tailscale account. Mitigation: document the setup in the demo runbook; any teammate can recreate it on their own machine in minutes. The hostname would differ, so re-provision the device for that teammate's machine.
- **Hostname changes if the demo machine changes.** Mitigation: pick the demo laptop early and keep its machine name.
- **The laptop's port 5000 is public while Funnel runs.** Mitigation: every `/api` endpoint requires admin auth, device connections require the `DeviceConnect` secret, webhooks require a valid HMAC signature, and dev-only endpoints are disabled outside Development. Stop Funnel (`tailscale funnel 5000 off`) when not testing.
- **A third-party service sits in the path.** Mitigation: the GitHub polling fallback keeps notifications working (with delay) if the tunnel is down.

**When to switch to Cloudflare Tunnel:** if we buy a domain (about $10/yr; check whether the GitHub Student Developer Pack currently includes one), or when we move to a cloud VM. A domain-backed hostname survives every hosting change without re-provisioning the device.

**Setup:** the one-time Tailscale setup is in [`docs/setup.md`](https://github.com/mosaic-device/mosaic/blob/main/docs/setup.md#tailscale), and running the server behind Funnel is in the [server README](https://github.com/mosaic-device/mosaic/blob/main/platform/apps/server/README.md#reach-the-server-from-a-device).

Pricing and plan limits change often; re-check Tailscale's and Cloudflare's current pricing pages before relying on them.

### 4.6 Getting GitHub webhooks to a laptop

> **Superseded for GitHub:** M4 polls GitHub's notifications with a device-flow OAuth token instead of receiving webhooks. See [[GitHub Integration]]. The webhook pipeline below stays as a reference for services that do push webhooks.


GitHub can't reach `localhost`. Options:

| Option | How | Good for | Caveats |
| --- | --- | --- | --- |
| **Same Tailscale Funnel URL as the device** (option A, 4.5) | Register `https://<tunnel-host>/api/webhooks/github/<connectionId>` as the webhook URL; the backend's auto-registration does this | The real flow end to end, and the demo | Hostname must stay stable or webhooks need re-registering (auto-registration handles it on reconnect). |
| **`gh webhook forward`** (GitHub CLI extension `cli/gh-webhook`) | `gh webhook forward --repo=<test repo you admin> --events=pull_request,pull_request_review,workflow_run --url=http://localhost:5000/api/webhooks/github/<id>` | Quick local development without a tunnel | Needs repo admin; forwards only while the command runs; one developer at a time per repo. Use a throwaway test repo, not `mosaic-device/mosaic`. |
| **Polling fallback** | GitHub adapter polls with ETags | Safety net on any network | Up to ~60 s delay instead of instant. |
| **Cloud VM** (later) | Same Docker image on a small VM with Caddy for HTTPS | If we move off the laptop (4.7) | Costs ~$5/mo or student credits. |

**Recommendation:** use **one Tailscale Funnel hostname** (4.5) for both the device and GitHub webhooks. It satisfies the firmware's `wss://` rule and webhook delivery at the same time, for $0. Keep the **polling fallback** so a tunnel hiccup during the Dec 18 demo degrades to a short delay instead of a failure.

### 4.7 Moving to the cloud later

Nothing in the code changes:
- the same image runs on a VM with the same named volume, plus a reverse proxy (Caddy) for HTTPS;
- the device's provisioned URL changes from `wss://<machine>.<tailnet>.ts.net/ws/device` to the VM's hostname (re-enter it once through the device's setup/recovery flow). With a domain + Cloudflare Tunnel, this step goes away for all future moves (4.5);
- GitHub webhooks point at the public URL, and the polling fallback can stay on.

This matches the "cloud-connected" architecture in our status updates. The laptop is the first deployment target, not a different architecture.

---

## 5. End-to-end flows

**A. Review requested → device → approve**

```mermaid
sequenceDiagram
    participant Dev2 as 2nd GitHub account
    participant GH as GitHub
    participant S as Mosaic.Server
    participant D as Device
    Dev2->>GH: open PR, request review from me
    GH->>S: webhook pull_request (review_requested)
    S->>S: verify · dedupe · 202 · adapter → Notification (actions: Approve, Open)
    S->>D: Notification frame + AmbientCommand (amber pulse), both proposed in protocol v1
    D->>D: user turns dial → Approve → confirm
    D->>S: IntegrationActionTrigger(notification_id, "approve", request_id)
    S->>GH: POST /pulls/{n}/reviews {event: APPROVE}
    GH-->>S: 200
    S->>D: IntegrationActionResult(success) · notification → actioned
    GH->>S: webhook pull_request_review (submitted) → widget github.summary updated
```

**B. Device (re)connects:** `DeviceConnect` → auth → the server sends a snapshot (all current `widget_state` rows plus unread notifications) → steady state with heartbeats.

**C. Calendar poll:** the adapter's loop calls `events.list(syncToken)` → upserts `gcal.next_event` → `StateUpdate` to the device → schedules the "meeting in 5 min" notification + ambient blue breathe.

---

## 6. Risks (from our status update) and how this design addresses them

| Risk | Mitigation in this architecture |
| --- | --- |
| Integrations use different auth methods | One `credentials` model (PAT / bot token / OAuth2) + one shared OAuth2 service; each adapter declares its `AuthKind`. |
| Different API data structures | Adapters normalize into **two shapes only**: `Notification` and widget state. Integration-specific details stay inside the adapter. |
| API restrictions limit functionality | Each adapter declares its event source (webhook / gateway / poll) and has a fallback (GitHub polling; Calendar iCal). Discord's bot-only visibility is documented up front. |
| Porting PoC code to the final stack | Webhook pipeline and adapters are tested with **fixture payloads** (real JSON captured from GitHub "Recent Deliveries") long before hardware is involved. |
| *(new)* Laptop hosting: webhooks can't reach it; device requires `wss://`; network isolation | One stable public HTTPS tunnel serves both the device (`wss://…/ws/device`) and GitHub webhooks; polling fallback; `gh webhook forward` for quick local work. |

---

## 7. Open decisions

- [x] Hosting for staging/demo: stay on the laptop (4.5).
- [x] Tailscale Funnel versus a dev-only `ws://` firmware switch: Funnel (4.4, 4.5).
- [ ] GitHub CI signal: `workflow_run` vs `check_suite` (whichever the demo repo's Actions emit most cleanly).
- [ ] Polling interval and whether the admin app can change it.
- [ ] Data access: hand-written ADO.NET vs Dapper.AOT.
- [ ] Do we enable `PublishAot` now (catch issues early) or after M2?
- [ ] Which laptop is the "demo server" and its Tailscale machine name, and the demo network (any Wi-Fi with direct internet access, such as campus Wi-Fi or a phone hotspot).

---

## References

- GitHub webhooks: events and payloads, validating deliveries (`X-Hub-Signature-256`), best practices (respond within 10 s, handle redeliveries). https://docs.github.com/en/webhooks
- GitHub REST: repository webhooks, pull request reviews, merge, conditional requests (ETags). https://docs.github.com/en/rest
- `gh webhook forward` extension: https://github.com/cli/gh-webhook
- Discord Gateway: https://discord.com/developers/docs/events/gateway
- Google Calendar incremental sync (`syncToken`) and push notifications: https://developers.google.com/calendar/api/guides/sync · https://developers.google.com/calendar/api/guides/push
- Tailscale Funnel: https://tailscale.com/kb/1223/funnel · Cloudflare Tunnel: https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/
- ASP.NET Core Native AOT support matrix: https://learn.microsoft.com/aspnet/core/fundamentals/native-aot
- Repo: `README.md` (run/publish commands), `AGENTS.md` (project rules), `platform/apps/server/README.md`, `platform/packages/protocols/README.md`, ADR 0001 on `feat/firmware-provisioning` (`docs/adr/0001-softap-provisioning.md`)
