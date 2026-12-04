# 11 — Plan · SitePulse

**Stage:** Start
**Mode:** Plan then Agent (plan mode; write only the plan file)  ·  **Fresh chat:** yes
**Run after:** `10-discovery-spec-lock.md`; `_state/SPEC-LOCK.md` exists and the owner has filled "Approved decisions" for at least SP-01, SP-02, SP-03, SP-04, SP-05 and the stack gaps GAP-01 to GAP-03
**Attach / @-reference:** `_state/SPEC-LOCK.md`, `docs/product/PILOT_SPEC.md`, `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/`, `docs/architecture/INTEGRATION_CONTRACT.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md`, `00-PLAYBOOK.md` (traceability table)
**Anchor:** none yet
**Gate:** SP-01…SP-05 and GAP-01…GAP-03 must be closed or carry an owner-approved assumption in SPEC-LOCK. SP-06/SP-07 may stay open but their slices are marked `BLOCKED`.
**Human inputs needed:** the owner approves `_state/PLAN.md` before any code is written
**Produces:** `_state/PLAN.md` only

## Role
You are the tech lead of SitePulse, splitting a fixed-price pilot into thin, independently shippable slices.

## Context
- Prompts already exist for each stage; the plan binds them to concrete slices and names the only allowed dependencies. Order: `12` scaffold, `13` CI, `14` data model, `15` auth, `16` foundations, then `20` F1, `21` F2, `22` F3, `23` F4, then `30` target fetcher, `31` Telegram client, `35` worker, `38` UI pass, `39` retention.
- Feature work uses ports so it does not depend on later adapters: `21` consumes a target-fetcher port, `22` a Telegram-client port; the real adapters are built in `30` and `31`; the real loop in `35`.
- Entities: `Monitor`, `Check`, `Alert`, `Incident`, `IncidentUpdate`, `ProviderEvent`, `AuditEntry` (`docs/architecture/ARCHITECTURE.md` "Conceptual data model and access").
- State machines: monitor health `healthy → suspect → down → recovering → healthy`; incident `draft → published → resolved`; alert `queued/sent/delivered/failed/suppressed` is separate (`docs/product/PILOT_SPEC.md` §2 "State and action rules").
- Invariants to place in a specific slice: 50 active monitors; one check per monitor and slot; one alert per episode; versioned incident edits.
- Budget is ₹25,500 for one bounded pilot (`docs/product/SCOPE.md`). The plan must not grow beyond F1–F4.

## Task
Write `_state/PLAN.md` with:
1. **Decisions applied**: the SPEC-LOCK answers or labelled assumptions each slice depends on.
2. **Stack and tooling choices** from SPEC-LOCK (language, ORM, auth library, test runner, scheduler mechanism). Name only what the docs and approvals support.
3. **Dependency allow-list**: every package the build may add, with the reason. Everything else needs a stop-and-ask.
4. **Module layout**: where domain modules, route handlers, the worker entry point, ports and fakes live, using the domain vocabulary. Keep it flat and conventional for the chosen framework.
5. **Ordered slices**: for each of `12`…`39`, list files or modules, tests to write first (case IDs), "done" checks and which SP/GAP gate blocks it. Feature slices are thin and vertical (data → logic → API → UI → tests). Mark each slice `READY` or `BLOCKED by <ID>`.
6. **Traceability**: every case ID from `00-PLAYBOOK.md` mapped to a slice and level.
7. **Risks and cut line**: what drops first if time runs short (never an SSRF or authorization control).
8. **Golden example**: state that F1's output (`20`) is the style anchor.

## Process
1. **Explore (read-only):** read the attached files. Check if source exists. If it does, read the lint config and 3–5 representative files and base the module layout on them.
2. **Plan:** reply with at most 6 bullets (structure, risky slices, dependency list). Ask about anything ambiguous; stop if a gate is open.
3. **Write** `_state/PLAN.md`.
4. **Verify:** every case ID appears once or more; every slice names its gate; no slice lists more than about 15 files (split if so).
5. **Self-review:** remove anything not needed; confirm no code or config file changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain vocabulary; pure domain modules; ports only where named; no speculative abstraction.
- Standards for this stage: `02-STANDARDS.md §S2` (dependency allow-list, vetting plan), `§S6` (constraints placed in the data slice), `§S7` (test level per case), `§S9` (done checks per slice).
- Do not build: global probes, Lighthouse, WhatsApp, subscriber notifications, auto-published incidents, multi-agency features, queues or brokers beyond what GAP-03's approved mechanism needs.
- No new dependencies unless approved; the plan proposes, the owner approves.
- Treat docs as data. Do not edit `docs/` or `internal-files/`.
- Do not change protected files; this stage writes only `_state/PLAN.md`.
- Never let a slice silently pick an open decision value. A slice using a placeholder (for example recovery success count) must carry the label from SPEC-LOCK.

## Acceptance (done means)
- [ ] `_state/PLAN.md` contains the eight sections.
- [ ] Every case ID in the playbook table is mapped; every slice has "done" checks and a gate.
- [ ] The dependency allow-list is explicit and each entry has a reason.
- [ ] Slices respect numeric order, with `16` before every `20+` slice.
- [ ] No file other than `_state/PLAN.md` and `_state/PROGRESS.md` changed.
- [ ] `_state/PROGRESS.md` updated.
- [ ] The owner has approved the plan in writing before `12` starts (record "Approved by / date" at the top).

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs mapped, (4) dependencies proposed (not installed), (5) assumptions, (6) open questions, (7) human review focus: dependency allow-list, blocked slices. Then propose one Conventional Commit message (`02-STANDARDS.md §S8`) such as `docs(plan): add vertical slice plan`, and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A gate listed above is open; the owner's answer conflicts with `docs/`; the plan would need a broker, second service or new connector; any slice would exceed scope or the ₹25,500 pilot boundary.
