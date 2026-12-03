# Architecture — BackupGuard

Status: proposed minimal design for the ₹25,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Python worker/CLI with an operating-system scheduler.** There is no public web application. The operator uses an operator-only configuration/review surface; the worker runs the daily schedule and the approved restore. The original MySQL and Telegram suggestions are deferred; see `ADR.md` ADR-004.

Modules: operator configuration → source/connection test → dump/encryption → Drive adapter → run/export log → isolated restore → audit/error handling. The worker reads the approved source through a least-privileged account, writes metadata to a separate backup-metadata store and writes encrypted artifacts to one Drive destination.

Data flow: approved configuration → validation/limits → unique run record → dump → encrypt/checksum → Drive upload → post-upload verification → retention action. Slow work runs in the worker, not in a web request. A failed step preserves retryable state and sanitized evidence; replaying a run does not duplicate the external artifact.

## Conceptual data model and access

- `BackupSource(id,businessId,engine,hostRef,databaseName,secretRef,schedule,status)` — Operator read/write; worker read only for approved active configuration.
- `BackupRun(id,sourceId,startedAt,finishedAt,status,attempt,checksum,sizeBytes,sanitizedError)` — Operator read; worker create/update. Unique source + scheduled occurrence prevents duplicate logical runs.
- `Artifact(id,runId,remoteId,encryptionKeyRef,sizeBytes,checksum,createdAt)` — Operator read metadata only; worker create. The artifact content is never stored in metadata.
- `RestoreTest(id,artifactId,targetLabel,isolated,checksumResult,verificationResult,startedAt,finishedAt,result)` — Operator read/approve; worker create/update.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact tokens, passwords, keys and database contents.

All entities carry stable IDs, business/source scope and created/updated timestamps. Foreign keys prevent an artifact or restore test from referencing another source's run. Exact PostgreSQL types, indexes and retention constraints are implemented after BG-01 to BG-05 close. Financial values are not part of this pilot.

## State flow and invariants

`scheduled → dumping → encrypted → uploaded → verified → retention_checked`

- Scheduler claims an approved occurrence: `scheduled → dumping`.
- Non-empty dump and successful encryption: `dumping → encrypted`.
- Successful Drive upload: `encrypted → uploaded`.
- Post-upload checksum verification: `uploaded → verified`.
- Approved retention action: `verified → retention_checked`.
- Any failed step moves to `failed`; an authorized retry creates a new attempt under the same run ID. `retention_checked` is terminal for the pilot.

Reject actions that do not apply to the current state. A failed provider action preserves retryable state and visible failure evidence. No restore can target the source connection or an unmarked target. No unapproved deletion is allowed.

## Security and privacy model

- Single-business scope. Every metadata query checks source/business ownership; there are no public routes.
- Worker uses a read-only, least-privileged PostgreSQL account and a Drive credential restricted to the approved destination. Operator configuration is protected by the host/OS or an operator-only maintained auth mechanism if a UI is supplied.
- Secrets and encryption-key references live in server-side secret storage/environment; values are never committed, logged or exported. Rotate temporary credentials at handover.
- Validate hostnames, ports, identifiers, file sizes and retention values. Parameterize metadata queries and avoid private-network URL fetching.
- Encrypt artifacts before upload, verify checksums after upload and before restore, and keep metadata backups separate from artifact encryption keys.
- Use synthetic or explicitly authorized data before production. Agree retention/deletion, access logs and third-party processing with the client.

## Product-specific safety / design decisions

- Backup success is not proven restore; F4 must pass before a restorable claim.
- MySQL and Telegram are later-phase decisions, not hidden pilot requirements.
- A Drive outage or denied scope produces a visible retryable failure, never a fabricated success.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
