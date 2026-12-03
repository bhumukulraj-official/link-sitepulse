# Integration contract — Telegram and monitored HTTP targets (SitePulse)

Status: **proposed; Telegram destination and URL authorization not yet confirmed**. Owner: Client agency operator + Studio lead. Close SP-01/SP-05 before build.

| Item | Contract |
|---|---|
| Provider / direction | Telegram Bot API for outbound alerts and optional delivery response; monitored URLs are separate outbound HTTP GET/HEAD checks. No writes to monitored targets. |
| Sandbox vs live | Telegram test bot/chat and approved test URLs first; live only after client approval and URL authorization. |
| Credentials / scopes | Server-side Telegram bot token reference with minimum send permission; rotate at handover. No target credentials are used. |
| Callback | Telegram webhook is not required for basic send; if used, verify the approved secret token and persist update ID before acknowledging. |
| Idempotency | Unique monitor + incident/health episode + alert rule key; scheduler/retry cannot send duplicate two-failure alerts. |
| Failure / timeout | Telegram denial/timeout leaves `failed` with sanitized retry state and no false success. Target DNS/TLS/timeout/HTTP failures create failed checks with sanitized evidence. |
| Retry | Bounded backoff for transient Telegram/target failures; permanent failures stop for operator review. Manual alert retry reuses the same key. |
| Target access | Only authorized public HTTP/HTTPS URLs; DNS/private-network checks, redirect revalidation, method/header/size/time limits and no page JavaScript/authenticated checks. |
| Data limits | Store status/latency/timestamp/sanitized error and approved public labels; no full response bodies, target secrets or unnecessary personal data. |
