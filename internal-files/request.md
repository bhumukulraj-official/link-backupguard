# Request — BackupGuard

Planning record for the studio seed. This is the job a client would submit. No Nestlancer client account is attached yet.

- Repo name: `link-backupguard`
- Source pack: `nestlancer-documentation/projects/33-backupguard`
- Request category: `custom`
- Intended buyer: SaaS Startup / Agency

## Title
BackupGuard - PostgreSQL Backup to Drive

## What was asked
Small companies never backup DB. The original business claims are supplied assumptions, not independently validated market statistics.

## Build concept
one approved PostgreSQL source is dumped, encrypted and uploaded daily to one client-owned Drive destination; the operator reviews the run and proves one isolated restore.

## Requirements
- **F1:** Configure one approved PostgreSQL source with a least-privileged account and a tested connection.
- **F2:** Create an encrypted daily backup to one client-approved Drive destination, with checksum and run record.
- **F3:** Let the operator review run history and export a sanitized run record; no database contents or secrets are exported.
- **F4:** Document and demonstrate one restore into an explicitly isolated database, with checksum and representative-data verification.

## Budget the request would carry
- Proposed: ₹25,000
- Same amount in paise for `POST /requests`: 2500000
- Currency: INR
- Flexible: no, until a client negotiates
- Deadline: not set

## Still open before seed
- Nestlancer client account (name, email, company)
- Preferred start date and deadline
- Whether budget min/max should differ from the proposed total
