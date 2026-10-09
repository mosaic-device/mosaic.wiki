## Only borrowing patterns

| From | We take | Lands in |
| --- | --- | --- |
| **Activepieces** | The shape of an integration: **auth + triggers + actions**, explicit trigger strategies (polling / webhook), dedupe strategies, sample data for tests | `IIntegration` interface, mock notification feed, contract tests |
| **Home Assistant** | The **entity/state model** for widgets, the **coordinator** pattern for polling, **availability** and **reauth** handling, an integration quality checklist | `widget_state` table, home-screen widgets, connection status, "definition of done" |
| **n8n** | **Credentials as first-class, encrypted, testable entities**, platform-managed OAuth2, the **webhook lifecycle** (check → create → delete), execution-data pruning | `credentials` table, admin "Test connection" button, GitHub webhook auto-registration, retention jobs |

---

## Why we looked at these

Mosaic's backend solves the same core problem these platforms solve:

1. Connect to a third-party service with some kind of credential.
2. Find out when something happens (webhook, persistent connection, or polling).
3. Normalize what happened into our own model.
4. Deliver it somewhere (for us: the ESP32 device).
5. Let the user act on it (for us: a dial click or tap), and report the result.

They have each solved this for hundreds of services, so their abstractions have been tested hard. We want the abstractions, not the scale.

---

## Licenses: read before copying anything

| Project | Language | License | What we may do |
| --- | --- | --- | --- |
| n8n | TypeScript | **Sustainable Use License** (source-available "fair-code", **not** OSI open source). Enterprise files (`*.ee.*`) are under a separate commercial license. | **Read for ideas only. Do not copy code.** |
| Activepieces | TypeScript | **MIT** for the community edition. Enterprise folders (`ee/`) are under a commercial license. | Copying is permitted with the copyright notice. Because we write C#, in practice we take ideas only. |
| Home Assistant (core) | Python | **Apache-2.0** | Copying is permitted with attribution and the license/NOTICE. In practice, ideas only. |

Rule of thumb: describe the *pattern* in our own words and implement it in C#. Never paste upstream code into Mosaic.

---

## 1. Activepieces

### How it works

Each integration is a **"piece"**, a self-contained TypeScript package that declares everything it can do:

```ts
// Simplified, for illustration only
export const github = createPiece({
  displayName: 'GitHub',
  auth: PieceAuth.OAuth2({ /* ... */ }),   // or SecretText, BasicAuth, CustomAuth
  triggers: [newPullRequest, newIssue],     // things that START a flow
  actions: [createIssue, mergePullRequest], // things a flow can DO
})
```

Key ideas:

- **Explicit trigger strategies.** Every trigger declares how it gets data:
  - `POLLING`: the platform calls the trigger on a schedule.
  - `WEBHOOK`: the trigger registers its own webhook with the service.
  - `APP_WEBHOOK`: one app-level webhook is shared and fanned out to many triggers.
- **Lifecycle hooks.** Triggers implement `onEnable` (for example, register the webhook), `onDisable` (unregister it), `run` (process incoming data), and `test`.
- **A polling helper with dedupe strategies.** It handles "what's new since last time" in one of two ways:
  - *time-based*: keep items newer than the last seen timestamp.
  - *last-item*: keep items that come before the last seen ID.
- **Per-trigger storage** (`context.store`) holds cursors and webhook IDs between runs.
- **Auth types with validation.** Each auth type can have a `validate` function that runs when the user saves credentials.
- **`sampleData`.** Every trigger ships a realistic example payload, used for testing and for UI previews.

### What we take

- **The piece shape becomes our `IIntegration` interface** (see the translation section below).
- **Each integration declares its trigger strategy explicitly.** GitHub uses webhooks with a polling fallback, Discord a persistent gateway connection, and Calendar and Weather use polling.
- **Dedupe as a named, reusable strategy**, backed by `UNIQUE(source, external_id)` in the `notifications` table.
- **Sample data per integration.** We commit fixture payloads (a real GitHub `pull_request` webhook body, a calendar event, and so on). These feed:
  - the **mock notification feed** (the Oct 23 milestone),
  - backend unit tests,
  - firmware UI testing without live services.
- **Validate-on-save for credentials** (overlaps with n8n's credential test, below).

---

## 2. Home Assistant

### How it works

- **Integrations** are identified by a `domain` and a `manifest.json`. The manifest declares an **`iot_class`** describing how data arrives: `cloud_polling`, `cloud_push`, `local_polling`, `local_push`, `calculated`, and others.
- **Config flows**: a guided, step-by-step UI for setting up an integration (enter token → validate → pick options → done). A **reauth flow** reuses the same UI when credentials stop working.
- **Entities**: the core abstraction. Each entity has a **state** (for example, `"72"`), **attributes** (extra data), a stable `unique_id`, and an **availability** flag. A device or service exposes many entities.
- **`DataUpdateCoordinator`**: one shared fetcher per integration that polls on an interval and updates all its entities at once, so N entities don't cause N API calls.
  - If a fetch fails (`UpdateFailed`), the entities become **unavailable** instead of showing stale data as if it were fresh.
  - If auth fails (`ConfigEntryAuthFailed`), the **reauth flow** starts automatically.
- **Dashboards (Lovelace)**: cards are bound to entities and simply render their current state. Cards don't fetch anything themselves.
- **Diagnostics with redaction**: integrations can produce a debug dump with secrets automatically redacted.
- **Integration Quality Scale** (Bronze → Silver → Gold → Platinum): a published checklist defining what makes an integration "good", covering things like config flow, tests, reauth, diagnostics and documentation.

### What we take

- **The entity/state model is our widget system.** Integrations publish *state* (`gcal.next_event`, `github.summary`, `weather.current`) into `widget_state`. Home-screen widgets on the device only render the state they receive and never fetch on their own. This is the **events vs. state** split in our protocol.
- **The coordinator pattern.** One poller per connection, with an interval, backoff on failure, and a single fetch shared by every widget that needs it.
- **Availability is first-class.** Each `widget_state` row has `updated_at` and `stale_after`. The device shows a "stale" or "unavailable" look rather than silently displaying old data.
- **Auth failure flips the connection to `needs_reauth`**, and the admin app prompts the user. This matters especially for Google Calendar's 7-day refresh-token expiry while the OAuth app is in Testing mode.
- **`iot_class` labels** in our per-service research pages and in code (`IntegrationKind.CloudPush`, `CloudPolling`).
- **A config-flow-style admin UI.** "Connect GitHub" is a short guided flow: paste token → validate → choose repos → done.
- **Redacted diagnostics**: an admin "copy debug info" button that never includes tokens.
- **A quality-scale-style "definition of done"** for our integrations (see below).

---

## 3. n8n

### How it works

- **Nodes** do the work. **Credential types** are separate, reusable definitions: one GitHub credential can be used by many nodes.
- **Each credential type can declare how it authenticates** (for example, which header to add) **and a `test` request.** The UI shows a "credential tested successfully" result before you save.
- **OAuth2 is handled by the platform**, not by each node. A credential type extends a generic OAuth2 type and only supplies URLs and scopes. The platform owns the redirect/callback URL, the token exchange and the token refresh.
- **Credentials are encrypted at rest** with a single instance key (`N8N_ENCRYPTION_KEY`). If the key is lost, the stored credentials can't be decrypted.
- **Webhook-based triggers implement a lifecycle**: `checkExists` → `create` → `delete`. When a workflow is activated, n8n registers the webhook with the service through its API, and removes it on deactivation.
- **Polling triggers** keep their cursor in per-workflow "static data" between runs.
- **Execution data is pruned** by age or count through configuration, so the database doesn't grow forever.

### What we take

- **`connections` and `credentials` are separate tables**, and credentials are **encrypted** (AES-GCM, with the key in `/etc` or env, never in the DB or repo). Document what happens if the key is lost: every service must be reconnected.
- **A "Test connection" button** in the admin app, backed by `IIntegration.TestAsync` (for GitHub, a call to `GET /user`).
- **One shared OAuth2 implementation** in the backend (authorization-code flow + refresh) that Google Calendar, and later Discord or Spotify, plug URLs and scopes into. We write it once instead of once per provider. This also sidesteps ASP.NET's OAuth handlers, which aren't Native AOT compatible.
- **Webhook lifecycle.** When a user connects GitHub and selects repos, the backend **creates the repo webhook through the API**, so nobody pastes webhook URLs by hand. It deletes the webhook on disconnect. We verify every delivery's HMAC signature.
- **Retention jobs** for `webhook_deliveries`, `notifications` and `action_log`.

---

## How this translates to Mosaic

### Concept mapping

| Concept | Inspired by | Mosaic equivalent | Target |
| --- | --- | --- | --- |
| Piece / integration | Activepieces, HA | `IIntegration` implementation per provider | Oct 23 (mock), Nov 6 (GitHub) |
| Trigger strategy / `iot_class` | Activepieces, HA | `IntegrationKind`: `CloudPush`, `CloudPolling` | With each integration |
| Credential type + test | n8n, Activepieces | `credentials` table + `TestAsync` + admin "Test connection" | Oct 30 |
| Platform-managed OAuth2 | n8n | Shared OAuth2 service (code flow + refresh) | Before Google Calendar |
| Webhook lifecycle | n8n, Activepieces | Auto-create/delete GitHub repo webhooks | Nov 6 |
| Dedupe strategy | Activepieces | `UNIQUE(source, external_id)` + cursor in `sync_state` | Nov 6 |
| Entity state | HA | `widget_state` + `StateUpdate` protocol message | Protocol v1 (Oct 16) |
| Coordinator | HA | One poller per connection, with backoff | Nov 6 |
| Availability | HA | `stale_after` → "stale" widget style on device | Nov 20 (home screen) |
| Reauth flow | HA | `connections.status = needs_reauth` → admin prompt | With Google Calendar |
| Sample data | Activepieces | Committed fixture payloads for each integration | Oct 23 (mock feed) |
| Diagnostics redaction | HA | Admin "copy debug info", secrets stripped | Stretch |
| Execution pruning | n8n | Nightly retention job | Dec 4 |

### Proposed interface (sketched out; not finalized)

```csharp
public enum IntegrationKind { CloudPush, CloudPolling }
public enum AuthKind { None, Token, OAuth2 }

public interface IIntegration
{
    string Provider { get; }              // "github", "discord", "gcal", "weather"
    IntegrationKind Kind { get; }
    AuthKind Auth { get; }
    IReadOnlyList<ActionDescriptor> Actions { get; }

    // n8n-style credential test, used by the admin "Test connection" button.
    Task<ConnectionTestResult> TestAsync(Connection connection, CancellationToken ct);

    // Starts the poll loop, gateway connection, or webhook registration.
    // Runs until the connection is removed or the server stops.
    Task RunAsync(IIntegrationContext context, CancellationToken ct);

    // Called when the device triggers an action (for example, "approve PR").
    Task<ActionResult> ExecuteAsync(ActionRequest request, CancellationToken ct);
}

public interface IIntegrationContext
{
    Connection Connection { get; }

    Task PublishEventAsync(NotificationDraft notification);    // → notifications → device
    Task PublishStateAsync(string widgetKey, WidgetState state); // → widget_state → device

    Task<string?> GetCursorAsync();                       // → sync_state
    Task SetCursorAsync(string cursor);

    Task ReportAuthFailureAsync(string reason);           // → connection status = needs_reauth
}
```

Integrations are **compiled in and registered at startup**. There is no runtime plugin loading: Native AOT doesn't support loading assemblies dynamically, and we don't need a marketplace.

### First services, mapped

| Service | Kind | Auth | Events (notifications) | State (widgets) | Device actions |
| --- | --- | --- | --- | --- | --- |
| GitHub | CloudPush (webhook) + polling fallback | Token (fine-grained PAT) | Review requested, CI failed/passed, PR merged | Open PRs / reviews waiting | Approve, merge (with confirmation) |
| Discord | CloudPush (Gateway) | Bot token | Mentions in servers the bot is in | Unread mention count | React, quick reply (posts as the bot) |
| Google Calendar | CloudPolling (`syncToken`) | OAuth2, or iCal secret URL | "Meeting in 5 min" | Next event | None |
| Weather (Open-Meteo) | CloudPolling | None | Severe weather (stretch) | Current conditions | None |

### Integration "definition of done" (inspired by HA's Quality Scale)

An integration is done when:

- [ ] It declares `Kind`, `Auth` and `Actions`.
- [ ] `TestAsync` works, and the admin app shows a clear success or failure.
- [ ] Credentials are stored encrypted, and are never logged or sent to the device.
- [ ] Duplicate deliveries and polls don't create duplicate notifications.
- [ ] Failures back off, and widgets show stale/unavailable rather than wrong data.
- [ ] Auth failures set `needs_reauth` and surface in the admin app.
- [ ] Webhooks (if any) verify signatures and are registered and removed automatically.
- [ ] Committed fixture payloads exist, with tests that run against them.
- [ ] A per-service wiki page covers auth, scopes, rate limits, gotchas and demo setup.

---

## What we are deliberately NOT taking

| Feature | Why not |
| --- | --- |
| Visual workflow editor / automation engine (n8n, Activepieces) | Mosaic isn't an automation tool. The "flow" is always service → device → action. |
| Expression / templating languages | No user-authored logic in the MVP. |
| Queue / worker scaling (Redis, workers) | One user, one device. A single process is enough. |
| Plugin marketplace / runtime-loaded integrations | Incompatible with Native AOT and unnecessary for our scope. |
| YAML configuration (HA) | The admin UI is the configuration surface. |
| HA's breadth of entity types (sensor, switch, light, …) | We need only widget state and notifications. |

---

## Open questions

- Should **actions** be modeled in `events.proto` as generic `(action_id, payload)` pairs, as they are today, or as typed messages per integration?
- Does the polling interval belong to each integration, or should the admin app be able to change it?
- Is **iCal** good enough for Google Calendar in the MVP, or do we commit to OAuth2 now and build the shared OAuth service early?
- Should Discord's bot-only limitation be called out in the demo, or should we pick a different second service?

---

## References

- n8n: https://github.com/n8n-io/n8n · node docs: https://docs.n8n.io/integrations/creating-nodes/
- Activepieces: https://github.com/activepieces/activepieces · developer docs: https://www.activepieces.com/docs
- Home Assistant core: https://github.com/home-assistant/core · developer docs: https://developers.home-assistant.io/
  - Fetching data / coordinator: https://developers.home-assistant.io/docs/integration_fetching_data
  - Config flows: https://developers.home-assistant.io/docs/config_entries_config_flow_handler
  - Integration Quality Scale: https://developers.home-assistant.io/docs/core/integration-quality-scale/
