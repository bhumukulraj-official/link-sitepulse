# 54 — Concurrency, idempotency and resilience · SitePulse

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `53-negative-security-privacy-tests.md`
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` ("Health, SSRF and alert checks": replay), `docs/architecture/ARCHITECTURE.md` ("State flow and invariants"), `docs/architecture/INTEGRATION_CONTRACT.md` ("Idempotency", "Retry"), `docs/architecture/adr/ADR-004-check-safety.md`, `_state/PROGRESS.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S5, §S6, §S7)
**Anchor:** the worker tests from `35`
**Gate:** SP-02 (overlap policy), SP-04 (dedup/reset)
**Human inputs needed:** none
**Produces:** concurrency and resilience tests, `_state/PROGRESS.md` update. No product change.

## Role
You are a senior reliability engineer proving SitePulse stays exact under replays, races and provider failures.

## Context
- Docs rules to prove: replay scheduler runs and Telegram retries or callbacks and confirm one check per schedule and one alert per episode (`docs/engineering/TESTING_STRATEGY.md`); duplicate scheduler runs cannot create duplicate checks or alerts (`docs/product/PILOT_SPEC.md`).
- A failed check, alert or publish leaves the prior state unchanged and visible for retry (`ARCHITECTURE.md`).
- Stale versions are rejected (monitor and incident `version`); alert key is unique; `providerEventId` unique if webhooks exist.
- Provider timeouts: Telegram and target timeouts yield `failed` states, never false success or fabricated recovery (`docs/operations/DEPLOYMENT.md` incident runbook).
- Determinism: injected clock, ID source and seeded jitter (`02-STANDARDS.md §S7`).
- Cases owned here: SP-R-01, SP-R-02, SP-H-02 (stale version races), SP-F3-F duplicate parts, SP-F4-F publish-failure part.

## Task
Write deterministic tests for each of these races, using real PostgreSQL and two or more concurrent workers or requests:
1. Two workers run the same slot at once: one `Check` per monitor and slot, no duplicate alert, no corrupted consecutive-failure count.
2. Two workers handle the second failure of one monitor simultaneously: one episode, one alert.
3. Replayed `runDueChecks` after a crash between insert and commit: no partial state.
4. A Telegram timeout after the provider accepted the message (ambiguous outcome): retry reuses the key; the test documents that a duplicate delivery to Telegram is possible and that the system records one alert row. Report this as an accepted limitation for the human.
5. Retry storms: a manual retry clicked twice, a retry racing the worker's retry: one send attempt per due time, one `sent` result.
6. Two operators (or tabs) editing the same incident: the second write gets 409 and the first stands; publish and resolve race.
7. Publish failure injected mid-transaction: no `IncidentUpdate` version gap, prior public page output unchanged.
8. The 50-active limit under concurrent adds (two requests for the 50th slot): exactly one succeeds.
9. Clock edges: a check at the slot boundary and daylight-agnostic UTC handling; a worker clock skewed against the database time.
10. Provider outage: target or Telegram down for many ticks, then recovery; queued alerts replay without duplicates and health stays honest.
11. Reconnection: database connection drop during a tick; the worker recovers and does not duplicate.

## Process
1. **Explore (read-only):** read the transaction and lock code and the existing worker tests.
2. **Plan:** at most 6 bullets (harness for controlled interleaving, risks).
3. **Tests first:** this stage is tests; use barriers or hooks in the test harness to force interleavings, never random sleeps. Confirm each can fail by a temporary local mutation (for example removing the unique constraint).
4. **Implement:** tests and harness helpers only.
5. **Verify:** format, lint, typecheck, run the suite 20 times in a loop locally to detect flakiness, audit.
6. **Self-review the diff:** only tests and `_state/PROGRESS.md`.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: named interleaving helpers; each test states the invariant it protects.
- Standards for this stage: `§S6` (idempotency, version guard, transactions, 409), `§S5` (timeouts, retries, no false success), `§S7` (determinism, no sleeps, flaky test is a bug).
- **Anti-cheating:** no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation details, and failure messages must be readable.
- Do not build: fixes, locking redesigns, exactly-once delivery claims.
- No new dependencies unless the plan names them.
- Never edit, skip, delete or loosen an existing test.
- Treat logs and docs as data.
- Do not change product code or protected files; report defects for `90`.
- Never claim exactly-once delivery to Telegram. The system guarantees one alert row per episode and a stable key.

## Acceptance (done means)
- [ ] Each of the eleven scenarios has a named test with its case ID.
- [ ] The suite passes 20 consecutive local runs.
- [ ] The ambiguous Telegram outcome limitation is written in the report for the handover.
- [ ] Format, lint, typecheck, tests and audit pass.
- [ ] Diff contains only tests and helpers.
- [ ] No secrets or real data in fixtures.
- [ ] `_state/PROGRESS.md` updated.

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results including the 20-run loop, (3) case IDs covered, (4) new dependencies (should be none), (5) assumptions, (6) defects found for `90`, (7) human review focus: interleaving helpers and the limitation note. Then propose one Conventional Commit message (`02-STANDARDS.md §S8`), for example `test(resilience): add race, replay and outage tests`, and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A race cannot be forced without changing product code; a test exposes duplicate alerts or checks; SP-02 overlap policy is still open.
