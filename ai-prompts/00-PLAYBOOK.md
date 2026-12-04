# 00 — Playbook · SitePulse (for the human)

## 1. The product
- **SitePulse — Uptime & Speed Monitor.** A web agency operator authorizes up to 50 public URLs. A worker checks each every five minutes and records status and latency. The second consecutive failure sends one Telegram alert. The operator publishes manually confirmed incident text on a public status page.
- **Stack:** one Next.js full-stack app plus a bounded worker, PostgreSQL, one maintained operator auth library, Telegram Bot API. TypeScript, Prisma and the scheduler mechanism are OPEN (see gaps).
- **Budget and gates:** ₹25,500 provisional (`docs/product/SCOPE.md`). **M1** scope feasibility (F1 inputs, sample data, provider sandbox success) · **M2** reviewable pilot on staging · **M3** handover with restore evidence and a named signatory. Payments are separate from the gates.

## 2. Run order
Numeric order, with **one exception: `16` runs before any `20+` feature prompt** (it already comes first numerically; do not start `20` until `16` is green). Fresh chat for every prompt. Every prompt reads `01-AGENT-RULES.md` and `02-STANDARDS.md`.

| # | Prompt | Mode | Fresh chat | Attach | Artifact | Checkpoint question for you |
|---|---|---|---|---|---|---|
| 10 | discovery-spec-lock | Plan, read-only | yes | all `docs/` | `_state/SPEC-LOCK.md` | Have the owner answered the ≤7 questions? Fill "Approved decisions". |
| 11 | plan | Plan | yes | SPEC-LOCK, docs | `_state/PLAN.md` | Approve the plan and the dependency allow-list in writing before `12`. |
| 12 | scaffold | Agent | yes | PLAN, ADR-001 | skeleton, `AGENTS.md`, `.env.example` | Are pinned versions acceptable? |
| 13 | ci-guardrails | Agent | yes | PLAN, scripts | workflow, CODEOWNERS, PR template | Did you set branch protection and reviewers (human task)? |
| 14 | data-model | Plan then Agent | yes | ARCHITECTURE, ADR-002 | schema, migrations, constraint tests | Is the 50-limit mechanism acceptable? |
| 15 | auth-permissions | Plan then Agent | yes | ADR-003 | auth, guards, denial tests | Is the library and provisioning method right? |
| 16 | cross-cutting-foundations | Agent | yes | ARCHITECTURE | logger, envelope, headers, slot, version guard | Does redaction cover the Telegram URL path? |
| 20 | F1 monitor URLs | Plan then Agent | yes | PILOT_SPEC F1 | URL policy, monitor service, screens | **Golden example.** Do you like the style? Everything later copies it. |
| 21 | F2 checks and health | Plan then Agent | yes | PILOT_SPEC F2 | health evaluator, runner, history | Are SP-02/03 values or placeholders approved? |
| 22 | F3 Telegram alerts | Plan then Agent | yes | PILOT_SPEC F3, contract | alert queue, retry service | Is the alert text approved? |
| 23 | F4 public status and incidents | Plan then Agent | yes | PILOT_SPEC F4, ADR-005 | incident workflow, public page | Is the public field list approved (SP-06)? |
| 30 | monitored-targets fetcher | Plan then Agent | yes | contract, ADR-004 | SSRF-safe adapter, test server | Are caps and the redirect policy approved? |
| 31 | Telegram adapter | Plan then Agent | yes | contract | adapter, redaction, smoke script | Run `smoke:telegram` yourself with the test bot. |
| 35 | background work | Plan then Agent | yes | ADR-001, DEPLOYMENT | worker loop, overlap guard, retries | Can the host run a long-lived worker? |
| 38 | UI states and accessibility | Agent | yes | PRD | shared components, states | Is the wording approved? |
| 39 | privacy, inventory, retention | Plan then Agent | yes | SP-06, ADR-002 | `_state/DATA-INVENTORY.md`, prune job (off) | Provide retention numbers. |
| 50 | unit test gap pass | Agent | yes | TESTING_STRATEGY | unit tests | Any defects for `90`? |
| 51 | integration tests | Agent | yes | contract | integration tests | Any defects for `90`? |
| 52 | e2e acceptance | Agent | yes | PRD journey | four journeys | Do the journeys match your demo? |
| 53 | negative security tests | Agent | **yes, mandatory** | docs only | security tests, findings | **Review every test yourself.** |
| 54 | concurrency and resilience | Agent | yes | contract | race tests | Accept the Telegram ambiguity note? |
| 55 | test evidence register | Agent | yes | TESTING_STRATEGY | `docs/engineering/TEST_EVIDENCE.md` | Name the reviewer for each row. |
| 56 | accessibility and responsive | Agent | yes | PRD | axe tests, manual pass | Did you do the real-phone pass? |
| 57 | performance smoke | Agent | yes | PRD, ADR-001 | query plans, load smoke | Are numbers acceptable? |
| 60 | self-review and cleanup | Plan then Agent | yes | diff | cleanup commits | Read every changed file. |
| 61 | security review | Read-only | yes | security docs | `_state/SECURITY-REVIEW.md` | Decide each finding. |
| 62 | independent review | Read-only | **yes, mandatory** | docs, repo | `_state/INDEPENDENT-REVIEW.md` | Triage findings. |
| 63 | supply chain and licences | Agent | yes | lockfile | `_state/DEPENDENCY-AUDIT.md` | Any licence concern? |
| 70 | deploy to staging | Plan then Agent | yes | DEPLOYMENT | staging smoke, rollback | You enter secrets and approve. |
| 71 | backup, restore, runbook | Agent | yes | DEPLOYMENT | `docs/operations/RUNBOOK.md`, restore drill | Fill owners and contacts; counsel reviews breach text. |
| 72 | handover docs | Agent | yes | HANDOVER | `docs/handover/AS-BUILT.md`, `CHANGELOG.md` | Apply proposed `HANDOVER.md` edits yourself. |
| 73 | release gate audit | Read-only | yes | gates, evidence | `_state/RELEASE-GATE.md` | Present only gates marked `PASS`. |
| 90–93 | bugfix, change request, resume, dependency update | as stated | yes | as stated | notes or fixes | Use when needed. |

`12` and later may start only after `11` is approved. A prompt whose gate (an SP or GAP ID) is open must stop and ask. Do not answer for the owner.

## 3. Traceability: acceptance case → prompt → level
IDs `SP-F*` come from `docs/engineering/TESTING_STRATEGY.md` "Feature acceptance cases". IDs `SP-H`, `SP-S`, `SP-R`, `SP-SEC`, `SP-OPS` are **derived** from its "Health, SSRF and alert checks" and "Security and operational checks" sections (the doc has no IDs for them). Total: 31.

| Case | What it proves | Owning prompt(s) | Level |
|---|---|---|---|
| SP-F1-P | Valid authorized URL added; 50 limit holds | 20; E2E 52 | integration; e2e |
| SP-F1-F | Private/credentialed URL, blocked redirect, no authorization, 51st: disabled; worker/public/cross-agency denied | 14, 15, 20; E2E 52 | unit, integration |
| SP-F2-P | Scheduled checks record status, latency, timestamp, health transition, no overlap duplicates | 21, 35; E2E 52 | integration; e2e |
| SP-F2-F | Failures stored sanitized; private/redirect blocked; worker cannot change thresholds; public/cross-agency denied | 21, 30, 15 | integration |
| SP-F3-P | Two consecutive failures queue one alert with provider status | 22, 31; E2E 52 | integration; e2e |
| SP-F3-F | One failure or success between failures: no alert; Telegram denial leaves failed; no duplicate; public denied | 22, 31 | integration |
| SP-F4-P | Operator publishes approved text and resolves, versioned history | 23; E2E 52 | integration; e2e |
| SP-F4-F | No auto-publish; failed publish keeps page; worker/public denied; raw errors absent | 23, 53 | integration |
| SP-H-01 | Every legal health and incident transition | 21, 23, 50 | unit |
| SP-H-02 | Illegal transitions and stale versions rejected | 21, 50, 54 | unit, integration |
| SP-H-03 | One failure gives `suspect`, no alert | 21, 22 | unit, integration |
| SP-H-04 | Two consecutive failures give `down` and one alert | 22 | integration |
| SP-H-05 | Success between failures resets | 21, 22 | unit, integration |
| SP-H-06 | Recovery success count returns `healthy` | 21, 50 | unit |
| SP-H-07 | Alert reset and dedup per SP-04 | 22, 54 | unit, integration |
| SP-S-01 | Private IPs (v4, v6, mapped, metadata) blocked | 20, 30, 53 | unit, integration |
| SP-S-02 | DNS rebinding defeated | 30, 53 | integration |
| SP-S-03 | Redirect to blocked target blocked | 30, 53 | integration |
| SP-S-04 | Credentials in URL rejected | 20, 30, 53 | unit |
| SP-S-05 | Oversized responses capped | 30 | integration |
| SP-S-06 | Slow responses time out | 30 | integration |
| SP-S-07 | Unsupported methods and content handled | 30 | integration |
| SP-R-01 | Scheduler replay: one check per slot | 16, 21, 35, 54 | unit, integration |
| SP-R-02 | Telegram retry or callback replay: one alert per episode | 22, 31, 54 | integration |
| SP-SEC-01 | Public sees only approved fields | 23, 53; E2E 52 | integration; e2e |
| SP-SEC-02 | Operator-only functions enforced server-side | 15, 53 | integration |
| SP-SEC-03 | Token, raw errors and bodies absent from logs and public pages | 16, 31, 39, 53 | integration |
| SP-SEC-04 | Retention verified | 39 | integration |
| SP-OPS-01 | Staging smoke | 70 | manual and scripted |
| SP-OPS-02 | Backup restore drill | 71 | manual and scripted |
| SP-OPS-03 | One representative URL, check, alert, incident verified | 70 | manual and scripted |

## 4. Open-decision register
Run `10` first. The owner must answer before the gated prompts run. A prompt that needs an open ID stops and asks.

| ID | Undecided | Owner | Blocks |
|---|---|---|---|
| SP-01 | URL authorization, public-host/SSRF/redirect rules, expected status/content | Client agency operator + Studio lead | 14, 20, 21, 30 (M1) |
| SP-02 | Scheduler, worker capacity, overlap, timeout, latency thresholds | Client agency operator + Studio lead | 12, 16, 21, 30, 35, 57 (M1) |
| SP-03 | Health transitions, success count to recover | Client agency operator | 14, 21 (M1) |
| SP-04 | Two-failure rule, reset/dedup, recovery alert, incident trigger | Client agency operator | 14, 21, 22 (M1) |
| SP-05 | Telegram bot/destination, template, credentials, retry | Client agency operator + provider | 22, 31, 35 (M1) |
| SP-06 | Public fields, incident ownership, publish/resolve, retention | Client agency operator | 23, 38, 39, 71 (M2) |
| SP-07 | Representative URLs/incidents, acceptance signatory, provider mode | Client owner | 52, 55, 70, 73 (M2/M3) |
| SP-08 | Tax, revisions, warranty, support, cancellation, IP | Studio lead + Client owner | contract; 63, 72, 91 (commercial gate) |
| GAP-01 | TypeScript and ORM (Prisma "proposed" only) | Studio lead | 12, 14 |
| GAP-02 | Auth mechanism, operator provisioning, offboarding, reset | Studio lead + Client | 15 |
| GAP-03 | Scheduler mechanism and hosting model | Studio lead + Client | 12, 35, 70 |
| GAP-04 | Thresholds and Telegram destination: operator data or environment config | Client agency operator | 12, 22, 31, 39 |
| GAP-05 | Redirects: F1 says none, ADR-004 says revalidate | Client agency operator | 20, 30 |
| GAP-06 | "Single agency" vs `businessId` and cross-agency tests | Studio lead | 15 |
| GAP-07 | Public page: live health vs only published incidents | Client agency operator | 23, 38 |
| GAP-08 | F1 rejected submission: stored `disabled` record, and any cap | Client agency operator | 14, 20 |
| GAP-09 | Meaning of alert states `delivered` and `suppressed` | Client agency operator | 22, 31 |
| GAP-10 | Meaning of `scheduleVersion` (slot) | Studio lead | 14, 16, 21 |
| GAP-11 | Audit of every check; check and audit retention | Client + counsel | 14, 21, 39 |
| GAP-12 | Any export or file storage ("private incident/export storage if used") | Client owner | 39, 91 |

## 5. Human-only tasks
Client and studio decisions (all SP and GAP answers); accounts and hosting; PostgreSQL provisioning; Telegram bot creation, token, chat ID and the test-bot smoke send (`31`); URL authorization from real site owners; DNS and HTTPS certificates; secrets entry in the host; branch protection and required reviewers (`13`); egress filtering on the worker host (recommended); production deployment and approval; restore on staging or production; counsel review; client sign-off and acceptance at M3; confirming payments received; any provider approval; SemVer `1.0.0` tag.

## 6. Operating the agent safely
- Sandbox or dev container; no auto-accept for destructive commands (`curl | sh`, force-push, dropping a non-disposable database, deleting outside the repo).
- No production credentials and no real personal data in any session. Use `.example`, `.test` and `.invalid` domains. **No agent session may fetch a real third-party URL.**
- Keep `.env*` out of agent context through `.cursorignore` (created by `12`).
- Read every file in each diff before committing. Record the AI tool and model in each PR description (never in code).
- Never give an agent the real Telegram token.

## 7. Working rules
- One stage per chat. Commit after each green stage (Conventional Commits).
- Plan Mode for `10`, `11`, `91` and the review prompts.
- Run `53` and `62` in fresh chats; `53` from the docs, not from the code.
- If an agent drifts, revert and refine the prompt rather than patching with follow-ups.
- After any context loss, run `92`.
- The F1 output (`20`) is the style anchor. Reject it and redo it until it is right.

## 8. Skipped prompts
| Prompt | Reason |
|---|---|
| `32-payments` | `PAYMENTS` NO. Price covers development only; no checkout. |
| `33-files-and-storage` | `FILE_UPLOAD` NO and `PDF_OR_DOCX_EXPORT` NO. If the owner wants incident export (GAP-12), route it through `91`. |
| `34-llm-features` | `LLM` NO; incident text is operator-written (ADR-005). |
| `36-realtime-or-live-updates` | `REALTIME` NO; the public page is a server-rendered page. Live health on it is a change request (GAP-07). |

Two integration prompts replace the single `30`: `30` (monitored targets) and `31` (Telegram), because the contract covers two provider directions.

## 9. Doc gaps and standards conflicts (for you)
1. F1 "no ... redirect targets" vs `ADR-004` and the contract "redirect revalidation" (GAP-05).
2. "Single agency" scope vs `businessId` and "cross-agency access denied" cases (GAP-06).
3. `PILOT_SPEC.md` has the operator managing thresholds and the Telegram destination; `DEPLOYMENT.md` lists them as environment variables (GAP-04).
4. Public `Monitor` "approved label/status" and Public `Check` "approved aggregate/status" could show live `down`, which conflicts with "unconfirmed failures do not automatically publish" (GAP-07). Default: public shows only published incident state.
5. `Alert` states `delivered` and `suppressed` are undefined; the Bot API provides no delivery receipt (GAP-09).
6. `Check.scheduleVersion` is undefined (GAP-10); F1 error state "leaves the monitor disabled" is ambiguous (GAP-08).
7. "Record audit for ... check" implies ~14,400 audit rows a day; retention of checks is not set (GAP-11).
8. TypeScript, Prisma, auth library, scheduler and hosting are not decided; only Next.js, Node.js, npm and PostgreSQL are stated (GAP-01 to GAP-03).
9. Original idea mentions WhatsApp; `SCOPE.md` defers it. Prompts forbid it.
10. **Doc vs standards:** standards require HTTPS only, Argon2id, CSRF, rate limits, security headers, token redaction and a no-signup route; the docs say only "one maintained operator authentication mechanism". The standards apply and the gap is in SPEC-LOCK. The baseline's one-year security-log retention note may conflict with SP-06's open retention; counsel to confirm (`02-STANDARDS.md §S3`). TESTING_STRATEGY has no case IDs for health, SSRF or ops checks; derived IDs are used.
11. `docs/engineering/TEST_EVIDENCE.md` does not exist; `55` creates it and does not edit `TESTING_STRATEGY.md`.

## 10. Items for the client's legal or compliance review
- DPDP Act 2023 and Rules 2025 applicability (core obligations are stated to commence 13 May 2027), the data inventory and processors list (hosting, PostgreSQL host, Telegram, monitored sites), retention periods including audit logs, breach intimation steps in the runbook, any later request for subscribers or contact forms.
- Authorization to probe each monitored site: the operator's confirmation is a technical record, not legal permission; counsel to confirm terms with the agency's clients.
- Telegram and hosting terms of service for alerting and processing.
- Public incident wording and the "no SLA" and "single probe" disclaimers.
- Tax, warranty, support, cancellation and IP (SP-08).
- No claim that the product "is compliant" or "is secure" is made anywhere in the suite.
