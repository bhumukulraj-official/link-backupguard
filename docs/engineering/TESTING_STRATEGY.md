# Testing and acceptance — BackupGuard

Status: **cases defined; execution not yet recorded**. Evidence must use client-approved synthetic or explicitly authorized data. The release gate is not passed until every case below has a result, fixture, timestamp, environment, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| BG-F1-P / BG-F1-F | Configure one PostgreSQL source | **Pass:** an approved PostgreSQL fixture with a least-privileged account saves successfully; the connection test shows the supported version and the schedule can be activated. | **Fail:** wrong password, unreachable host, invalid port, disabled TLS requirement or unsupported version leaves the source inactive, shows a sanitized error and writes no secret to logs. An over-privileged account is rejected. |
| BG-F2-P / BG-F2-F | Create encrypted daily backup | **Pass:** a scheduled or approved manual run creates a non-empty encrypted artifact, checksum, size, Drive file ID and `BackupRun`; a second checksum check matches after upload. | **Fail:** dump failure, full local disk, encryption failure, Drive timeout/denied scope or checksum mismatch produces `failed` with sanitized evidence. Bounded retry does not create a duplicate Drive artifact. |
| BG-F3-P / BG-F3-F | Review/export run log | **Pass:** the operator filters by date/status and exports JSON/CSV with run ID, source label, status, timestamps, size, checksum and sanitized error code. | **Fail:** an empty filter shows a true empty state; a failed export is retryable; anonymous/non-operator access is denied; exports contain no password, token, key material or database row. |
| BG-F4-P / BG-F4-F | Demonstrate isolated restore | **Pass:** a verified artifact restores into the approved isolated target; checksum and a representative table/count match; `RestoreTest` records the evidence. | **Fail:** checksum mismatch, target connection failure or verification failure records `failed` and preserves evidence. A target matching the source, or lacking the isolated marker, is blocked before any write. |

## State and retry checks

- Verify every allowed transition in `PILOT_SPEC.md` §"State and action rules"; reject an action that does not apply to the current state.
- Run the same scheduled event twice and confirm one logical run with no duplicate external artifact.
- Kill the worker after metadata persistence but before upload completion; retry and confirm a consistent run/attempt history.
- Confirm `verified → retention_checked` occurs only under the approved retention rule and that no unapproved deletion occurs.

## Security and operational checks

- Anonymous and non-operator access to configuration, run history, export and restore is denied.
- Database credentials, Drive tokens, encryption keys and database contents are absent from logs, exports and error messages.
- Drive token expiry, denied scope, timeout and rate limit produce visible retryable failures, not false success.
- A daily encrypted metadata backup is restored into isolated storage and one representative `BackupRun`/`RestoreTest` is verified before M3.
- The restore evidence records the tested PostgreSQL/Drive environment, artifact checksum, target isolation check and reviewer. No production restore is used as a test.

## Release gate / evidence register

No unresolved critical/high security or data-loss defect is accepted. The business owner approves F1–F4, the PostgreSQL-only/Drive-only boundary and the deferred MySQL/Telegram phase. Record actual results below during implementation; all current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Backup evidence | Run ID, encrypted artifact reference, checksum, size and sanitized Drive result |
| Restore evidence | Isolated target label, checksum result, representative verification and sanitized log/screenshot |
| Handover | Accepted limitations, retention/key owner, restore procedure and client signatory |
