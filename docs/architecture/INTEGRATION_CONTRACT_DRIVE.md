# Integration contract — Google Drive (BackupGuard)

Status: **proposed; account, folder and OAuth/service-account access not yet confirmed**. Owner: Client technical owner + Studio lead. Close BG-02 before build.

| Item | Contract |
|---|---|
| Provider / direction | Google Drive API; outbound encrypted backup artifact and metadata to one client-owned folder. No restore reads from any other folder. |
| Sandbox vs live | Test Google account/folder and synthetic database first; live only after client approval and an isolated restore demonstration. |
| Credentials / scopes | Least-privileged OAuth/service-account credential stored server-side, restricted to the approved Drive destination/scope; rotate at handover. |
| Callback | No webhook is required. Upload uses the Drive file ID and checksum response as evidence. |
| Idempotency | Backup run ID is the idempotency key; replay returns the existing Drive file ID and cannot create a second artifact. |
| Failure / timeout | Auth denial, quota, folder permission, timeout or checksum mismatch sets `failed` with sanitized evidence and no successful backup claim. |
| Retry | Bounded backoff for transient upload failures; permanent failures stop for operator review. Manual retry reuses the run ID. |
| Data limits | Only the encrypted artifact, checksum, size and approved metadata are uploaded; plaintext database content and keys are never sent to Drive. |
| Restore evidence | Restore reads only the approved artifact into the isolated target and records checksum/restore verification; Drive access is not a substitute for a restore test. |
