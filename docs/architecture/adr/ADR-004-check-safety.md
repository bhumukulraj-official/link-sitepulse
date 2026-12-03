# ADR-004 — Bounded SSRF-safe checks and exact two-failure alerts

- **Status:** Accepted
- **Context:** Outbound monitoring can be abused for SSRF, and scheduler/provider retries can duplicate checks or alerts.
- **Decision:** Check only authorized public HTTP/HTTPS URLs with DNS/IP validation, private-network blocking, redirect revalidation, method/header/size/time limits and no page JavaScript. Persist each scheduled check uniquely and evaluate health with version guards. Queue one Telegram alert only on the second consecutive failure under SP-04, with an idempotency key and provider status. Recovery follows the approved success count.
- **Consequences:** Checks and alerts are bounded and auditable, but private/authenticated targets are unsupported. The client must close URL/threshold/Telegram rules. Authenticated checks, global probes or browser audits require new scope and security review.
