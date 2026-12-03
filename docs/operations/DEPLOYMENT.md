# Deployment, integrations and operations — BackupGuard

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, Drive account, schedule or restore evidence exists yet. Runtime: one Python worker/CLI with the host's cron or systemd timer; there is no public web application. Exact commands below are proposed names to be pinned to the implementation at M1.

## Client-owned prerequisites

- One supported Linux host/VM with Python 3, outbound HTTPS to PostgreSQL and Google Drive, a non-root service account and enough temporary disk for one encrypted dump.
- One client-owned PostgreSQL source with a **read-only, least-privileged** account, one separate backup-metadata PostgreSQL database/schema, and one isolated restore target that is not the source.
- One client-owned Google Drive destination folder with a least-privileged OAuth/service-account credential (BG-02). The client pays hosting, Drive/storage and any later provider fees.
- Client technical owner supplies encryption-key custody/recovery decision, retention choice (BG-03/BG-05), host access, budget cap and escalation contact. No MySQL or Telegram account is required.

## Provider-specific readiness

Close BG-01 to BG-05 before activation: source version/size/connectivity, Drive folder/scopes/billing, encryption method/key storage/rotation, isolated restore target and RPO/RTO/retention. Verify the Drive contract in `../architecture/INTEGRATION_CONTRACT_DRIVE.md` against a test folder and synthetic database. A provider failure must remain a failed run, never a successful backup claim. MySQL and Telegram are later-phase decisions.

## Environment separation

Use separate synthetic development, staging and production sources, metadata stores, Drive folders and keys. Proposed environment/configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `BACKUP_SOURCE_DATABASE_URL` — read-only source connection reference.
- `BACKUP_METADATA_DATABASE_URL` — separate metadata connection reference.
- `BACKUP_DRIVE_FOLDER_ID`, `BACKUP_DRIVE_CREDENTIALS_FILE` — approved destination and credential reference.
- `BACKUP_ENCRYPTION_KEY_FILE` — key reference; never the key value in logs/exports.
- `BACKUP_SCHEDULE`, `BACKUP_RETENTION_DAYS`, `BACKUP_MAX_ATTEMPTS` — approved schedule/retention/retry limits.
- `BACKUP_RESTORE_TARGET_URL`, `BACKUP_RESTORE_ISOLATED_CONFIRM` — isolated-target guard; no default target.

Never commit real secrets, database contents or live tokens. Use a secret file/manager with OS permissions restricted to the service account.

## Proposed commands and deployment sequence

1. Pin Python and dependencies in a lockfile. Create a virtual environment and install with `python -m venv .venv && .venv/bin/pip install -r requirements.txt`. Validate configuration with `python -m backupguard config validate` and test source/Drive permissions with synthetic data.
2. Provision the metadata schema using a controlled migration command (proposed `python -m backupguard db migrate`). Back up the metadata store before migration. Restrict network access and file permissions.
3. Deploy the staging worker. Run the proposed `python -m backupguard run --once` and `python -m backupguard runs export --format csv`. Verify a failed Drive/permission path and confirm no duplicate artifact on retry.
4. Install the approved cron/systemd schedule only after staging passes (illustrative cron: `15 2 * * * /opt/backupguard/.venv/bin/python -m backupguard run --scheduled`). Configure bounded retries and the operator review path. The client approves third-party charges before activation.
5. Deploy production with the same pinned version. Record version, configuration checksum and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or metadata restore.
6. Perform one operator-approved isolated restore using proposed `python -m backupguard restore --run-id <id> --target <isolated-target> --confirm-isolated`, then verify checksum and application-level sample data. Record RPO/RTO evidence; never restore over production first.

## Backups, retention and recovery ownership

The client technical owner owns the metadata backup, encryption-key recovery and isolated restore target. Proposed baseline: encrypted daily metadata/configuration backup with seven daily copies, separate from artifact keys, until BG-05 sets the agreed retention. The worker applies artifact retention only after `verified`; no unapproved deletion is allowed. The client accepts the recovery point/time and data-loss window in writing. A lost encryption key makes artifacts unrecoverable and must be called out at handover.

## Monitoring and cost control

Observe last successful run, failed/old runs, dump duration/size, local disk headroom, Drive errors/quota and metadata growth. The operator reviews the run/error log and export; there is no Telegram alert in this pilot. Alert through one client-approved channel without database contents or secrets. Stop repeated permanent failures for operator review and pause uploads at the approved storage/budget cap.

## Minimal incident runbook

- **Drive outage/expired credential:** pause external writes, preserve the failed run, rotate/re-authorize and replay the same run ID after recovery; verify no duplicate artifact.
- **Source/metadata failure:** stop the schedule, preserve logs, verify read-only source access and restore metadata from the latest approved copy if needed.
- **Key/credential exposure:** stop jobs, revoke affected credentials, rotate keys under the approved recovery procedure and assess affected artifacts with the client.
- **Bad deploy/retention issue:** stop the schedule, compare version/configuration, roll back only if metadata-compatible; otherwise forward-fix or restore with approval.

Support contact, production host, actual commands, health check, observability destination and recovery test results are required at handover and currently **not supplied**.
