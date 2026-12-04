# PROGRESS — SitePulse

Build agents update this file at the end of every stage. Status values: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED by <ID>`. Case status values: `NOT RUN`, `PASS`, `FAIL`. Never write `PASS` without a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

## Prompts

| Prompt | Status | Commit | Notes |
|---|---|---|---|
| 10-discovery-spec-lock | NOT STARTED | | |
| 11-plan | NOT STARTED | | |
| 12-scaffold | NOT STARTED | | |
| 13-ci-guardrails | NOT STARTED | | |
| 14-data-model | NOT STARTED | | |
| 15-auth-permissions | NOT STARTED | | |
| 16-cross-cutting-foundations | NOT STARTED | | |
| 20-feature-F1-monitor-urls | NOT STARTED | | |
| 21-feature-F2-checks-and-health | NOT STARTED | | |
| 22-feature-F3-telegram-alerts | NOT STARTED | | |
| 23-feature-F4-public-status-incidents | NOT STARTED | | |
| 30-integration-monitored-targets | NOT STARTED | | |
| 31-integration-telegram | NOT STARTED | | |
| 35-background-work | NOT STARTED | | |
| 38-ui-states-and-a11y | NOT STARTED | | |
| 39-privacy-consent-retention | NOT STARTED | | |
| 50-unit-test-gap-pass | NOT STARTED | | |
| 51-integration-tests | NOT STARTED | | |
| 52-e2e-acceptance | NOT STARTED | | |
| 53-negative-security-privacy-tests | NOT STARTED | | |
| 54-concurrency-idempotency-resilience | NOT STARTED | | |
| 55-test-evidence-register | NOT STARTED | | |
| 56-accessibility-and-responsive-checks | NOT STARTED | | |
| 57-performance-smoke | NOT STARTED | | |
| 60-self-review-and-human-pass | NOT STARTED | | |
| 61-security-review | NOT STARTED | | |
| 62-independent-review | NOT STARTED | | |
| 63-supply-chain-and-license-audit | NOT STARTED | | |
| 70-deployment-staging | NOT STARTED | | |
| 71-backup-restore-runbook | NOT STARTED | | |
| 72-handover-docs | NOT STARTED | | |
| 73-release-gate-audit | NOT STARTED | | |

Utilities `90`–`93` are used on demand and are not tracked here. Skipped: `32`, `33`, `34`, `36` (see `00-PLAYBOOK.md` §8).

## Acceptance cases

IDs `SP-F*` come from `docs/engineering/TESTING_STRATEGY.md`. The other IDs are derived from its "Health, SSRF and alert checks" and "Security and operational checks" sections.

| Case | Owning prompt(s) | Level | Status |
|---|---|---|---|
| SP-F1-P | 20; E2E 52 | integration; e2e | NOT RUN |
| SP-F1-F | 14, 15, 20; E2E 52 | unit, integration | NOT RUN |
| SP-F2-P | 21, 35; E2E 52 | integration; e2e | NOT RUN |
| SP-F2-F | 21, 30, 15 | integration | NOT RUN |
| SP-F3-P | 22, 31; E2E 52 | integration; e2e | NOT RUN |
| SP-F3-F | 22, 31 | integration | NOT RUN |
| SP-F4-P | 23; E2E 52 | integration; e2e | NOT RUN |
| SP-F4-F | 23, 53 | integration | NOT RUN |
| SP-H-01 | 21, 23, 50 | unit | NOT RUN |
| SP-H-02 | 21, 50, 54 | unit, integration | NOT RUN |
| SP-H-03 | 21, 22 | unit, integration | NOT RUN |
| SP-H-04 | 22 | integration | NOT RUN |
| SP-H-05 | 21, 22 | unit, integration | NOT RUN |
| SP-H-06 | 21, 50 | unit | NOT RUN |
| SP-H-07 | 22, 54 | unit, integration | NOT RUN |
| SP-S-01 | 20, 30, 53 | unit, integration | NOT RUN |
| SP-S-02 | 30, 53 | integration | NOT RUN |
| SP-S-03 | 30, 53 | integration | NOT RUN |
| SP-S-04 | 20, 30, 53 | unit | NOT RUN |
| SP-S-05 | 30 | integration | NOT RUN |
| SP-S-06 | 30 | integration | NOT RUN |
| SP-S-07 | 30 | integration | NOT RUN |
| SP-R-01 | 16, 21, 35, 54 | unit, integration | NOT RUN |
| SP-R-02 | 22, 31, 54 | integration | NOT RUN |
| SP-SEC-01 | 23, 53; E2E 52 | integration; e2e | NOT RUN |
| SP-SEC-02 | 15, 53 | integration | NOT RUN |
| SP-SEC-03 | 16, 31, 39, 53 | integration | NOT RUN |
| SP-SEC-04 | 39 | integration | NOT RUN |
| SP-OPS-01 | 70 | manual and scripted | NOT RUN |
| SP-OPS-02 | 71 | manual and scripted | NOT RUN |
| SP-OPS-03 | 70 | manual and scripted | NOT RUN |

## Open decisions status
Mirrors `_state/SPEC-LOCK.md` once `10` has run. Initial state: SP-01 … SP-08 and GAP-01 … GAP-12 are all `OPEN`.

## Review log
(Filled by `60`.)

## Decisions and deviations
(Empty. Add one line per approved deviation with an ADR reference.)
