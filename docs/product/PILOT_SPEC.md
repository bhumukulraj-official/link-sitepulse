# Pilot specification — SitePulse

Status: **Proposed for client confirmation**. Price: **₹25,500**. Buyer: small web agency. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Small agencies learn about client-site outages from customers and manually check URLs. The buyer is one web-agency operator; the buyer pays the studio **₹25,500** and pays Telegram/hosting directly. Today the operator opens client URLs, records status manually and posts incident updates in chat. The job is to monitor up to 50 authorized public URLs every five minutes, record status/latency, alert Telegram after two consecutive failures and publish a public status page with manually confirmed incident text. The buyer can show clients a status page and an alert/incident trail. Success means F1–F4 pass, SSRF controls hold, the two-failure rule is exact and no SLA or unconfirmed incident publication is claimed.

Current cost baseline to confirm before M1: monitored URLs, manual check/incident minutes, incident frequency and current monitoring-tool spend. No numeric uptime, response-time or client-retention claim is made.

### Constraints and assumptions

One agency, up to 50 authorized public HTTP URLs, one five-minute scheduler, one Telegram destination and one production environment. No global probe network, guaranteed SLA, Lighthouse lab auditing or 24/7 response service. The client supplies URL authorization/SSRF controls, scheduler/worker capacity, timeout/latency thresholds, two-failure rule, Telegram destination, incident ownership and retention.

## 2. FRD-level behavior

### Roles and permissions

- **Agency operator:** authorizes/manages URLs, thresholds and Telegram destination, reviews failures, confirms/publishes incident text and resolves incidents.
- **Worker/service:** performs bounded HTTP checks, records status/latency, evaluates consecutive failures and sends Telegram alerts; cannot publish incident text or change URLs/thresholds.
- **Public status viewer:** sees only published status/incident fields; no target configuration, raw errors or alert administration.
- **Anonymous/public:** may view the public status page; no operator functions.

### F1 — Configure up to 50 authorized public URLs

- **Actor:** Agency operator.
- **Input:** URL, label, authorization confirmation and optional expected status/content rule.
- **Output:** `Monitor` in `active`/`disabled` with authorization record.
- **Validation:** maximum 50 active URLs, HTTP/HTTPS public host, no credentials/private-network/redirect targets and valid expected rule.
- **Empty state:** no monitors shows an empty list and an add-URL action.
- **Error state:** disallowed URL/authorization or limit exceeded leaves the monitor disabled and shows a retryable error.
- **Permission failure:** worker/public cannot add/approve URLs or read another agency's monitors.

### F2 — Check status and latency every five minutes

- **Actor:** Worker scheduler.
- **Input:** active monitor, five-minute schedule, timeout/latency thresholds and bounded HTTP response.
- **Output:** `Check` with status code/error, latency, timestamp and `healthy`/`suspect`/`down`/`recovering` evaluation.
- **Validation:** one run per monitor/schedule, approved timeout/method/headers, response size limits and SSRF/redirect checks; no page JavaScript or authenticated checks.
- **Empty state:** no checks shows a true empty history and the next scheduled run.
- **Error state:** DNS/timeout/TLS/HTTP failure records a failed check with sanitized evidence; scheduler overlap follows SP-02.
- **Permission failure:** worker cannot change monitor/threshold; public/cross-agency check access is denied.

### F3 — Notify Telegram after two consecutive failures

- **Actor:** Worker evaluates/sends; operator may retry under SP-05.
- **Input:** consecutive failure count, approved Telegram destination/template and idempotency key.
- **Output:** `Alert` in `queued`, `sent`, `delivered`, `failed` or `suppressed` with provider reference.
- **Validation:** exactly two consecutive failures under SP-04, one alert per incident/trigger and valid destination; recovery/reset follows SP-04.
- **Empty state:** fewer than two failures shows no alert and no fabricated notification.
- **Error state:** Telegram denial/timeout leaves `failed` with sanitized retry state and no false success.
- **Permission failure:** worker cannot change destination/thresholds; public/cross-agency alert access is denied.

### F4 — Publish public status with manually confirmed incident text

- **Actor:** Operator confirms/publishes; public views.
- **Input:** incident title/status/impact text, affected monitors, publish/resolve action and optional update.
- **Output:** `Incident` in `draft`, `published` or `resolved` with public status page and history.
- **Validation:** only operator-approved text/fields, valid monitor scope and version; no raw error/target secrets are exposed.
- **Empty state:** no incidents shows the approved all-operational/empty message, not a fabricated incident.
- **Error state:** publish failure leaves the prior public page unchanged and shows a retryable error.
- **Permission failure:** worker/public cannot publish/edit/resolve; cross-agency incident access is denied.

### State and action rules

Monitor health: `healthy → suspect → down → recovering → healthy`; incident: `draft → published → resolved`

- First failed check: `healthy → suspect`; second consecutive failure: `suspect → down` and one Telegram alert is queued under SP-04.
- A successful check after down: `down → recovering`; the approved number of successful checks returns `recovering → healthy` and may resolve/notify under SP-04.
- Each check is immutable and tied to monitor/schedule. Duplicate scheduler runs cannot create duplicate checks/alerts.
- Incident text is drafted/confirmed by the operator: `draft → published`; updates create versions; resolve: `published → resolved` with timestamp.
- Public status shows only published incident text and approved monitor labels; unconfirmed failures do not automatically publish an incident.
- Alert state is separate from health/incident state. Provider status never changes monitor health or public incident text.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| SP-01 | URL authorization, public-host/SSRF/redirect rules and expected status/content | Client agency operator + Studio lead | **Open — blocker** | M1; blocks F1/F2 |
| SP-02 | Five-minute scheduler, worker capacity, overlap, timeout and latency thresholds | Client agency operator + Studio lead | **Open — blocker** | M1; blocks F2 |
| SP-03 | Healthy/suspect/down/recovering transitions and success count to recover | Client agency operator | **Open — blocker** | M1; blocks F2/F3 |
| SP-04 | Two-failure alert rule, reset/dedup, recovery alert and incident trigger | Client agency operator | **Open — blocker** | M1; blocks F3 |
| SP-05 | Telegram bot/destination, template, credentials and retry | Client agency operator + provider | **Open — blocker** | M1; blocks F3 |
| SP-06 | Public status fields, incident ownership, publish/resolve and retention | Client agency operator | **Open — blocker** | M2; blocks F4 |
| SP-07 | Representative URLs/incidents, acceptance signatory and provider mode | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| SP-08 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved URL, scheduler, health, alert, Telegram, incident and acceptance-owner items must be closed before a development prompt is treated as build-ready.
