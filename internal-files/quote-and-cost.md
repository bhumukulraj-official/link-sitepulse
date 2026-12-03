# Cost — SitePulse

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹25,500
- Total in paise for payment APIs: 2550000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,100 | 510000 |
| Implement the approved pilot workflow | ₹14,025 | 1402500 |
| Acceptance tests and defect corrections | ₹3,825 | 382500 |
| Deployment instructions and handover | ₹2,550 | 255000 |
| **Total** | **₹25,500** | **2550000** |

## Payment schedule
- Advance, on accepted quote: ₹12,750 (1275000 paise)
- Final, on the agreed review gate: ₹12,750 (1275000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Global probe network, guaranteed SLA, Lighthouse lab auditing, 24/7 response service. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| SP-01 URL authorization/public-host/SSRF/redirect/expected status | Client agency operator + Studio lead | Open — blocker | M1; blocks monitoring |
| SP-02 five-minute scheduler/worker capacity/overlap/timeout/latency | Client agency operator + Studio lead | Open — blocker | M1; blocks checks |
| SP-03 health transitions and recovery success count | Client agency operator | Open — blocker | M1; blocks health/alerts |
| SP-04 two-failure alert/reset/dedup/recovery alert/incident trigger | Client agency operator | Open — blocker | M1; blocks alerts |
| SP-05 Telegram bot/destination/template/credentials/retry | Client agency operator + provider | Open — blocker | M1; blocks alerts |
| SP-06 public status fields/incident ownership/publish/resolve/retention | Client agency operator | Open — blocker | M2; blocks status page |
| SP-07 URL/incident fixtures, acceptance signatory and provider mode | Client owner | Open — blocker | M2/M3; blocks acceptance |
| SP-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
