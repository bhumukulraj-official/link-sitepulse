# ADR-003 — Agency operator and public status-viewer authorization

- **Status:** Accepted
- **Context:** Operators manage targets/alerts/incidents, while the public may only see approved status/incident fields. Raw target errors and Telegram configuration are private.
- **Decision:** Use one maintained operator authentication mechanism with secure sessions and agency-scoped authorization. Worker may check/evaluate/alert but cannot publish incidents or change targets/thresholds. Public routes expose only published incident text and approved monitor labels/status. Every monitor/check/alert query checks agency ownership; anonymous operator access is denied.
- **Consequences:** No public target configuration or raw error access is built. The client must own operator offboarding and Telegram credentials. Multi-client or subscriber features need a new ADR and price.
