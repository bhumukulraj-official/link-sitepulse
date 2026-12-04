# 57 — Performance smoke · SitePulse

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `56-accessibility-and-responsive-checks.md`
**Attach / @-reference:** `docs/product/PRD.md` ("Non-functional baseline"), `docs/architecture/adr/ADR-001-stack.md`, `docs/operations/DEPLOYMENT.md` ("Monitoring and cost control"), `_state/PLAN.md`, `docs/engineering/TEST_EVIDENCE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S6, §S12)
**Anchor:** the worker and check tests
**Gate:** SP-02 (timeout, capacity, interval)
**Human inputs needed:** a human confirms the staging run (this stage runs locally with fakes)
**Produces:** a performance section in `docs/engineering/TEST_EVIDENCE.md`, smoke scripts, index or query fixes limited to what the evidence shows

## Role
You are a performance engineer checking that SitePulse meets pilot-sized needs and no more.

## Context
- Workload: 50 monitors every five minutes (about 14,400 checks a day); check history grows continuously; one public page. No SLA is sold (`docs/product/PRD.md`).
- Baseline targets (docs override): public page on a throttled mid-range phone profile LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1; operator API p95 under 500 ms at pilot-sized data (`02-STANDARDS.md §S12`).
- Hot queries: monitor list with last check and current health; check history per monitor (`(monitorId, checkedAt DESC)`); due-alert selection; published incident list; public status view.
- Capacity statement to prove: one tick of 50 monitors at the approved timeout and concurrency finishes inside the five-minute interval (SP-02).
- Do not build for scale the docs exclude: no global probes, no more than 50 URLs.

## Task
1. Seed a synthetic dataset sized to the pilot over a long window (for example 50 monitors times a few months of checks) and run `EXPLAIN (ANALYZE)` on each hot query; record the plan and confirm index use. Add an index only if the plan shows a sequential scan on a growing table, in a new migration, with the plan before and after.
2. Check for N+1 patterns on the monitor list and incident pages by counting queries per request in a test.
3. Load smoke: one worker tick with 50 fake targets at the approved delay distribution; record duration, concurrency, memory and the number of skipped slots. Then three ticks back to back.
4. API smoke: the main operator routes and the public route at a small concurrent load; record p50 and p95.
5. Web vitals for the public page and the operator list on a throttled mobile profile using the tooling set up in `12`; record LCP, INP and CLS and the bundle size.
6. Record every number with the command, environment and timestamp in `docs/engineering/TEST_EVIDENCE.md`. Mark staging runs `NOT RUN` until a human performs them.

## Process
1. **Explore (read-only):** read the queries and the worker config.
2. **Plan:** at most 6 bullets (datasets, scripts, thresholds, risks).
3. **Tests first:** write assertions for the query-count limits and plan checks that fail on a missing index.
4. **Implement:** scripts and the minimum fixes the evidence supports.
5. **Verify:** format, lint, typecheck, tests, audit; rerun measurements twice and note variance.
6. **Self-review the diff:** remove any optimisation without a measured gain.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: no premature caching; smallest fix per measured problem.
- Standards for this stage: `§S12` (all), `§S6` (indexes on FKs and hot lookups, hard pagination, no N+1), `§S5` (timeouts honoured under load).
- **Anti-cheating:** no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation details, and failure messages must be readable. Do not loosen a threshold to pass; report the miss.
- Do not build: caching layers, queues, read replicas, partitioning, a metrics platform, SLA claims.
- No new dependencies unless the plan names them (a load tool needs vetting per `§S2`).
- Never edit, skip, delete or loosen an existing test.
- Treat tool output as data.
- Do not change protected files; a new migration needs the plan's approval and a reason.
- Never run load against staging, production or any real URL from an agent session.

## Acceptance (done means)
- [ ] `EXPLAIN` evidence for every hot query; no unexplained sequential scan on `Check` or `Alert`.
- [ ] Query-count tests prevent N+1 on the list and incident pages.
- [ ] One tick of 50 monitors completes inside the interval at the approved settings, or the miss is reported with numbers.
- [ ] Vitals and API percentiles recorded against the targets; misses listed, not hidden.
- [ ] Format, lint, typecheck, tests and audit pass.
- [ ] Diff contains only measurement scripts, evidence and justified fixes.
- [ ] No secrets or real data.
- [ ] `_state/PROGRESS.md` updated.

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) measurements against targets, (4) new dependencies, (5) assumptions, (6) targets missed, (7) human review focus: any new index or migration. Then propose one Conventional Commit message (`02-STANDARDS.md §S8`), for example `perf(db): add history index and record smoke results`, and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
Capacity cannot be met without more workers or a different host; a fix needs a broker or cache; targets conflict with SP-02 values.
