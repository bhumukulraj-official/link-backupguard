# Product requirements — BackupGuard

Status: proposed for client confirmation. Budget envelope: ₹25,000.

## Business need
Small companies can lose their only database and still have no proof that a backup can be restored. The buyer needs one repeatable encrypted backup and one evidenced isolated restore, not a managed backup platform. The original business claims are supplied assumptions, not independently validated market statistics.

## Users and intended result
- **Business owner/technical operator:** SaaS Startup / Agency; configures the approved source/destination, reviews runs, exports sanitized evidence and approves the restore test.
- **Worker/service account:** runs scheduled backups with least privilege and has no interactive login.
- **Public/end users:** no access and no public signup in this pilot. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements
1. **F1:** Configure one approved PostgreSQL source with a least-privileged account and a tested connection.
2. **F2:** Create an encrypted daily backup to one client-approved Drive destination, with checksum and run record.
3. **F3:** Let the operator review run history and export a sanitized run record; no database contents or secrets are exported.
4. **F4:** Document and demonstrate one restore into an explicitly isolated database, with checksum and representative-data verification.

MySQL and Telegram are not pilot features. See `SCOPE.md` for the later-phase boundary and `PILOT_SPEC.md` for BRD/FRD behavior.

## Main user journey
The operator configures one approved PostgreSQL source and one Drive destination, runs a connection test, and starts an approved manual backup. The worker creates an encrypted artifact and checksum; the operator reviews the run in history and exports a sanitized record. Finally, the operator selects a verified artifact, confirms an isolated target, and records the restore result. A failed connection, dump, upload, export or restore stays visible for retry. The pilot does not call Telegram and does not support MySQL.

Domain lifecycle proposal: `scheduled → dumping → encrypted → uploaded → verified → retention_checked`.

## Acceptance and success evidence
- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized run and restore evidence in the handover checklist.
- Prove one normal backup, one failed dump/upload, one permission failure and one isolated restore before go-live. A retry must not duplicate a Drive artifact.
- No unsupported claims of high availability, zero data loss, security certification or production recovery time. Agree numeric recovery expectations using the client's real approved environment before acceptance.
- A backup is not called restorable until F4 has passed. No database contents, credentials or key material appear in logs or exports.

## Dependencies and launch constraints
- The client must supply the PostgreSQL access, Drive destination, encryption/key decision, retention choice and isolated restore target listed in `PILOT_SPEC.md`.
- Use least-privileged database and Drive credentials. Backup success is not proven restore.
- MySQL, Telegram, high availability, arbitrary database engines and 24/7 managed support are outside the pilot.

## Non-functional baseline
Use encrypted transport, server-side secrets, least-privileged service accounts, input limits and audit records for configuration, export and restore actions. The operator surface must expose empty/loading/error states and be keyboard accessible where a UI is supplied. Baseline workload is one business, one source and one destination, not an unlimited multi-tenant SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build
See `PILOT_SPEC.md` §3 for the owned and statused register. BG-01 through BG-05 and BG-07 are unresolved build/acceptance blockers; BG-08 is a commercial gate. BG-06 records the resolved pilot decision to defer MySQL and Telegram. Do not treat a development prompt as build-ready until the blockers have named owners and closure evidence.
