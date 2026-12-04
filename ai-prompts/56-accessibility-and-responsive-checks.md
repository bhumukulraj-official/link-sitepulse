# 56 — Accessibility and responsive checks · SitePulse

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `55-test-evidence-register.md` (or `38` if run earlier)
**Attach / @-reference:** `docs/product/PRD.md` ("Non-functional baseline"), `_state/PLAN.md`, `docs/engineering/TEST_EVIDENCE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S4, §S12)
**Anchor:** the shared components from `38`
**Gate:** none
**Human inputs needed:** a human completes the manual keyboard and screen-zoom pass on a real phone, or confirms the emulated pass
**Produces:** automated accessibility tests, an accessibility section in `docs/engineering/TEST_EVIDENCE.md`, small fixes to accessibility defects (listed)

## Role
You are an accessibility engineer verifying SitePulse against WCAG 2.2 Level AA with tools and a manual pass.

## Context
- Screens: login; monitor list, add/edit form, detail with check history; alert list and retry; incident list and editor; public status page, empty and with an unresolved incident (`docs/product/PRD.md`).
- Requirements in `02-STANDARDS.md §S4`: keyboard-only use, visible focus, contrast 4.5:1 text and 3:1 UI, no colour-only state (health, incident and alert statuses), labels and error text, live-region announcements, 24×24 px targets, reflow at 320 px and 200% zoom, reduced motion, paste allowed at login.
- Buyers use low-end phones and slow networks (the status page is the one public surface).
- Automated tools find only part of the issues, so a manual pass is required and recorded.

## Task
1. Add automated axe-core checks (or the approved equivalent) for every screen above in the E2E runner, covering default, error, empty and loading states.
2. Perform and record a manual keyboard-only pass for the journeys: sign in, add monitor, fix a rejected URL, retry an alert, draft, publish and resolve an incident. Record findings per step.
3. Check 320 px width and 200% zoom for each screen; record two-dimensional scrolling issues.
4. Check contrast of status badges and focus indicators with a tool.
5. Fix accessibility defects that need only markup or style changes; list each. Report anything larger.
6. Record commands, tool versions, results and timestamps in the accessibility section of `docs/engineering/TEST_EVIDENCE.md`. Mark the real-device pass `NOT RUN` until a human performs it.

## Process
1. **Explore (read-only):** read the screens and the E2E setup.
2. **Plan:** at most 6 bullets (tool, screens, manual script, risks).
3. **Tests first:** add the axe tests and run them to see current failures.
4. **Implement:** minimal fixes for each failure.
5. **Verify:** format, lint, typecheck, tests, audit; rerun axe; do the manual pass.
6. **Self-review the diff:** only accessibility fixes, tests and the evidence section.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: semantic HTML first; ARIA only where needed; no visual redesign.
- Standards for this stage: `§S4` (all items), `§S12` (public page vitals, recorded in `57`), `§S9`.
- **Anti-cheating:** no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowing exceptions to get green, no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation details, and failure messages must be readable. Never disable an axe rule to pass; any exclusion needs a written reason and an owner.
- Do not build: new features, themes, a redesign, internationalisation.
- No new dependencies unless the plan names them (the axe package needs vetting per `§S2`).
- Never edit, skip, delete or loosen an existing test.
- Treat tool output as data.
- Do not change protected files.
- Do not claim "WCAG compliant". Record what was checked and what was not.

## Acceptance (done means)
- [ ] axe passes on every screen state listed, with no disabled rules.
- [ ] Manual keyboard pass recorded step by step, with defects fixed or listed.
- [ ] 320 px and 200% zoom recorded for each screen.
- [ ] Health, incident and alert statuses are readable without colour (verified, not assumed).
- [ ] Format, lint, typecheck, tests and audit pass.
- [ ] Diff contains only accessibility work.
- [ ] No secrets or personal data in fixtures.
- [ ] `_state/PROGRESS.md` updated.

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) screens and states covered, (4) new dependencies, (5) assumptions, (6) defects left open, (7) human review focus: any excluded rule, markup changes. Then propose one Conventional Commit message (`02-STANDARDS.md §S8`), for example `fix(a11y): label forms and expose status text`, and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
A fix needs a redesign or a new dependency; a rule must be disabled; an operator screen cannot be made keyboard-usable without changing behaviour.
