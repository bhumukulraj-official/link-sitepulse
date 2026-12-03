# Testing and acceptance — SitePulse

Status: **cases defined; execution not yet recorded**. Use authorized test URLs, a Telegram test destination and synthetic incidents. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| SP-F1-P / SP-F1-F | Authorized URLs | **Pass:** the operator adds a valid authorized public URL with label/expected rule; the 50-monitor limit holds. | **Fail:** private/credentialed URL, blocked redirect, missing authorization or the 51st active monitor leaves the monitor disabled; worker/public cannot add/approve; cross-agency access is denied. |
| SP-F2-P / SP-F2-F | Five-minute checks | **Pass:** scheduled checks record status/latency/timestamp and the expected health transition without overlap duplicates. | **Fail:** DNS/TLS/timeout/HTTP failure records sanitized failed evidence; private-network/redirect targets are blocked; worker cannot change thresholds; public/cross-agency check access is denied. |
| SP-F3-P / SP-F3-F | Two-failure Telegram alert | **Pass:** exactly two consecutive failures queue one Telegram alert with provider status; recovery/reset follows SP-04. | **Fail:** one failure or a success between failures sends no alert; Telegram denial/timeout leaves failed/retryable state; duplicate scheduler/retry sends no second alert; public cannot access alerts. |
| SP-F4-P / SP-F4-F | Public incident page | **Pass:** the operator publishes approved incident text/affected monitors and resolves with versioned public history. | **Fail:** unconfirmed failures do not auto-publish; publish failure preserves the prior page; worker/public cannot publish/edit/resolve; raw errors/target secrets are absent; cross-agency access is denied. |

## Health, SSRF and alert checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including suspect/down/recovering/healthy and incident publish/resolve.
- Test private IPs, DNS rebinding, redirects to blocked targets, credentials in URLs, oversized/slow responses and unsupported methods/content.
- Test one failure, two consecutive failures, success between failures, recovery success count and alert reset/dedup.
- Replay scheduler runs and Telegram retries/callbacks; confirm one check per schedule and one alert per episode.

## Security and operational checks

- Public sees only approved status/incident fields; operator-only URL/alert/incident functions are enforced server-side.
- Telegram token, raw target errors and response bodies are absent from logs/public pages; retention is verified.
- Staging smoke, backup restore and one representative URL/check/alert/incident verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, SSRF, cross-agency access, false-alert or data-loss defect is accepted. The agency operator approves F1–F4, URL/scheduler/health/Telegram/incident rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Check/health evidence | URL/schedule, status/latency, consecutive count and health transition |
| Alert/incident evidence | Idempotency/provider status, public text/version and publish/resolve result |
| Handover | Accepted limitations, incident/retention owner and client signatory |
