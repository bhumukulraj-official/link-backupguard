# Cost — BackupGuard

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹25,000
- Total in paise for payment APIs: 2500000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,000 | 500000 |
| Implement the approved pilot workflow | ₹13,750 | 1375000 |
| Acceptance tests and defect corrections | ₹3,750 | 375000 |
| Deployment instructions and handover | ₹2,500 | 250000 |
| **Total** | **₹25,000** | **2500000** |

## Payment schedule
- Advance, on accepted quote: ₹12,500 (1250000 paise)
- Final, on the agreed review gate: ₹12,500 (1250000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
MySQL support and Telegram notifications (later priced phase), high availability, zero data loss, arbitrary databases, multiple destinations, 24/7 managed support. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| BG-01 source version/size/connectivity and read-only account | Client technical owner | Open — blocker | M1; blocks backup |
| BG-02 Drive folder, scopes and billing owner | Client owner | Open — blocker | M1; blocks upload |
| BG-03 encryption/key custody/rotation/recovery | Client technical owner + Studio lead | Open — blocker | M1; blocks backup/restore |
| BG-04 isolated restore target and verification queries | Client technical owner | Open — blocker | M1/M2; blocks restore evidence |
| BG-05 retention, RPO/RTO and accepted data-loss window | Client owner | Open — blocker | M2/M3; blocks acceptance |
| BG-07 named acceptance signatory and synthetic source/restore fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| BG-06 MySQL support and Telegram notification deferred until after the pilot | Studio lead + Client owner | Resolved for this pilot | Excluded in SCOPE; revisit only by change request |
| BG-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
