# Deployment, integrations and operations — SitePulse

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, Telegram bot, database or production URL exists yet. Runtime: one Next.js full-stack application with a bounded scheduled HTTP worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS and controlled outbound HTTP, one PostgreSQL database and private incident/export storage if used.
- One approved Telegram bot/destination with credentials/template/retry (SP-05). Client agency operator/studio lead supplies URL authorization/public-host/SSRF/redirect/expected status/content rules (SP-01), five-minute scheduler/worker capacity/overlap/timeout/latency thresholds (SP-02), healthy/suspect/down/recovering transitions/recovery count (SP-03), two-failure alert/reset/dedup/recovery alert/incident trigger (SP-04), public status fields/incident ownership/publish/resolve/retention (SP-06), representative URLs/incidents and acceptance signatory.
- The client pays Telegram/hosting and related fees directly. No global probe network, Lighthouse lab, authenticated checks or 24/7 response service is required.

## Provider-specific readiness

Close SP-01 to SP-06 before activation. Verify `../architecture/INTEGRATION_CONTRACT.md` for Telegram and outbound HTTP target rules: authorized public URLs, SSRF/redirect blocking, scheduler capacity, two-failure alert, recovery and incident publish. A target/Telegram failure must leave honest health/alert state, not a fabricated outage resolution or delivery.

## Environment separation

Use separate synthetic development, staging and production agencies, databases, monitored URLs and Telegram destinations. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and agency/operator sessions.
- `MONITOR_URL_ALLOWLIST`, `MONITOR_URL_AUTHORIZATION`, `OUTBOUND_BLOCK_PRIVATE_NETWORKS=true`, `OUTBOUND_REDIRECT_POLICY`, `EXPECTED_STATUS_CONTENT` — SSRF-safe targets.
- `MONITOR_INTERVAL_SECONDS=300`, `MONITOR_WORKER_CONCURRENCY`, `MONITOR_TIMEOUT_SECONDS`, `LATENCY_THRESHOLD_MS`, `MONITOR_OVERLAP_POLICY` — scheduler/worker capacity.
- `HEALTH_TRANSITION_RULE`, `RECOVERY_SUCCESS_COUNT`, `FAILURE_ALERT_THRESHOLD=2`, `ALERT_RESET_RULE`, `RECOVERY_ALERT_RULE`, `INCIDENT_TRIGGER_RULE` — health/alert behavior.
- `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `TELEGRAM_TEMPLATE`, `TELEGRAM_MAX_ATTEMPTS` — approved alert path.
- `PUBLIC_STATUS_FIELDS`, `INCIDENT_OWNER`, `INCIDENT_PUBLISH_RULE`, `INCIDENT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — public status, retention and sanitized logging.

Never commit monitored private URLs/credentials, Telegram tokens, incident payloads or session secrets. Use authorized synthetic URLs until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private incident/export storage if used. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed scheduler/worker with `npm run worker`. Configure the Telegram test destination. Run F1–F4 smoke and failure cases: unauthorized/private URL, redirect/SSRF attempt, timeout/latency, two-failure alert/recovery and unauthorized/failed incident publish.
4. Verify up to 50 authorized URLs at the approved five-minute schedule, status/latency evidence, health transitions, two-failure/reset/recovery alerts and public status with confirmed incident text. Replay checks/alerts and confirm no duplicate alert or false recovery; confirm public fields exclude private URL/incident data.
5. Deploy production only after client approval. Record version, migration, monitor/alert/incident versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client agency operator/technical contact owns database/incident backups, Telegram bot recovery and monitor/incident retention. Proposed baseline until SP-06/SP-07 close: daily encrypted PostgreSQL and private-incident backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. URL/check/alert/incident/status retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe scheduler lag/overlap, outbound check failures, health transition anomalies, Telegram failures/old jobs, public status errors, database health and backup age. Alert through one client-approved channel without monitored payloads/secrets. Track Telegram/hosting usage against the approved cap and pause checks/alerts on permission loss or repeated permanent failure.

## Minimal incident runbook

- **Telegram outage/expired token:** pause alerts, preserve queued notifications, rotate/re-authorize and replay idempotently; verify no duplicate alert and keep health checks honest.
- **False down/recovery or monitoring bug:** pause incident publication, preserve check/health evidence, correct thresholds/rules and reconcile affected URLs/incidents before resuming.
- **SSRF/target authorization incident:** stop outbound checks, preserve sanitized target evidence, tighten allowlist/redirect controls and notify the agency operator under the approved response process.
- **Bad deploy/migration:** stop scheduler/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
