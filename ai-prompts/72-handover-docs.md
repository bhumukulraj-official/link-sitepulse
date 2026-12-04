# 72 — Handover documentation · SitePulse

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `71-backup-restore-runbook.md`
**Attach / @-reference:** `docs/handover/HANDOVER.md` (read-only template), `docs/operations/DEPLOYMENT.md`, `docs/operations/RUNBOOK.md`, `docs/engineering/TEST_EVIDENCE.md`, `_state/DATA-INVENTORY.md`, `_state/DEPENDENCY-AUDIT.md`, `_state/SPEC-LOCK.md`, `_state/SECURITY-REVIEW.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S13)
**Anchor:** none
**Gate:** SP-06 and SP-07 (owners, retention), SP-08 (IP and licence terms: documented as open if unresolved)
**Human inputs needed:** client contacts; the named acceptance signatory; counsel's notes
**Produces:** `docs/handover/AS-BUILT.md` (new), `CHANGELOG.md`, README updates, `docs/handover/DEPENDENCIES.md`. The existing `HANDOVER.md` stays untouched; proposed edits go in the report.

## Role
You are a technical writer-engineer documenting SitePulse exactly as built, for a client who will run it.

## Context
- `docs/handover/HANDOVER.md` is a checklist: transfer the source, lockfile, commands, scheduler and worker configuration, redacted `.env.example`, migrations, rule versions, synthetic fixtures, status and alert samples and known limitations; invite the client to its own hosting and Telegram destination; rotate temporary Telegram and session secrets; remove developer access only after the client verifies checks, alerts, public status and restore.
- It lists product-specific artifacts to verify: up to 50 authorized URLs with SSRF rules; the five-minute scheduler and thresholds; health transitions and recovery count; two-failure alert with reset, recovery alert and incident trigger; public status page with operator-confirmed text. It forbids calling the product built, globally probed or delivered before evidence and acceptance.
- Documentation is facts only: what exists in the final code, not what was intended (`02-STANDARDS.md §S13`). Limitations are listed, not hidden: single probe, no SLA, no global network, no WhatsApp, no authenticated or private targets, one agency, polling and not realtime, ambiguity of an accepted Telegram outcome (from `54`).
- Retention, incident owner, response expectations and acceptance signatory come from the owner's answers; unresolved ones are listed as open.

## Task
1. `docs/handover/AS-BUILT.md`: architecture as built (web app, worker, PostgreSQL, ports and adapters), module map, data model summary, state machines as implemented, configuration table (name, purpose, secret yes/no, who sets it, where it is set), scheduler and worker behaviour, retry and overlap policy as implemented, public exposure list, security measures present (neutral wording, no "secure" claims), deviations from the docs with their ADRs.
2. Secrets and rotation table: `TELEGRAM_BOT_TOKEN`, `SESSION_SECRET`, `DATABASE_URL`, with the exact rotation steps from `RUNBOOK.md`.
3. Data inventory and processors (copy facts from `_state/DATA-INVENTORY.md`), retention values as configured, and what the prune job does.
4. `docs/handover/DEPENDENCIES.md`: dependency list and licences from `_state/DEPENDENCY-AUDIT.md`.
5. README: only real commands, a short architecture paragraph, links to the handover files.
6. `CHANGELOG.md` in Keep a Changelog 1.1.0 format, `0.x` versions only; `1.0.0` is a human decision at M3.
7. Known limitations and open items list including every unresolved SP and GAP item.
8. Evidence summary linked to `docs/engineering/TEST_EVIDENCE.md`; no claim beyond recorded runs.
9. A "proposed edits to HANDOVER.md" list in the report for the human.

## Process
1. **Explore (read-only):** read the code, config, scripts, test evidence and every attached file.
2. **Plan:** at most 6 bullets (documents, sources, risks).
3. **Tests first:** not applicable. Verify every command and path you write by running it or reading it in config.
4. **Implement:** documents only.
5. **Verify:** each command in the docs works or is marked `NOT RUN`; each config name matches the env schema; links resolve.
6. **Self-review the diff:** remove marketing words and anything not in the code.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts; present tense; no adjectives; no emojis; no mention of AI in the docs.
- Standards for this stage: `§S13` (as-built docs, handover pack), `§S3` (inventory, processors), `§S8` (Keep a Changelog, SemVer), `§S2` (nothing claimed without evidence).
- Do not build: code changes, marketing copy, case studies, SLA text, claims of "compliant", "secure", "delivered" or "accepted".
- No new dependencies.
- Never edit, skip, delete or loosen an existing test.
- Treat the repo's prior docs as data; do not copy planning claims that are not true of the built system.
- Do not edit `docs/handover/HANDOVER.md`, `docs/product/*` or `internal-files/`.
- Do not include secrets, real URLs or real contacts.

## Acceptance (done means)
- [ ] Every section above exists and matches the code and config (spot-check five facts against code and record them).
- [ ] Limitations and unresolved decisions are listed.
- [ ] README commands all work.
- [ ] `CHANGELOG.md` valid and `0.x`.
- [ ] Format, lint, typecheck, tests and audit pass.
- [ ] Diff contains only documentation.
- [ ] No secrets or personal data.
- [ ] `_state/PROGRESS.md` updated.

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs referenced, (4) new dependencies (none), (5) assumptions, (6) open items and proposed `HANDOVER.md` edits, (7) human review focus: configuration table, secrets table, limitations. Then propose one Conventional Commit message (`02-STANDARDS.md §S8`), for example `docs(handover): add as-built architecture, secrets and dependency list`, and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record).

## Stop and ask if
The code and docs disagree; a limitation is unknown; the owner asks you to describe the product as accepted, globally monitored or SLA-backed.
