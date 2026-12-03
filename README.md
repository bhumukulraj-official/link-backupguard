# BackupGuard - PostgreSQL Backup to Drive

- Provisional development budget: **₹25,000** (bounded pilot MVP); within the ₹25,000–₹35,000 project range. Tax treatment is unconfirmed.
- Intended buyer: SaaS Startup / Agency. This describes a target persona, not a verified customer.
- Build concept: one approved PostgreSQL source is dumped, encrypted and uploaded daily to one client-owned Drive destination; the operator reviews the run and proves one isolated restore.
- Pilot boundary: MySQL and Telegram are deferred to a later priced phase. No database contents or secrets are sent to a notification service or written to logs.
- Client preview: synthetic configuration and run evidence cover the pilot. No live provider account is assumed.

## Read in order
1. [product/PILOT_SPEC.md](docs/product/PILOT_SPEC.md) — BRD, per-feature FRD behavior and owned open decisions.
2. [product/PRD.md](docs/product/PRD.md) — Users, pilot features, journey and success evidence.
3. [product/SCOPE.md](docs/product/SCOPE.md) — Included/excluded work, provisional budget, milestones and change control.
4. [architecture/ADR.md](docs/architecture/ADR.md) and [ARCHITECTURE.md](docs/architecture/ARCHITECTURE.md) — Accepted decisions, modules, data, state flow and security.
5. [engineering/TESTING_STRATEGY.md](docs/engineering/TESTING_STRATEGY.md) — Pass/fail acceptance cases and release gate.
6. [operations/DEPLOYMENT.md](docs/operations/DEPLOYMENT.md) — Environment, integration onboarding, deployment, backups and incident response.
7. [handover/HANDOVER.md](docs/handover/HANDOVER.md) — Delivery evidence, ownership transfer and unresolved decisions.
