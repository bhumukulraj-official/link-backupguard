# Architecture Decision Records — BackupGuard

These records cover the bounded pilot only. A change to MySQL, Telegram or a multi-tenant service requires a new record and a scope/price review.

## ADR-001 — Worker/CLI and operating-system scheduler

- **Status:** Accepted
- **Context:** The pilot must configure one PostgreSQL source, run a daily backup, show/export run history and demonstrate a restore. It does not need a customer-facing web application. The price is ₹25,000 and the buyer is a small SaaS/agency.
- **Decision:** Build one Python worker/CLI with a small operator-only command surface. Use the host's maintained scheduler (cron or systemd timer) for the daily run. Use PostgreSQL's maintained dump tooling rather than inventing a logical export format. Keep the scheduler and worker in one deployable unit.
- **Consequences:** There is no browser UI, public signup or always-on web service to secure. The client must provide a supported Python runtime and a host that can reach PostgreSQL and Google Drive. Long-running dump/restore work is not forced into a serverless request. Exact supported versions are pinned during implementation after BG-01 is closed.

## ADR-002 — Encrypted Drive artifacts and separate run metadata

- **Status:** Accepted
- **Context:** Backup artifacts can contain sensitive business data, while the operator needs queryable run and restore evidence. The source database should not be modified to hold backup metadata.
- **Decision:** Store encrypted artifacts in the single approved Drive destination. Store `BackupRun`, `Artifact` and `RestoreTest` metadata in a separate PostgreSQL schema/database owned by the backup service. Persist stable IDs, source scope, timestamps, checksum, size, remote ID, attempt count and sanitized last error. Reference secrets by key/secret ID, never by value.
- **Consequences:** Metadata remains queryable without exposing artifact contents. The client must back up the metadata store and manage encryption-key recovery. Losing the key makes artifacts unrecoverable; this must be explicit in handover. Database and Drive retention are separate decisions.

## ADR-003 — Worker-only, least-privileged access

- **Status:** Accepted
- **Context:** There is one human operator and no public user journey. The highest risks are excessive database privilege, leaked Drive credentials and accidental restore over the source.
- **Decision:** Use an OS/service account for the worker and one operator-only configuration path. Use a read-only, least-privileged PostgreSQL account for dumps and a narrowly scoped Drive credential for one destination. Require an explicit isolated-target flag and connection comparison before restore. Redact secrets and database contents from logs/exports.
- **Consequences:** No application user table, OTP or public authentication flow is needed. OS access, secret rotation and service-account ownership become handover items. Any future web UI or multi-user access needs a new ADR.

## ADR-004 — One Drive integration, scheduled work and idempotent retries

- **Status:** Accepted
- **Context:** The original idea also mentioned MySQL and Telegram. At ₹25,000, two database engines and two external APIs would put the restore proof at risk. Drive is the only outside API required for the core job.
- **Decision:** Integrate only Google Drive in the pilot. Run the daily job through the OS scheduler with a bounded job record. Use a unique run ID and Drive idempotency/check-before-create logic so a retry cannot duplicate an artifact. Retry transient failures with bounded exponential backoff; stop permanent failures for operator review. Perform restore as an operator-approved synchronous job with visible status, not as an unattended schedule.
- **Consequences:** MySQL and Telegram are deferred to a later priced phase. The operator must review failures because there is no push notification in the pilot. Drive outage leaves a visible retryable run rather than a false success. Any future notification or second database engine needs its own integration contract and ADR.
