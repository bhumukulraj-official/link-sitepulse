# Handover — SitePulse

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹25,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for authorized URLs, scheduled checks, Telegram alerts and public status/incidents |
| Live/staging application and worker | Not deployed | HTTPS URL, operator/public access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Telegram bot/destination | Not configured | Client-owned bot/destination, test evidence and rotated token |
| Public status/incident configuration | Not configured | Public fields, incident owner/publish/resolve and retention |
| Operational transfer | Not performed | Commands, scheduler/worker, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named agency operator/owner signatory and approval date |

## Product-specific artifacts to verify

- Up to 50 authorized URLs with public-host/SSRF/redirect rules and expected status/content; private/unauthorized targets are denied.
- Five-minute scheduler with worker capacity/overlap/timeout/latency thresholds and status/latency evidence.
- Healthy/suspect/down/recovering transitions and success count to recover.
- Two-failure Telegram alert with reset/dedup, recovery alert and incident trigger; retry evidence shows no duplicate alert.
- Public status page with approved fields and operator-confirmed incident text/publish/resolve; no global probes, Lighthouse or 24/7 response claim.

## Open integration/compliance gates

- SP-01: URL authorization, public-host/SSRF/redirect rules and expected status/content — Client agency operator + Studio lead — **Open — blocker**.
- SP-02: five-minute scheduler, worker capacity, overlap, timeout and latency thresholds — Client agency operator + Studio lead — **Open — blocker**.
- SP-03: healthy/suspect/down/recovering transitions and success count to recover — Client agency operator — **Open — blocker**.
- SP-04: two-failure alert rule, reset/dedup, recovery alert and incident trigger — Client agency operator — **Open — blocker**.
- SP-05: Telegram bot/destination, template, credentials and retry — Client agency operator + provider — **Open — blocker**.
- SP-06: public status fields, incident ownership, publish/resolve and retention — Client agency operator — **Open — blocker**.
- SP-07: representative URLs/incidents, acceptance signatory and provider mode — Client owner — **Open — blocker**.
- SP-08: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, scheduler/worker configuration, redacted `.env.example`, migrations, monitor/alert/incident rule versions, synthetic fixtures, status/alert samples and known limitations. Invite the client to its own hosting and Telegram destination rather than emailing passwords. Rotate temporary Telegram/session secrets and remove developer access only after the client verifies checks, alerts, public status and restore. Confirm URL/check/alert/incident/status export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, Telegram test/live mode, URL/check/alert/incident IDs, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed SitePulse authorized-URL monitoring pilot for one agency**. Do not call it built, globally probed or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed URL/incident data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm URL authorization/scheduler/health/alert/Telegram/public-status rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
