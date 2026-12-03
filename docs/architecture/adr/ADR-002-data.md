# ADR-002 — PostgreSQL for monitors, checks, alerts and incidents

- **Status:** Accepted
- **Context:** Checks must be ordered and deduplicated, two consecutive failures must be exact, and public incidents must be versioned separately from raw failures.
- **Decision:** Use PostgreSQL for `Monitor`, `Check`, `Alert`, `Incident`, `IncidentUpdate`, `ProviderEvent` and `AuditEntry`. Enforce the 50-monitor limit, unique monitor + schedule version check, health/version guards and unique alert idempotency keys. Store public incident text separately from raw check errors.
- **Consequences:** Health and incident evidence is reproducible and public data is minimized. The client must approve retention and thresholds. Exact constraints/indexes are set after SP-01 to SP-06 close.
