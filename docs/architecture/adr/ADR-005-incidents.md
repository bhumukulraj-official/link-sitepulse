# ADR-005 — Manually confirmed public incidents

- **Status:** Accepted
- **Context:** A failed check does not prove a customer-impacting incident, and raw errors may contain sensitive target details.
- **Decision:** Keep incident drafting/publishing separate from health checks. An operator selects affected monitors, writes/approves public text and publishes/resolves with versioned updates. Public pages show only approved labels/status/incident text. Alerts may notify the operator but never auto-publish an incident.
- **Consequences:** Public communication is human-confirmed and auditable. The client must assign incident ownership and response expectations. Automated incident publication, subscriber notifications or SLA reporting requires new scope and review.
