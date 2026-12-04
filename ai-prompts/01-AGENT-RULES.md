# 01 — Agent rules · SitePulse

Save this file into the built project as `AGENTS.md` at the repo root (and as `.cursor/rules/sitepulse.mdc` if the team uses Cursor rules) during prompt `12`. It is a protected file: agents change it only when a prompt says so.

## Product
SitePulse: a bounded pilot for one web agency. The operator authorizes up to 50 public HTTP/HTTPS URLs; a worker checks each every five minutes (status, latency), moves the monitor through `healthy → suspect → down → recovering → healthy`, sends one Telegram alert on the second consecutive failure, and the operator publishes manually confirmed incident text (`draft → published → resolved`) on a public status page.

## Stack (from the docs; items marked OPEN are decided in `_state/SPEC-LOCK.md`)
One Next.js full-stack app plus a bounded scheduled worker (`docs/architecture/adr/ADR-001-stack.md`), PostgreSQL (`ADR-002`), one maintained operator auth mechanism (`ADR-003`, library OPEN), Prisma and TypeScript are proposed only (OPEN), Telegram Bot API for alerts (`docs/architecture/INTEGRATION_CONTRACT.md`). No headless browser, no Lighthouse, no global probes.

## Doc map
| Need | Read |
|---|---|
| Feature behaviour, roles, open decisions SP-01…SP-08 | `docs/product/PILOT_SPEC.md` §2, §3 |
| Scope fence and gates M1–M3 | `docs/product/SCOPE.md` |
| Modules, data model, invariants, security model | `docs/architecture/ARCHITECTURE.md`, `docs/architecture/adr/ADR-001…005` |
| Telegram and target-fetch contract | `docs/architecture/INTEGRATION_CONTRACT.md` |
| Acceptance cases and release gate | `docs/engineering/TESTING_STRATEGY.md` |
| Env names, deploy order, backups, runbook | `docs/operations/DEPLOYMENT.md` |
| Handover deliverables | `docs/handover/HANDOVER.md` |
| Standards | `02-STANDARDS.md` |
| Working state | `_state/SPEC-LOCK.md`, `_state/PLAN.md`, `_state/PROGRESS.md` |

## Commands
Proposed in `docs/operations/DEPLOYMENT.md`; confirm in `package.json` after `12`. Never invent a command.
- Install `npm ci` · Test `npm test` · Build `npm run build` · Web `npm run start` · Worker `npm run worker` · Migrate `npx prisma migrate deploy` (if Prisma is approved) — `[FILL AFTER 12-scaffold]`
- Format / lint / typecheck / audit: `[FILL AFTER 12-scaffold]`

## Do not build
Global probe network · guaranteed SLA or uptime-percentage promises · Lighthouse or other lab audits · 24/7 response · headless-browser or page-JavaScript checks · authenticated or private-network targets · WhatsApp (deferred) · subscriber notifications or email/SMS alerts · automatic incident publishing · multi-agency or enterprise multi-tenancy · native apps · data migration · payments · AI features · penetration-test or legal/tax certification claims. Anything else not in `docs/product/SCOPE.md` goes through prompt `91`.

## Non-negotiables
- **Invariants:** exactly two consecutive failures raise one alert per health episode; one `Check` per monitor and schedule slot; checks are immutable; alert state never changes health or incident text; failed checks never auto-publish an incident; a failed publish leaves the prior public page unchanged; stale versions are rejected with 409.
- **Permissions:** the worker cannot change monitors, thresholds or the Telegram destination, and cannot publish incidents. Public and anonymous users read published status only. Every query is scoped by `businessId`.
- **Public exposure:** only published incident text and approved monitor labels/status. Never raw errors, response bodies, URLs of unpublished monitors, thresholds or Telegram data.
- **SSRF:** every outbound target request follows `02-STANDARDS.md §S1` "Outbound fetching". Never fetch a real third-party URL from a dev or test session. Use local fakes.
- **Secrets:** Telegram token, session secret and DB URL come only from the environment, never from code, fixtures, logs or the browser. Redact the token from outbound request logging.
- **Honesty:** a provider or target failure is stored as `failed` with sanitized evidence. Never show a false success, a fabricated recovery or a fabricated notification.
- **No claims:** never write that the product "is secure", "is compliant" or "guarantees uptime".

## Protected files
`AGENTS.md`, `.cursor/rules/`, `.cursorignore`, `.github/workflows/`, `Dockerfile`/compose, `package.json` scripts, lockfiles (outside an approved dependency change), lint/format/TypeScript config, `.env*`, applied migrations, existing tests (add only). Never edit `docs/` or `internal-files/` in a build stage.

## Code quality (human-written means reviewable)
**Style**
- Mirror the nearest existing code: same file, same module, then the golden example (the F1 output in `20`), then language and framework conventions.
- Use domain words: `monitor`, `check`, `health`, `episode`, `alert`, `incident`, `incidentUpdate`, `slot`, `authorization`, `operator`, `worker`. Avoid `data`, `item`, `manager`, `helper`, `utils`.
- Small functions, plain data. Domain rules (URL policy, IP classification, health evaluation, alert dedup, incident version rules) are pure functions in their own modules; route handlers and worker entry points stay thin.
- No abstraction for one use, no interface with one implementation, no unrequested config option. The only ports are the ones the plan names: target fetcher, Telegram client, clock, DNS resolver, ID generator.
- Handle errors where something can fail and you can act on it. No blanket try/catch, no catch-and-ignore. Messages are short and specific.
- Use the type system for real constraints. No `any`, casts or non-null assertions without a one-line reason.

**Comments**
- Comment only the non-obvious why: a rule or workaround, with a doc ID, for example `// SP-04: a success between failures resets the count`. No narration, banners, commented-out code, emojis or AI mentions. TODOs need an issue ID or owner.

**Change discipline**
- Small diffs, one concern per commit, no drive-by refactors. No new dependency unless `_state/PLAN.md` names it; verify it first (`02-STANDARDS.md §S2`). Do not invent library APIs: read the installed types.
- Conventional Commits (`02-STANDARDS.md §S8`). Synthetic data only; never real URLs, tokens or chat IDs.

**Tests**
- Names state behaviour and embed the case ID, for example `SP-F2-F: records sanitized failure evidence on DNS error`. Arrange–act–assert, small helper builders.
- Real PostgreSQL for integration tests. Mock only at boundaries: HTTP to targets, HTTP to Telegram, clock, randomness, DNS resolver.
- Never edit a test to make it pass. Never add `skip`, `only` or `xfail`. If a test looks wrong, stop and say why.

**Verification and escalation**
- Run the project's own format, lint, typecheck, test and audit commands and report the real output. Done means `02-STANDARDS.md §S9`.
- Stop and ask on: an open decision (SP-01…SP-08, GAP-xx) that is not closed in `_state/SPEC-LOCK.md`, a doc contradiction, a missing credential or sandbox, a need for a new dependency, any step touching production or real personal data, any scope crossing.

## Verification report format
(1) files changed · (2) exact commands and results · (3) case IDs now covered · (4) new dependencies (should be "none") · (5) assumptions · (6) open questions · (7) human review focus: security-critical files, tests added or changed, protected files touched. Then one Conventional Commit message and a PR description (summary, case IDs, test plan, security/privacy impact, AI tool and model used, protected files changed yes/no).
