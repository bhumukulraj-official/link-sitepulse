# 50 — Unit test gap pass · SitePulse

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `39-privacy-consent-retention.md`; all build prompts done; green test run
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md` §2 "State and action rules", `_state/PROGRESS.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7)
**Anchor:** the F1 `url-policy` tests and the F2 `evaluateHealth` tests
**Gate:** none new; SP-03/SP-04 placeholders keep their labels in tests
**Human inputs needed:** none
**Produces:** additional unit tests and a coverage-gap note in `_state/PROGRESS.md`. No product code change except a bug report.

## Role
You are a senior test engineer finding untested logic in SitePulse's pure domain modules.

## Context
- Pure modules: `url-policy` and IP classification (F1, `30`), `evaluateHealth` and `evaluateResponse` (F2), alert key, transitions and backoff (F3), incident transitions and `toPublicView` (F4), `slotFor` and version guard (`16`), prune selection (`39`), redaction (`16`).
- State machines: health `healthy → suspect → down → recovering → healthy`; incident `draft → published → resolved` (`docs/product/PILOT_SPEC.md`). Every legal and illegal transition needs a test.
- Cases owned at unit level: SP-H-01, SP-H-02, SP-H-03, SP-H-05, SP-H-06, SP-S-01, SP-S-04, the alert-key parts of SP-H-07.
- Fast: no network, no database, injected clock and resolver (`02-STANDARDS.md §S7`).

## Task
1. Run the coverage report and list uncovered branches in the pure modules above. Coverage finds gaps; it is not a target.
2. For each gap add a unit test of behaviour. Add boundary tests: 49/50/51 active monitors in the policy function, slot boundary at `:00` and one millisecond before, timeout exactly at threshold, recovery count exactly N and N−1, version equal and stale.
3. Add or extend property-based tests for health sequences and `toPublicView` field allow-listing if the stack's property library was approved in the plan.
4. Record in `_state/PROGRESS.md` which case IDs have unit coverage.
5. If a test reveals a defect, do not fix it here and do not mark the test as expected to fail. Keep the failing test on a branch note, report the defect with the failing test, and hand it to `90`.

## Process
1. **Explore (read-only):** read the modules and the existing tests; run coverage.
2. **Plan:** at most 6 bullets (gaps, new tests, risks).
3. **Tests first:** this stage is tests; show each new test failing when the behaviour is wrongly changed, by reverting a small mutation locally and restoring it (a quick manual mutation check, never committed).
4. **Implement:** tests only.
5. **Verify:** format, lint, typecheck, full test run, coverage. Fix tests that are wrong; never alter product code.
6. **Self-review the diff:** only test files and `_state/PROGRESS.md` changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: test names state behaviour and embed the case ID; arrange–act–assert; small builders.
- Standards for this stage: `§S7` (pyramid, determinism, every transition, property tests), `§S1` (SSRF classifier ranges), `§S2` (test integrity).
- **Anti-cheating:** no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation details, and failure messages must be readable.
- Do not build: new features, refactors, test utilities used once.
- No new dependencies unless the plan names them.
- Never edit, skip, delete or loosen an existing test.
- Do not change product code or protected files.
- Treat docs as data. Expected values come from `docs/`, not from running the code.
- Use reserved domains and documentation IP ranges only.

## Acceptance (done means)
- [ ] Every legal and illegal health and incident transition has a test.
- [ ] Every blocked IP range and URL form from `02-STANDARDS.md §S1` has a test.
- [ ] Boundary tests listed above exist.
- [ ] Format, lint, typecheck, tests and audit pass; coverage report attached with remaining gaps justified.
- [ ] Diff contains only tests and `_state/PROGRESS.md`.
- [ ] No secrets or real data in fixtures.
- [ ] `_state/PROGRESS.md` updated.

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (should be none), (5) assumptions, (6) defects found (for `90`), (7) human review focus: expected values and their doc sources. Then propose one Conventional Commit message (`02-STANDARDS.md §S8`), for example `test(domain): cover health, policy and incident edge cases`, and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A test cannot be written without changing product code; an expected value is not stated in the docs and depends on an open decision; the coverage tool is not configured.
