# 00 — Playbook · BackupGuard (for the human)

Prompt-folder files live in `ai-prompts/`. Doc paths are relative to the repo root. Feed the prompts to a coding agent one stage at a time, in the order below. Nothing here is built yet.

## 1. Product, stack, gates
- **Product:** BackupGuard, a ₹25,000 bounded pilot. One Python worker/CLI dumps one approved PostgreSQL source daily, encrypts it, uploads it to one client-owned Google Drive folder, lets the single Operator review/export a sanitized run log, and proves one restore into an isolated database (`docs/product/PILOT_SPEC.md`).
- **Stack:** Python worker/CLI + cron/systemd + PostgreSQL dump tooling + Google Drive API + separate PostgreSQL metadata store; no web app. Versions are `OPEN` (BG-01) and pinned at scaffold.
- **Gates (`docs/product/SCOPE.md`):** M1 scope feasibility (access, key owner, retention, isolated target confirmed; F1 connection test passes) · M2 reviewable pilot (F1–F4 on staging with failure evidence and sanitized export) · M3 handover (acceptance results, repo, deployment instructions, metadata backup, isolated restore evidence, named signatory).

## 2. Run order
Order is numeric. **Exception stated for clarity: `16` must be finished before any `20+` prompt.** Commit after each green stage. Use a fresh chat where marked.

| # | Prompt | Mode | Fresh chat | Attach | Artifact | Checkpoint question |
|---|---|---|---|---|---|---|
| 1 | `10-discovery-spec-lock` | Read-only / Plan | yes | all docs, 01, 02 | `_state/SPEC-LOCK.md` | Have the owners answered the 7 questions and approved or replaced every ASSUMPTION? |
| 2 | `11-plan` | Plan | no | docs, SPEC-LOCK | `_state/PLAN.md` | Do you approve the slices, the dependency list and the command names? |
| 3 | `12-scaffold` | Agent | no | PLAN | project skeleton, first commit | Do the real format/lint/type/test commands run green? Fill the Commands block in `01`. |
| 4 | `13-ci-guardrails` | Agent | no | PLAN | CI, CODEOWNERS, PR template | Have you set branch protection and reviewers (human-only)? |
| 5 | `14-data-model` | Agent | no | ARCHITECTURE, PLAN | metadata schema, migrations | Do constraints match ARCHITECTURE and the data model? |
| 6 | `15-auth-permissions` | Agent | no | PILOT_SPEC roles | operator guard, denial audit | Is "who is the operator" approved in SPEC-LOCK? |
| 7 | `16-cross-cutting-foundations` | Agent | no | 02 §S1,§S5,§S6 | logger, redaction, error shape, config, retry helpers | Does redaction have tests that fail without it? |
| 8 | `20-feature-F1` | Plan then Agent | no | PILOT_SPEC F1 | source config + connection test | Is this clean enough to be the golden example? |
| 9 | `21-feature-F2` | Plan then Agent | no | F2, Drive contract | dump → encrypt → upload port → run state machine | Is crypto choice approved (BG-03)? |
| 10 | `22-feature-F3` | Agent | no | F3 | run history and export | Does an export contain only the listed fields? |
| 11 | `23-feature-F4` | Plan then Agent | no | F4 | isolated restore | Is the target marked isolated by the owner (BG-05)? |
| 12 | `30-integration-google-drive` | Agent | no | Drive contract | real Drive adapter, contract tests | Is a test Google account and folder supplied (human-only)? |
| 13 | `35-background-work` | Agent | no | ADR-001, ADR-004 | scheduled entry point, retry/backoff | Is BG-04 schedule and zone approved? |
| 14 | `38-ui-states-and-a11y` | Agent | no | PILOT_SPEC empty/error states | CLI output states | Is CLI-only confirmed (otherwise a UI ADR first)? |
| 15 | `39-privacy-consent-retention` | Agent | no | S3, BG-04 | retention evaluation, data inventory | Is deletion still record-only until approved? |
| 16 | `50`–`52` | Agent | no | TESTING_STRATEGY | unit gap tests, integration tests, e2e | Do case IDs appear in test names? |
| 17 | `53-negative-security-privacy-tests` | Agent | **yes** | docs only (not the code) | negative tests | Did a human review every test? |
| 18 | `54`, `55` | Agent | no | TESTING_STRATEGY | race/replay tests; `docs/engineering/TEST_EVIDENCE.md` | Is anything marked passed without a run? |
| 19 | `56`, `57` | Agent | no | S4, S12 | a11y (UI only), perf smoke | Are numbers recorded with commands? |
| 20 | `60`–`63` | Agent / read-only | `61`, `62` yes | the diff | review findings | Who is the named human reviewer? |
| 21 | `70`–`73` | Agent (staging, docs only) | no | DEPLOYMENT, HANDOVER | staging record, runbook, handover pack, gate audit | Which gate items need the client? |
| — | `90`–`93` | Agent | yes | as needed | bugfix, change request, resume, dependency update | — |

Use `92-resume-context` in any new chat. Note: `.gitignore` currently ignores `_state`, so `ai-prompts/_state/*` is not committed. Decide whether to un-ignore it (step `12` asks) or carry the files yourself.

## 3. Traceability: case → prompt → level
Doc IDs come from `docs/engineering/TESTING_STRATEGY.md`. IDs marked † are suite labels for unnamed checks in that file and `PRD.md`.

| Case | Meaning | Owning prompt(s) | Level |
|---|---|---|---|
| BG-F1-P | Source saves, version shown, schedule activatable | 20; journey in 52 | integration (+unit validators), e2e |
| BG-F1-F | Bad password/host/port/TLS/version stays inactive; over-privileged rejected; no secret logged | 20; 53 | unit, integration |
| BG-F2-P | Non-empty encrypted artifact, checksum, size, Drive file ID, `BackupRun`; post-upload checksum matches | 21, 30; 52 | integration, contract, e2e |
| BG-F2-F | Dump/disk/encryption/Drive/checksum failure → `failed`; retry no duplicate | 21, 30, 54 | unit, integration |
| BG-F3-P | Filter by date/status; JSON/CSV with listed fields | 22; 52 | integration, e2e |
| BG-F3-F | True empty state; retryable failed export; non-operator denied; export clean | 22, 53 | unit, integration |
| BG-F4-P | Verified artifact restores to isolated target; checksum and count match; `RestoreTest` recorded | 23; 52 | integration, e2e |
| BG-F4-F | Checksum/target/verification failure recorded; source-equal or unmarked target blocked pre-write | 23, 53 | unit, integration |
| BG-S1† | Every allowed transition passes, every other rejected | 21, 50 | unit (property-based if available) |
| BG-S2† | Same scheduled event twice → one logical run, no duplicate artifact | 35, 54 | integration |
| BG-S3† | Worker killed after metadata persisted, before upload completes → consistent history on retry | 54 | integration |
| BG-S4† | `verified → retention_checked` only under approved rule; no unapproved deletion | 39 | unit, integration |
| BG-X1† | Anonymous/non-operator denied for configure, history, export, restore | 15, 53 | integration |
| BG-X2† | No passwords, tokens, keys, rows in logs, exports, errors | 16, 53 | unit, integration |
| BG-X3† | Token expiry, denied scope, timeout, rate limit → visible retryable failure | 30, 54 | contract, integration |
| BG-X4† | Daily encrypted metadata backup restored into isolated storage; one `BackupRun`/`RestoreTest` verified before M3 | 71 | integration, drill evidence |
| BG-X5† | Restore evidence records environment, checksum, isolation check, reviewer; no production restore | 23, 55 | integration, evidence |
| BG-X6† | One normal backup, one failed dump/upload, one permission failure, one isolated restore | 52 | e2e |
| BG-G1† | No unresolved critical/high defect; owner approves F1–F4 and the PostgreSQL-only/Drive-only boundary | 73 | gate audit |

Total: 19 cases (8 doc IDs, 11 suite labels).

## 4. Open-decision register (IDs per `docs/product/PILOT_SPEC.md` §3)
Run `10` first. The owner answers before any gated prompt. Gated prompts record an approved assumption in `_state/SPEC-LOCK.md` or stop.
| ID | Decision | Owner | Status | Gates |
|---|---|---|---|---|
| BG-01 | PostgreSQL versions, hosting, connection method | Client technical owner | Open — blocker | 11, 12, 14, 20, 23, 57, 70 |
| BG-02 | Drive account, folder, scopes, billing owner | Client owner | Open — blocker | 11, 21 (real Drive only), 30, 70 |
| BG-03 | Encryption method, key storage, rotation, recovery owner | Client technical owner + Studio lead | Open — blocker | 11, 21, 23, 70, 71, 72 |
| BG-04 | Schedule, time zone, retention, acceptable recovery point | Client owner | Open — blocker | 14, 35, 39, 71, 21 acceptance |
| BG-05 | Isolated restore target and verification query/count | Client technical owner | Open — blocker | 23, 52, 70, 71 |
| BG-06 | MySQL and Telegram deferred | Studio lead + Client owner | Resolved for pilot | do-not-build line in every build prompt; 91 |
| BG-07 | Named signatory, evidence format | Client owner | Open — blocker | 55, 72, 73 |
| BG-08 | Tax, revisions, warranty, IP terms | Studio lead + Client owner | Open — commercial gate | 63, 72, 73, 91 |
Suite-level assumptions (not doc IDs, listed in `10`): operator identity, CLI-only surface, metadata backup ownership, alert channel, retention action (record-only vs delete), retry resume point.

## 5. Human-only tasks
Create the test Google account, folder and credentials; provide a synthetic PostgreSQL source with read-only and over-privileged accounts, a metadata database and an isolated restore target; decide key custody; approve retention and deletion; set branch protection and reviewers; legal review; any production host, credential, DNS, schedule activation or real client data; client third-party charge approval; named signatory acceptance; marking any payment received.

## 6. Operating the agent safely
Use a sandbox or dev container. No auto-accept for destructive commands. No production credentials, real client databases or real Drive accounts in any session. Keep `.env*`, key files, Drive credential files and dump directories out of agent context (`.cursorignore`). Read every file in each diff before committing. Record the tool and model in the PR description.

## 7. Working rules
One stage per chat for long stages. Commit after each green stage. Use Plan mode for `10`, `11`, `91` and the review prompts. Run `53` and `62` in fresh chats. If the agent drifts, revert and refine the prompt rather than patching with follow-ups.

## 8. Skipped prompts
- `32-payments` — Skipped: no payments (`docs/product/SCOPE.md`).
- `33-files-and-storage` — Skipped: no user uploads and no PDF/DOCX export; exports are JSON/CSV (F3). Temp-file and artifact handling lives in `21` and `30`.
- `34-llm-features` — Skipped: no model calls.
- `36-realtime-or-live-updates` — Skipped: no realtime requirement; the operator reviews run history.
- `31` is unused (the only integration is `30`).
- Conditional, not skipped: `38` and `56` run in CLI mode; `56` is a full pass only if the owner approves a UI.

## 9. Known doc gaps and standards conflicts
1. **ID numbering conflict:** `PILOT_SPEC.md` §3 has BG-04 = schedule/retention/RPO and BG-05 = isolated target. `HANDOVER.md` and `internal-files/quote-and-cost.md` swap them. The suite follows `PILOT_SPEC.md`; owners confirm in `10`.
2. **UI contradiction:** ADR-001 says no browser UI; `ARCHITECTURE.md` and `SCOPE.md` allow an operator-only surface "if the client chooses"; ADR-003 requires a new ADR for any UI. Suite default: CLI only.
3. **Operator identity is undefined** for a CLI (host/OS vs maintained auth). Needed for `AuditEntry.actor`.
4. **Retention is ambiguous:** `retention_checked` is terminal and "approved retention action" may delete Drive files, yet "no unapproved deletion" applies. Suite default: record-only until written approval.
5. **Retry semantics:** "new attempt under the same run ID" does not say where it resumes. A re-dump has a different checksum from an already-uploaded file. Suite default: resume from the last durable step, never delete or overwrite a remote file; mismatch → `failed` for operator review.
6. **Scheduled-occurrence column** is required by the uniqueness rule but absent from the conceptual `BackupRun` fields.
7. **Metadata backup** (daily encrypted copy, seven copies) is in `DEPLOYMENT.md`, `HANDOVER.md` and `TESTING_STRATEGY.md`, but no feature owns it. Suite default: documented procedure plus a drill in `71`, no new feature.
8. **Alerting:** `DEPLOYMENT.md` says alert through one client-approved channel while the pilot has no notification channel. Suite default: none built.
9. **Health check:** required at handover, "not supplied". Suite default: a CLI status command, owner-approved.
10. **Evidence location:** `TESTING_STRATEGY.md` says record results in that file; this suite writes a new `docs/engineering/TEST_EVIDENCE.md` and proposes a pointer. Humans decide.
11. **`.gitignore` ignores `_state`**, so planning state is not committed.
12. **Baseline conflict (SSRF):** the baseline blocks private ranges; database hosts are often private. Suite: approved-source match, block link-local/metadata, private allowed only with owner confirmation (BG-01).
13. **Baseline conflict (sessions, CSRF, consent):** N/A, no sessions or data principals. Recorded in `02-STANDARDS.md`.
14. `ARCHITECTURE.md` says to implement types and retention constraints "after BG-01 to BG-05 close"; `DEPLOYMENT.md` mentions `requirements.txt` while standards require a lockfile; hashed `requirements.txt` satisfies both.

## 10. For the client's counsel
DPDP roles (client vs studio as processor) and the 13 May 2027 commencement; erasure requests versus existing backups; whether artifacts may hold children's, health or financial data; Google Drive as a processor and data location; breach-notification duties; tax treatment (BG-08); contract, warranty and IP terms. The suite never claims compliance.
