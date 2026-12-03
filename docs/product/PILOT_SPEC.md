# Pilot specification — BackupGuard

Status: **Proposed for client confirmation**. Price: **₹25,000**. Buyer: SaaS Startup / Agency. This file supplies the BRD, FRD-level behavior and open-decision register for the bounded pilot. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Small SaaS teams and agencies often have no repeatable database backup and, more importantly, no restore evidence. The buyer is the business owner or technical operator at a SaaS startup/agency. That buyer pays the studio **₹25,000** for the pilot; tax treatment is unconfirmed. The client pays hosting, Google Drive/storage, monitoring and any later provider fees directly.

### Current workflow and cost baseline

Today the team uses ad hoc dump scripts or manual exports, copies files to Drive and has no reliable restore evidence. Cost sits in operator time, storage and the business risk of an unrecoverable database. Before M1, confirm source size/change rate, current admin minutes per week, storage spend and the accepted data-loss window; no numeric saving or avoided-loss claim is made.

### Jobs to be done

1. Configure one approved PostgreSQL source without exposing its password in logs or browser screens.
2. Produce an encrypted daily backup in one client-owned Drive destination.
3. Let the operator review a run log and export a sanitized run record.
4. Prove that one encrypted artifact can be restored into an isolated database.

### Client-showable outcome

For one approved source, the client can show a dated encrypted artifact, its checksum, a successful `BackupRun` record and a `RestoreTest` record from an isolated database. A failed dump, upload or restore is visible as failed and can be retried; it is never shown as success.

### Constraints and assumptions

- Pilot boundary: one PostgreSQL source, one Drive destination, one daily schedule and one isolated restore demonstration.
- MySQL, Telegram notifications, high availability, zero-data-loss guarantees, arbitrary database engines and 24/7 managed support are outside this pilot.
- The client supplies a least-privileged database account, Drive access, an encryption/key decision, retention choice and an isolated restore target.
- No production data is used until the client approves fixtures, access and retention. No Nestlancer client account is attached; the named buyer is a target persona, not a verified customer.
- Success means F1–F4 acceptance cases pass on approved fixtures, one restore is evidenced, retries do not create duplicate artifacts, and the named client signatory accepts the result.

## 2. FRD-level behavior

### Roles and permissions

- **Operator:** the only human role. May configure the source/destination, start a manual run, read run history, export sanitized records and approve a restore test.
- **Worker/service account:** may read the approved source through a least-privileged database account and write backup metadata/artifacts. It has no interactive login and no permission to alter source business data.
- **Anonymous/public:** no access. There is no public signup, public status page or end-user portal in this pilot.

### F1 — Configure one PostgreSQL source

- **Actor:** Operator.
- **Input:** host, port, database name, least-privileged user, secret reference, optional TLS setting and approved schedule.
- **Output:** saved source configuration and a connection-test result. Activation is allowed only after a successful test.
- **Validation:** required fields, valid port/identifier, supported PostgreSQL version, secret reference rather than a logged password, and confirmation that the account cannot write to source business tables.
- **Empty state:** before configuration, show a setup panel with no schedules or runs; do not show a fake healthy status.
- **Error state:** DNS, timeout, TLS, authentication and unsupported-version failures keep the source inactive and show a sanitized retryable error.
- **Permission failure:** anonymous requests and any non-operator configuration attempt are denied and audited without secret values.

### F2 — Create the encrypted daily backup

- **Actor:** scheduler/worker; Operator may start an approved manual run.
- **Input:** active source configuration, one Drive destination, encryption/key reference and retention setting.
- **Output:** encrypted artifact, checksum, size, Drive file ID and a `BackupRun` with timestamps and status.
- **Validation:** destination and key must be approved; the run must have a unique run ID; the dump must be non-empty and readable; checksum is calculated before upload and verified after upload.
- **Empty state:** if no successful artifact exists, the run list shows “no restorable backup yet”; F4 remains unavailable.
- **Error state:** dump, encryption, local-disk, checksum and Drive failures set `failed`, preserve sanitized error evidence and use bounded retry/backoff. Replaying a run ID must not create a second Drive artifact.
- **Permission failure:** a worker using an over-privileged database account or an unauthorized Drive scope is stopped and surfaced for operator correction.

### F3 — Review and export the run log

- **Actor:** Operator.
- **Input:** optional date/status filter and export action.
- **Output:** run list/detail and a sanitized JSON or CSV record containing run ID, source label, status, timestamps, size, checksum and sanitized error code. It never contains database rows, passwords, tokens or key material.
- **Validation:** date range and export fields are checked; the export is tied to the selected business/source.
- **Empty state:** no matching runs shows an empty list and an explanation, not an error or fabricated row.
- **Error state:** a failed export remains visible for retry and does not change the underlying backup status.
- **Permission failure:** only the operator may read/export; public and worker-interactive access is denied.

### F4 — Demonstrate an isolated restore

- **Actor:** Operator approves and starts the restore; worker performs it.
- **Input:** one verified artifact and an explicitly approved isolated target.
- **Output:** `RestoreTest` with artifact ID, target label, checksum result, representative table/row verification, timestamps and final result.
- **Validation:** target must be marked isolated and must not match the source connection; artifact checksum is verified before restore; a representative record/count is checked after restore.
- **Empty state:** with no verified artifact, the restore action is unavailable and explains that F2/F3 must succeed first.
- **Error state:** checksum mismatch, target connection failure or verification failure records `failed`, preserves evidence and never overwrites the source or a production target.
- **Permission failure:** a non-operator cannot start a restore; the worker cannot target the source connection.

### State and action rules

`scheduled → dumping → encrypted → uploaded → verified → retention_checked`

- Scheduler claims an approved schedule: `scheduled → dumping`.
- Successful non-empty dump and encryption: `dumping → encrypted`.
- Successful Drive upload: `encrypted → uploaded`.
- Post-upload checksum verification: `uploaded → verified`.
- Approved retention action: `verified → retention_checked`.
- Any failed step moves to `failed` with a sanitized reason; an authorized retry creates a new attempt under the same run ID without duplicating external artifacts.
- `retention_checked` is terminal for the pilot. Deletion outside the approved retention rule is not allowed.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| BG-01 | Approved PostgreSQL versions, hosting location and connection method | Client technical owner | **Open — blocker** | Blocks F1 and M1 |
| BG-02 | Drive account, destination folder, OAuth/service-account scopes and billing owner | Client owner | **Open — blocker** | Blocks F2 and M1 |
| BG-03 | Encryption method, key storage, rotation and recovery owner | Client technical owner + Studio lead | **Open — blocker** | Blocks F2/F4 and handover |
| BG-04 | Daily schedule, time zone, retention period and acceptable recovery point | Client owner | **Open — blocker** | Blocks F2/F4 acceptance |
| BG-05 | Isolated restore target and representative verification query/count | Client technical owner | **Open — blocker** | Blocks F4 and M2 |
| BG-06 | MySQL support and Telegram notification are deferred until after the pilot | Studio lead + Client owner | **Resolved for this pilot** | Excluded in SCOPE; revisit only by change request |
| BG-07 | Named acceptance signatory and evidence format | Client owner | **Open — blocker** | Blocks M3 acceptance |
| BG-08 | Tax treatment, revision count, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract, not technical design |

Unresolved provider, access, retention and acceptance-owner items must be closed before a development prompt is treated as build-ready.
