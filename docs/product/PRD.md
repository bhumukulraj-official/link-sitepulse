# Product requirements — SitePulse

Status: proposed for client confirmation. Budget envelope: ₹25,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Small agencies learn about client-site outages from customers and manually check URLs. The buyer is one web-agency operator; the buyer pays the studio **₹25,500** and pays Telegram/hosting directly. Today the operator opens client URLs, records status manually and posts incident updates in chat. The job is to monitor up to 50 authorized public URLs every five minutes, record status/latency, alert Telegram after two consecutive failures and publish a public status page with manually confirmed incident text. The buyer can show clients a status page and an alert/incident trail.

## Users and intended result

- **Agency operator:** authorizes/manages URLs, thresholds and Telegram destination, reviews failures, confirms/publishes incident text and resolves incidents.
- **Worker/service:** performs bounded HTTP checks, records status/latency, evaluates consecutive failures and sends Telegram alerts; cannot publish incidents or change configuration.
- **Public status viewer:** sees only published status/incident fields; no target configuration, raw errors or alert administration.
- **Anonymous/public:** may view the public status page; no operator functions. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Configure up to 50 authorized public HTTP/HTTPS URLs with SSRF/redirect controls and authorization records.
2. **F2:** Check status and latency every five minutes with bounded requests and health states.
3. **F3:** Notify one Telegram destination after exactly two consecutive failures with idempotent retry and recovery/reset rules.
4. **F4:** Show a public status page with manually confirmed, versioned incident text and approved monitor labels only.

## Main user journey

The operator authorizes URLs and thresholds. The worker checks every five minutes and records status/latency. The first failure marks suspect, the second consecutive failure marks down and sends one Telegram alert. Recovery follows the approved success count. The operator separately confirms/publishes incident text; failed checks never auto-publish an incident.

Domain lifecycle proposal: health `healthy → suspect → down → recovering → healthy`; incident `draft → published → resolved`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove the 50-URL boundary, SSRF/private-network/redirect controls, scheduler deduplication, exact two-failure/recovery behavior and idempotent Telegram alerts.
- Prove public users see only approved status/incident fields and worker/public cannot publish incidents or change configuration.
- No global probe network, guaranteed SLA, Lighthouse lab auditing or 24/7 response claim. Agree numeric targets using authorized URLs before acceptance.

## Dependencies and launch constraints

- The client supplies URL authorization/SSRF controls, scheduler/worker capacity, timeout/latency thresholds, two-failure rule, Telegram destination, incident ownership and retention (`PILOT_SPEC.md` §3).
- One agency, up to 50 authorized public HTTP URLs, one five-minute scheduler, one Telegram destination and one production environment.
- No global probe network, guaranteed SLA, Lighthouse lab auditing or 24/7 response service.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged operator access, outbound host allowlisting with private-network blocking, bounded check size/timeouts, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable status/incident screens. Baseline workload is 50 URLs every five minutes, not a global monitoring network. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. SP-01 through SP-07 are unresolved build/acceptance blockers; SP-08 is a commercial gate.
