> **Draft — 2026-11-17.** The design for M4 (GitHub integration), confirmed and reviewed in [#184](https://github.com/mosaic-device/mosaic/issues/184); built in #185–#191 and #193–#197. Later work: #192 (Re-run) and #198 (the other notifications). Replaces the GitHub parts of [[Backend Architecture & Webhooks]] (§3.2–3.4 and §4.6): Mosaic polls GitHub's notifications instead of receiving webhooks. Section 8 records what the spike confirmed.

This page says how the owner connects GitHub, how the server learns about activity, which activity becomes a notification on the device, which actions the owner can take from the device, and how the device shows all of it. How notifications travel to the device is in [[Notification Delivery Protocol]]; how the device navigates is in the [[Device Experience Spec]].

## 1. Summary

| Question | Decision |
| --- | --- |
| How the owner connects | GitHub's **device flow**: the admin app shows a code, the owner enters it on github.com |
| What they authorize | One **OAuth app** registered once under `mosaic-device`, shared by every Mosaic server |
| How events arrive | The server **polls the owner's GitHub notifications**, at the interval GitHub asks for (normally 60 s) |
| What notifies | **In M4:** review requests and failed CI. **Later (#198):** reviews and comments on the owner's PRs, mentions, merged/closed PRs, assignments |
| Actions | **In M4:** Approve on a review request. **Later (#192):** Re-run failed jobs on a failed build |
| Device | Notifications one at a time, oldest first; short plain text; action progress and result on the detail screen |

## 2. Why polling, not webhooks

| | Polling notifications (chosen) | GitHub App + webhooks |
| --- | --- | --- |
| Repos covered | Every repo where GitHub would notify the owner | Only repos where the app is installed, which needs repo or org admin |
| "Does this involve me?" | GitHub decides, and says why (`reason`) | We filter every event in the repo ourselves |
| Laptop or Funnel down | Nothing lost: the next poll catches up | GitHub doesn't retry; we'd have to find failed deliveries and redeliver them |
| Setup | One shared app; owner enters a code | Each server creates its own app, then installs it |
| Delay | Usually under 90 s (section 8) | Instant |
| Access | `repo` scope: all the owner's private repos | Only the permissions and repos chosen |
| CI | Only runs GitHub would notify the owner about | Every run |

Coverage and reliability decide whether Mosaic works at all; speed and narrow permissions decide how well. A delay of a minute or so fits the design principle that the device interrupts as little as possible. Home Assistant's GitHub integration works the same way (device flow, `cloud_polling`).

## 3. Connecting

**The OAuth app.** "Mosaic" is registered once under the `mosaic-device` org with device flow enabled and token expiry off. Its client ID, `Ov23liaLo1YOVwcpMwlM`, is part of the server's configuration and is safe to commit; its client secret isn't used and is never committed. It's free and needs no approval from GitHub. The app belongs to the org, and any org owner can manage it. Don't delete it: every Mosaic server depends on it.

**Connect.**

1. The owner chooses Connect GitHub in the admin app.
2. The server asks GitHub for a device code. The admin app shows the code, a link to `github.com/login/device`, and when the code expires.
3. The owner enters the code and approves "Mosaic" for the `repo` and `notifications` scopes. The connect screen says plainly that this lets Mosaic read and write their repositories, and that the token stays on their own server.
4. The server waits for approval at the interval GitHub gives, slows down when GitHub says so, and stops when the code expires or the owner cancels.
5. The server stores the token, encrypted and never logged or returned to the admin app, records the owner's GitHub login, and starts polling.

**Status.** The admin app shows one of: not connected; waiting for the code to be entered; connected as *login*; needs attention (GitHub rejected the token). Needs attention stops polling and tells the owner to reconnect.

**Disconnect.** The server revokes the token on GitHub with `POST /credentials/revoke`, which needs no client secret, deletes it, stops polling and drops GitHub notifications that haven't reached a device yet.

**One GitHub account per server**, matching the single owner.

**Shared with later integrations.** The four statuses, encrypted credential storage, and the admin app's Integrations page aren't specific to GitHub. M5's integration uses them as they are; only its connect step differs.

**What the owner may need to do on GitHub:**

- Organizations restrict OAuth apps by default. Until an org owner approves Mosaic for that org, its private repos' notifications don't reach Mosaic. Public and personal repos work regardless.
- Orgs that enforce SAML single sign-on need the owner to authorize the token for that org once.
- CI notifications only exist for workflow runs the owner triggered, and only if Actions notifications are on in their GitHub settings.

The admin app's connect screen links to this list.

## 4. Finding new activity

- The server asks for the owner's notifications **updated since shortly before its last check, read or unread**. The overlap matters: a notification can appear in the API a little after its own `updated_at`, so asking only for what's newer than the last check can miss it. Asking only for unread would miss anything the owner read on github.com between polls.
- It polls no faster than GitHub's `X-Poll-Interval`, and sends the last response's ETag in `If-None-Match`, so an unchanged inbox returns `304` and costs nothing. `If-Modified-Since` doesn't work here: GitHub returned a full response and counted the request.
- It backs off when GitHub rate-limits it or is unavailable, and never ignores a rate-limit response.
- **First connect starts from now.** Existing notifications never notify.
- **Activity older than 3 hours doesn't notify.** This covers catching up after the laptop was off without chiming about yesterday. A notification's `updated_at` is when GitHub updated the notification, not when the activity happened, so a review request's age comes from the pull request's timeline.
- A notification thread that updated usually means something new happened on it, but `updated_at` can change with no new activity. The server fetches the latest activity on that thread to find out what. Each activity notifies at most once, even across restarts and repeated polls: for a review request, that's the request event in the pull request's timeline.
- **A thread has only one `reason`, and later activity replaces it.** A review request followed by a mention becomes `mention`. For pull request threads, the server checks whether the owner's review is still requested rather than relying on `reason`.
- **One notification per thread per poll.** Several comments in one poll become one notification describing the latest.
- Mosaic **never changes GitHub's read state.**
- Requests stay well under the owner's 5,000-an-hour budget, which they share with their other tools: an empty poll is free and each new item costs a few requests.

## 5. What becomes a notification

`source` is always `GitHub`. Text is plain: Markdown, links, images and code blocks are removed and whitespace is collapsed. Titles fit the protocol's 127 bytes; text is cut at a word boundary to about 280 characters, so it fits the detail screen without scrolling. Both end with `…` when cut.

**M4 sends `review_requested` and failed `ci_activity`.** The other rows are #198, and Re-run is #192; they're specified here so that work is ready to pick up.

| GitHub reason | What happened | Title | Text | Priority | Action |
| --- | --- | --- | --- | --- | --- |
| `review_requested` | Someone asked the owner to review a PR | Review requested: *PR title* | *author* · *repo*#*n* | NORMAL | Approve |
| `author` + new review | Someone reviewed the owner's PR | Approved: *PR title* / Changes requested: *PR title* | *reviewer* · *repo*#*n*, then the start of the review comment | NORMAL | — |
| `comment`, or `author` + new comment | Someone commented on the owner's PR or issue | *person* commented on *title* | Start of the comment | NORMAL | — |
| `mention`, `team_mention` | The owner or their team was mentioned | *person* mentioned you in *title* | Start of the comment | NORMAL | — |
| `ci_activity`, failed | A workflow run the owner triggered failed | Build failed: *workflow* | *repo* · *branch* | HIGH | Re-run failed jobs (later, #192) |
| `state_change` on the owner's PR | Someone else merged or closed it | Merged: *PR title* / Closed: *PR title* | *person* · *repo*#*n* | NORMAL | — |
| `assign` | The owner was assigned an issue or PR | Assigned: *title* | *repo*#*n* | NORMAL | — |

- **A `ci_activity` notification has no link to its run.** The workflow, result and branch come from its title, such as "Test build workflow run failed for ci-failure branch". Other results, such as `queued`, also arrive as `ci_activity`, so the server checks for `failed`. Each failed run is its own notification.
- **Not sent:** `subscribed` (activity in repos the owner only watches), `manual`, `invitation`, `approval_requested`, `security_alert`, `security_advisory_credit`, `member_feature_requested`, `agent_session_finished`, and reasons GitHub adds later.
- **No "build passing again".**
- **Comments by bots don't notify.** Review requests from bots still do.
- The owner's own activity never notifies; GitHub doesn't create notifications for it.
- Failed CI is the only `HIGH`, so it is the only GitHub notification that will break through focus mode once focus mode exists.

Notifications are kept until a device confirms them and resent after it reconnects, as [[Notification Delivery Protocol]] §4 assigns to the producer.

## 6. Actions

| Action | Offered on | Needs confirmation | What the server does | Success shows |
| --- | --- | --- | --- | --- |
| Approve | Review requested | Yes: two presses within 10 s ([[Input Contract]]) | Submits an approving review as the owner | Approved ✓ |
| Re-run failed jobs (later, #192) | Build failed | No | Re-runs only the failed jobs of that run | Re-run started ✓ |

**Failures** come back with a short reason the device shows as is:

| Action | Reasons |
| --- | --- |
| Approve | PR already merged · PR closed · Review no longer requested |
| Re-run | Already running · Too old to re-run · No permission |
| Both | GitHub access lost: reconnect in admin · Couldn't reach GitHub |

- An action acts on GitHub's state **now**, not when the notification arrived. A notification seen hours later can still be acted on, and fails clearly if things changed.
- Approving a PR the owner already approved counts as success; it never adds a second review.
- A device can only act on its owner's notifications.
- One action at a time per notification; a repeated request never acts twice.
- A result that doesn't arrive in time is shown as a failure, never left spinning.
- In M4, "Build failed" has no action. Re-run (#192) needs the server to tell exactly which run failed.

## 7. On the device

These extend #112's incoming and detail screens.

**Several notifications.** They're shown one at a time, oldest first. The incoming screen shows "+N more" when others are waiting. Dismissing or finishing one opens the next; the lights stay blue until the last is handled. The waiting list is bounded and drops the oldest when full.

**Detail screen**, top to bottom: source and age ("GitHub · 4 min ago", age omitted until the clock is synced), title, text, actions, Back. Characters the fonts can't draw, such as emoji, show as a visible placeholder.

**Running an action:**

| Step | Button | Other feedback |
| --- | --- | --- |
| Focused | Approve | — |
| First press | Press again to confirm | Reverts after 10 s |
| Second press | Approving… | Can't be pressed; Back still works |
| Success | Approved ✓, disabled | Confirmation tone (the pairing tone) |
| Failure | Approve, with the reason underneath | No sound. The button stays available only if retrying could help ("Couldn't reach GitHub") |

- While offline or reconnecting, actions are dimmed with "Offline".
- Leaving with Back while an action is running lets it finish on the server; the device just doesn't show the result.
- No new light meanings; `HIGH` looks the same as `NORMAL` until focus mode exists.

## 8. Confirmed in a spike

Checked in #184 with Mosaic's own OAuth app. The responses are saved in the repository under `platform/tests/Mosaic.Server.Tests/GitHub/Responses`.

1. **Can a device flow token read the Notifications API?** Yes. A token with the `repo` and `notifications` scopes read the owner's notifications, including those from a private repository in `mosaic-device`. It has no expiry and no refresh token.
2. **How quickly do notifications appear?** They were measured at 20-25 seconds on average after the activity, for failed builds and other pull request and issue activity. Polling once a minute adds up to another minute.

Revoking a token without the client secret was also checked: GitHub accepted it with `202`, and the next request with that token returned `401`. GitHub's docs say the token's owner is notified, so the admin app should say so when disconnecting.

Later work has its own questions, answered when it starts:

- For #198: from a notification and a few follow-up requests, can the server tell an approval from a changes-requested review, and which comment is newest?
- For #192: from a `ci_activity` notification, can the server find exactly which workflow run failed?

### GitHub API calls

The requests the server needs, with GitHub's docs for each. Full reference: [GitHub REST API](https://docs.github.com/en/rest). Calls to `api.github.com` send `Authorization: Bearer <token>`, except revoking.

| Step | Request | What to know |
| --- | --- | --- |
| Get a code ([docs](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps#device-flow)) | `POST https://github.com/login/device/code` with `client_id` and `scope=repo notifications` | Send `Accept: application/json`. Returns the code, the link, the expiry (about 15 minutes) and the polling interval (5 s). |
| Wait for approval ([docs](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps#device-flow)) | `POST https://github.com/login/oauth/access_token` with `client_id`, `device_code` and `grant_type=urn:ietf:params:oauth:grant-type:device_code` | Send `Accept: application/json`. No client secret. Still waiting comes back as `200` with `error: authorization_pending`, so check the body, not the status. `slow_down` is from GitHub's docs; it wasn't seen in the spike. |
| Find out who connected ([docs](https://docs.github.com/en/rest/users/users#get-the-authenticated-user)) | `GET https://api.github.com/user` | `login` is the owner's GitHub login. |
| Poll ([docs](https://docs.github.com/en/rest/activity/notifications#list-notifications-for-the-authenticated-user)) | `GET https://api.github.com/notifications?all=true&since=<time>&per_page=50` with `If-None-Match: <ETag>` | `304` means nothing changed and is free. Wait for `X-Poll-Interval`. Follow the `Link` header for more pages. `401` means needs attention. |
| Review request details ([pull request](https://docs.github.com/en/rest/pulls/pulls#get-a-pull-request), [timeline](https://docs.github.com/en/rest/issues/timeline#list-timeline-events-for-an-issue)) | `GET https://api.github.com/repos/<owner>/<repo>/pulls/<n>` and `GET https://api.github.com/repos/<owner>/<repo>/issues/<n>/timeline` | `requested_reviewers` says whether the owner's review is still requested; the `review_requested` event says when it was requested. |
| Approve ([docs](https://docs.github.com/en/rest/pulls/reviews#create-a-review-for-a-pull-request)) | `POST https://api.github.com/repos/<owner>/<repo>/pulls/<n>/reviews` with `event: APPROVE` | Not tried in the spike. |
| Disconnect ([docs](https://docs.github.com/en/rest/credentials/revoke#revoke-a-list-of-credentials)) | `POST https://api.github.com/credentials/revoke` with `{"credentials": ["<token>"]}` | Send no `Authorization` header: GitHub's docs say authenticated requests get `403`. `202` means accepted. Limited to 60 requests an hour. |

## 9. Not in M4

- Notifications for reviews, comments, mentions, merged or closed PRs and assignments (#198).
- Re-run failed jobs (#192).
- Merge from the device: it can't be undone, and the device can't show the diff or checks.
- "Open in GitHub", through the desktop companion. A link field can be added to the notification later without breaking either side.
- An Activity list of past notifications, shared with M5's integration.
- Per-type notification settings, designed once both integrations exist.
- Home-screen GitHub summary and CI lights.

## 10. Review

- [ ] Backend reviewer: Dylan / @lewisengr
- [ ] Admin reviewer: @bridgerdavidson
- [ ] Firmware reviewer: @blakealmanza

## References

- Wiki: [[Notification Delivery Protocol]], [[Device Experience Spec]], [[Input Contract]], [[Feedback Language]], [[Backend Architecture & Webhooks]], [[Research on external service integration Platforms|Research on N8n, Home Assistant, Activepieces]].
- GitHub docs: [Notifications API](https://docs.github.com/en/rest/activity/notifications), [Device flow](https://docs.github.com/en/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps#device-flow), [REST rate limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api), [OAuth app access restrictions](https://docs.github.com/en/organizations/managing-oauth-access-to-your-organizations-data/about-oauth-app-access-restrictions).
- Home Assistant's GitHub integration: [config flow](https://github.com/home-assistant/core/blob/dev/homeassistant/components/github/config_flow.py) (device flow, `cloud_polling`).
