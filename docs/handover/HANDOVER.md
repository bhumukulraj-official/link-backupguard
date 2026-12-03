# Handover — BackupGuard

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹25,000 provisional, not proof of paid work.

## Deliverable register
| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration, actual test evidence |
| Live/staging environment | Not deployed | Real URL/access owner and smoke check |
| Database/schema and migrations | Proposed only | Export/migrations plus tested restore record |
| Providers and credentials | Not configured | Client-owned billing, approved scopes and secret rotation |
| Operational transfer | Not performed | Deployment commands, monitoring, backup and incident owner |
| Final client acceptance | Not recorded | Named signatory and approval date after review |

## Product-specific artifacts to verify
- Configure one PostgreSQL or MySQL source: retain actual sanitized output and approval evidence.
- Create encrypted daily backup to one Drive destination: retain actual sanitized output and approval evidence.
- Send Telegram result without data attachments: retain actual sanitized output and approval evidence.
- Document and demonstrate one restore into an isolated database: retain actual sanitized output and approval evidence.

## Open integration/compliance gates
- Use least-privileged DB and Drive credentials.
- Backup success is not proven restore.
- Never send secrets or database contents to Telegram.

## Source and access transfer procedure
Provide the actual source, lockfile, setup/run/build/test commands, redacted environment example, migrations, synthetic fixtures and known limitations. Invite the client to its own hosting/provider accounts rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies operation and recovery. Confirm data export/deletion and retention obligations.

## Portfolio publication
Current truthful description: **approved BackupGuard pilot for SaaS Startup / Agency**. After real implementation, present it as a built pilot with verified test results; mark it delivered only once client delivery is evidenced. A public case study needs explicit consent, scrubbed screenshots, licensed assets and real links. Publish a curated draft, not the private handover bundle.

## Required decisions
Name the acceptance owner; confirm supported environments, scope exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
