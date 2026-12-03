# Handover — BackupGuard

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹25,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for configuration, backup, run log and isolated restore |
| Live/staging worker | Not deployed | Host/access owner, service account, schedule and smoke result |
| Metadata schema and migrations | Proposed only | Migration files, metadata export and tested restore record |
| Drive and database credentials | Not configured | Client-owned least-privileged accounts, approved scopes and secret rotation |
| Operational transfer | Not performed | Commands, cron/systemd unit, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named client technical signatory and approval date after restore review |

## Product-specific artifacts to verify

- Approved PostgreSQL source configuration and permission test, with no MySQL requirement.
- Encrypted daily artifact in the single approved Drive folder: run ID, checksum, size, Drive file ID and timestamps.
- Run/error history and CSV export showing attempts and sanitized failures; retry evidence must show no duplicate Drive artifact.
- One isolated restore demonstration with target identity, checksum verification, sample-data verification and measured RPO/RTO.
- Encryption-key custody/recovery note, retention setting and deletion evidence. No Telegram or database-content notification artifact is in scope.

## Open integration/compliance gates

- BG-01: source version, size, connectivity and least-privileged account — Client technical owner — **Open — blocker**.
- BG-02: Drive account, folder, scopes and billing owner — Client owner — **Open — blocker**.
- BG-03: encryption method, key storage, rotation and recovery owner — Client technical owner + Studio lead — **Open — blocker**.
- BG-04: isolated restore target and verification queries — Client technical owner — **Open — blocker**.
- BG-05: retention/RPO/RTO and accepted data-loss window — Client owner — **Open — blocker**.
- BG-06: MySQL/Telegram deferred — Studio lead + Client owner — **Resolved for this pilot**.
- BG-07: named acceptance signatory and representative source/restore fixtures — Client owner — **Open — blocker**.
- BG-08: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed CLI commands, cron/systemd unit, redacted `.env.example`, metadata migrations, synthetic fixtures and known limitations. Invite the client to its own host and Drive rather than emailing passwords. Rotate temporary database/Drive credentials and remove developer access only after the client verifies backup, failure retry and isolated restore. Confirm metadata export/deletion, artifact retention and key-recovery obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider/sandbox mode, run/restore IDs, checksums and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed BackupGuard pilot for SaaS Startup / Agency**. Do not call it built, restorable or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed screenshots, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm supported host/PostgreSQL versions, retention/RPO/RTO, scope exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
