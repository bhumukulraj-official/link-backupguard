# Scope and commercial plan — BackupGuard

**Proposed bounded pilot, pending client acceptance.** Price: **₹25,000**. Scope changes need a written change request. The original request remains in `internal-files/request.md`; this file records the recommended pilot boundary after the delivery review.

## Included pilot

1. **F1:** Configure one approved PostgreSQL source with a least-privileged account and a tested connection.
2. **F2:** Create an encrypted daily backup to one client-approved Drive destination, with checksum and run record.
3. **F3:** Let the operator review run history and export a sanitized run record; no database contents or secrets are exported.
4. **F4:** Document and demonstrate one restore into an explicitly isolated database, with checksum and representative-data verification.

One business, one operator, one PostgreSQL source, one Drive destination, one production environment and one isolated restore demonstration. No browser UI is required beyond an operator-only configuration/review surface if the client chooses one; the worker/CLI remains the system of record.

## Explicitly excluded / later phase

- **Later priced phase:** MySQL support and Telegram notifications. These were in the original concept and are not silently removed; they require a new integration contract, ADR, acceptance cases and price.
- High availability, zero-data-loss guarantees, arbitrary database engines, multiple destinations, 24/7 managed support and custom backup hardware.
- Native mobile apps, enterprise multi-tenancy, data migration, penetration-test certification and full legal/compliance certification.

## Provisional development allocation

| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹5,000 |
| Implement the approved pilot workflow | ₹13,750 |
| Acceptance tests and defect corrections | ₹3,750 |
| Deployment instructions and handover | ₹2,500 |
| **Total** | **₹25,000** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are excluded provisionally and paid directly by the client. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates

| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | PostgreSQL access/version, Drive access/scopes, encryption/key owner, retention and isolated target confirmed; F1 connection test passes | Owner approves the bounded scope and baseline fixtures |
| M2 — reviewable pilot | F1–F4 demonstrated on staging with failed dump/upload/restore evidence and sanitized export | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance results, repository/export, deployment instructions, metadata backup and isolated restore evidence | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹12,500 on accepted quote/agreement; 50% ₹12,500 on the agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies

No delivery date is promised until M1 confirms provider access and samples. Estimate duration after M1. New database engines, notification channels, extra sources/destinations, larger retention/batch limits or previously excluded promises require a written change request with revised price/date. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions

- Use least-privileged database and Drive credentials; secrets and database contents must not appear in logs or exports.
- Backup success is not proven restore. F4 must pass before the pilot is described as restorable.
- If Drive access is denied, stop and obtain approval for a supported manual/import fallback or re-quote; do not fabricate a successful upload.
- MySQL and Telegram cannot be added by implication during implementation. They need a written change request and a revised acceptance plan.
