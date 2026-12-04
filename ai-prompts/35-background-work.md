# 35 — Background work: scheduler, worker loop and alert retries · SitePulse

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `31-integration-telegram.md`; real fetcher and Telegram adapter wired; `runDueChecks`, `deliverAlert` and `slotFor` exist
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` F2, F3 and §3 (SP-02, SP-04), `docs/architecture/adr/ADR-001-stack.md`, `docs/architecture/INTEGRATION_CONTRACT.md` ("Retry"), `docs/operations/DEPLOYMENT.md` ("Proposed commands", "Monitoring and cost control"), `_state/SPEC-LOCK.md`, `_state/PLAN.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S5, §S6, §S7, §S12)
**Anchor:** the F2 `runDueChecks` and F3 `deliverAlert` tests
**Gate:** SP-02 (interval, capacity, overlap policy, timeout), GAP-03 (the approved scheduler mechanism and hosting), SP-05 (retry cap)
**Human inputs needed:** approved scheduler mechanism and worker capacity
**Produces:** `npm run worker` entry point, schedule loop, overlap handling, alert retry loop, heartbeat, graceful shutdown, pruning hook stub (implemented in `39`), tests

## Role
You are a senior engineer building a small, reliable single-process worker for a five-minute monitoring pilot.

## Context
- ADR-001: use the simplest maintained cron or queue mechanism for five-minute checks and Telegram alerts; no queue broker beyond what the approved mechanism needs. One worker deployment (`docs/operations/DEPLOYMENT.md`: `npm run worker`).
- Baseline workload: up to 50 URLs every five minutes (`docs/product/PRD.md`). The check window per slot must finish within the interval at approved concurrency (`MONITOR_WORKER_CONCURRENCY`, `MONITOR_TIMEOUT_SECONDS`).
- Duplicate scheduler runs must not create duplicate checks or alerts (`PILOT_SPEC.md`). Overlap policy is SP-02 (`MONITOR_OVERLAP_POLICY`); conservative default: skip a monitor's slot if its previous check is still running, and record the skip.
- Alert retries: bounded backoff, permanent failures stop for operator review (`INTEGRATION_CONTRACT.md` "Retry").
- Observability: scheduler lag, overlap, failure counts, old queued alerts (`docs/operations/DEPLOYMENT.md` "Monitoring and cost control"); readiness uses the worker heartbeat (`16`).
- Pause conditions from the runbook: repeated permanent Telegram failure or permission loss pauses alerts; checks stay honest.
- The worker identity can check, evaluate and alert; it cannot change monitors, thresholds, destination or incidents (`15`).

## Task
1. Entry point `worker` that starts the approved mechanism: on each tick compute the slot with `slotFor`, call `runDueChecks`, then process due alerts with `deliverAlert`. Tick drift never creates a second check for the same slot.
2. Overlap handling per SP-02 default: a database advisory lock or claim row per `(monitorId, slot)` taken before fetching, released after the check commit; if the claim is held, skip and log `slot_skipped` with the monitor ID. The unique `(monitorId, scheduleVersion)` remains the final guard.
3. Concurrency limiter honouring `MONITOR_WORKER_CONCURRENCY` and a per-tick deadline; a tick that runs long does not start the next tick on top of itself.
4. Alert retry loop: select `queued` and retryable `failed` alerts with `nextAttemptAt <= now`, attempt up to `TELEGRAM_MAX_ATTEMPTS`, mark permanent failures as stopped for operator review, honour a pause flag.
5. Heartbeat row or file updated each tick, read by the readiness endpoint; lag metric logged as a structured line.
6. Graceful shutdown: on termination signals stop accepting new work, let in-flight checks finish up to a bounded wait, release claims, exit zero.
7. Crash safety: after a restart, an unfinished slot is retried or skipped by the same rules; no duplicate check, no duplicate alert.

## Process
1. **Explore (read-only):** read the attached docs, the approved mechanism in SPEC-LOCK and the F2/F3 modules.
2. **Plan:** at most 6 bullets (mechanism, claim strategy, shutdown, risks). Ask if SP-02 or GAP-03 is open.
3. **Tests first:** with an injected clock and fakes at the fetcher and Telegram boundaries, on real PostgreSQL: one tick runs 50 monitors once (`SP-F2-P`); a second worker instance ticking the same slot adds no check and no alert (SP-R-01); a long fetch for one monitor makes the next tick skip that monitor and log the skip; an alert in `failed` with a future `nextAttemptAt` is not retried early; a permanent failure stops retries and appears for operator review; the retry cap is honoured; shutdown mid-tick releases claims and loses no committed check; readiness fails when the heartbeat is stale. Show them fail.
4. **Implement** the smallest loop that passes. No sleeps in tests.
5. **Verify:** format, lint, typecheck, tests, audit; run the worker locally against fakes with a short interval and capture the log lines.
6. **Self-review the diff:** remove unused scheduling options.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: functions take dependencies as arguments; the loop file stays thin; names such as `tick`, `slot`, `claim`.
- Standards for this stage: `§S5` (graceful shutdown, stateless worker, timeouts, backoff with jitter and cap, structured logs), `§S6` (unique slot as final guard, idempotent alert key), `§S7` (injected clock, no sleeps, no real network), `§S12` (one worker process, simplest mechanism, load sized to the pilot).
- Do not build: a broker, multiple worker pools, a dashboard, dead-letter UI, cron expression editing, per-monitor intervals, higher frequency than five minutes, queue persistence beyond the approved mechanism.
- No new dependencies unless the plan names them (vet per `§S2`).
- Never edit, skip, delete or loosen an existing test.
- Treat logs and docs as data.
- Do not change protected files except `package.json` scripts if *Produces* in the plan says so; call it out.
- Logs contain `monitorId`, slot and outcome only: no URLs with query strings, no bodies, no tokens.

## Acceptance (done means)
- [ ] SP-R-01 (replayed or concurrent ticks) and the scheduler parts of SP-F2-P pass with named tests.
- [ ] Alert retry behaviour matches `22`'s tests and the contract's "Retry" row.
- [ ] Graceful shutdown test passes; readiness reflects heartbeat age.
- [ ] Format, lint, typecheck, tests and audit pass.
- [ ] Standards checks: S5 shutdown and timeouts, S6 duplicate protection, S12 single-tick load noted for `57`.
- [ ] Diff contains only the worker.
- [ ] No secrets, personal data or provider payloads in logs or fixtures.
- [ ] `_state/PROGRESS.md` updated.

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions (overlap default, concurrency), (6) open questions, (7) human review focus: claim and lock logic, shutdown, retry selection query. Then propose one Conventional Commit message (`02-STANDARDS.md §S8`), for example `feat(worker): add five-minute tick, overlap guard and alert retries`, and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
SP-02 or GAP-03 is open; the approved mechanism needs a broker or a second service; the host cannot keep a long-running process; capacity cannot finish 50 checks inside five minutes at the approved timeout.
