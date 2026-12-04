# PROGRESS — BackupGuard

Build agents update this file at the end of every stage. Status values: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED (<reason>)`. Case status values: `NOT RUN`, `PASS (<evidence ref>)`, `FAIL (<ref>)`. Never mark a case `PASS` without a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

## Prompts
| Prompt | Stage | Status | Commit |
|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | |
| 11-plan | Start | NOT STARTED | |
| 12-scaffold | Start | NOT STARTED | |
| 13-ci-guardrails | Start | NOT STARTED | |
| 14-data-model | Start | NOT STARTED | |
| 15-auth-permissions | Start | NOT STARTED | |
| 16-cross-cutting-foundations | Start | NOT STARTED | |
| 20-feature-F1 | Build | NOT STARTED | |
| 21-feature-F2 | Build | NOT STARTED | |
| 22-feature-F3 | Build | NOT STARTED | |
| 23-feature-F4 | Build | NOT STARTED | |
| 30-integration-google-drive | Build | NOT STARTED | |
| 35-background-work | Build | NOT STARTED | |
| 38-ui-states-and-a11y | Build | NOT STARTED | |
| 39-privacy-consent-retention | Build | NOT STARTED | |
| 50-unit-test-gap-pass | Test | NOT STARTED | |
| 51-integration-tests | Test | NOT STARTED | |
| 52-e2e-acceptance | Test | NOT STARTED | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | |
| 55-test-evidence-register | Test | NOT STARTED | |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | |
| 57-performance-smoke | Test | NOT STARTED | |
| 60-self-review-and-human-pass | Review | NOT STARTED | |
| 61-security-review | Review | NOT STARTED | |
| 62-independent-review | Review | NOT STARTED | |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | |
| 70-deployment-staging | Ship | NOT STARTED | |
| 71-backup-restore-runbook | Ship | NOT STARTED | |
| 72-handover-docs | Ship | NOT STARTED | |
| 73-release-gate-audit | Ship | NOT STARTED | |
| 90-bugfix, 91-change-request, 92-resume-context, 93-dependency-update | Utility | on demand | |

## Acceptance cases
IDs marked † are suite labels for unnamed checks in `docs/engineering/TESTING_STRATEGY.md` and `docs/product/PRD.md`.
| Case | Owning prompt(s) | Level | Status |
|---|---|---|---|
| BG-F1-P | 20; 52 | integration, e2e | NOT RUN |
| BG-F1-F | 20; 53 | unit, integration | NOT RUN |
| BG-F2-P | 21, 30; 52 | integration, contract, e2e | NOT RUN |
| BG-F2-F | 21, 30, 54 | unit, integration | NOT RUN |
| BG-F3-P | 22; 52 | integration, e2e | NOT RUN |
| BG-F3-F | 22, 53 | unit, integration | NOT RUN |
| BG-F4-P | 23; 52 | integration, e2e | NOT RUN |
| BG-F4-F | 23, 53 | unit, integration | NOT RUN |
| BG-S1† | 21, 50 | unit | NOT RUN |
| BG-S2† | 35, 54 | integration | NOT RUN |
| BG-S3† | 54 | integration | NOT RUN |
| BG-S4† | 39 | unit, integration | NOT RUN |
| BG-X1† | 15, 53 | integration | NOT RUN |
| BG-X2† | 16, 53 | unit, integration | NOT RUN |
| BG-X3† | 30, 54 | contract, integration | NOT RUN |
| BG-X4† | 71 | integration, drill | NOT RUN |
| BG-X5† | 23, 55 | integration, evidence | NOT RUN |
| BG-X6† | 52 | e2e | NOT RUN |
| BG-G1† | 73 | gate audit | NOT RUN |

## Decisions and deviations
(none yet — record each approved assumption, ADR and deviation here with date and approver)
