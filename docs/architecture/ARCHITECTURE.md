# Architecture — SitePulse

Status: proposed minimal design for the ₹25,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with a bounded scheduled HTTP worker.** Modules: agency identity/URL authorization → five-minute monitor scheduler → SSRF-safe status/latency checks → health/consecutive-failure evaluation → Telegram alert → operator incident draft/publish → public status page → audit. Every mutation passes server-side validation and agency-scope authorization. No global probes, Lighthouse lab, authenticated checks or 24/7 response module exists.

Data flow: authorized public URL → scheduled bounded check → immutable status/latency → health transition → two-failure Telegram alert → operator-confirmed incident text → public status. Checks/alerts are queued/idempotent; incident publishing is synchronous and versioned. Provider failure leaves retryable state and never false success or auto-published incidents.

## Conceptual data model and access

- `Monitor(id,businessId,url,label,status,authorization,expectedRule,version)` — Operator read/write/authorize/disable; Worker read active; Public read approved label/status only.
- `Check(id,monitorId,scheduleVersion,statusCode,latencyMs,result,sanitizedError,healthState,checkedAt)` — Operator read; Worker create; Public read only approved aggregate/status. Unique monitor + schedule version.
- `Alert(id,monitorId,healthEpisode,ruleVersion,idempotencyKey,providerReference,status,sanitizedError,nextAttemptAt)` — Operator read/retry; Worker create/update. Unique idempotency key.
- `Incident(id,businessId,title,status,currentVersion,createdBy,publishedAt,resolvedAt)` — Operator read/write/publish/resolve; Public read published only; Worker read.
- `IncidentUpdate(id,incidentId,version,publicText,affectedMonitors,createdBy,createdAt)` — Operator read/create; Public read published versions; Worker read.
- `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)` — Worker create; unique provider event ID.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact target/Telegram secrets.

All entities carry stable IDs, business scope and created/updated timestamps. The 50-active-monitor limit is enforced. Checks are immutable and schedule-unique. Public incident text is separate from raw errors. Exact constraints/retention are implemented after SP-01 to SP-07 close.

## State flow and invariants

Monitor health: `healthy → suspect → down → recovering → healthy`; incident: `draft → published → resolved`

- First failed check: `healthy → suspect`; second consecutive failure: `suspect → down` and one Telegram alert is queued under SP-04.
- A successful check after down: `down → recovering`; the approved number of successful checks returns `recovering → healthy` and may resolve/notify under SP-04.
- Each check is immutable and tied to monitor/schedule. Duplicate scheduler runs cannot create duplicate checks/alerts.
- Incident text is drafted/confirmed by the operator: `draft → published`; updates create versions; resolve: `published → resolved` with timestamp.
- Public status shows only published incident text and approved monitor labels; unconfirmed failures do not automatically publish an incident.
- Alert state is separate from health/incident state. Provider status never changes monitor health or public incident text.

Reject invalid transitions and stale versions. A failed check/alert/publish leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Single-agency scope. Every monitor, check, alert and incident query checks agency ownership; public routes expose only approved status/incident fields.
- Use one maintained operator auth mechanism with secure sessions. Worker may check/evaluate/alert but cannot publish incidents or change targets/thresholds. Public cannot access raw errors or configuration.
- Allow only authorized public HTTP/HTTPS URLs. Validate DNS/IP, block private networks, revalidate redirects, limit methods/headers/size/time and do not execute page JavaScript.
- Store Telegram credentials server-side and rotate at handover. Record audit for monitor, check, alert, incident and denied attempts. Keep raw errors/response bodies out of public pages/logs.
- Use test URLs/Telegram destination until production approval. Agree retention/backup and incident ownership before live monitoring.

## Product-specific safety / design decisions

- Only up to 50 authorized public URLs are checked; private/authenticated targets are unsupported.
- Exactly two consecutive failures trigger one alert; scheduler/provider retries are idempotent.
- Public incidents require operator-confirmed text; a failed check does not auto-publish an incident.
- No SLA, global-probe, Lighthouse or 24/7 response claim is made.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
