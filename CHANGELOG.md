# Changelog

All notable changes to this project. Format based on "Keep a Changelog"; versions follow `v<major>.<minor>.<patch>-stage<N>` (see `docs/branching-strategy.md`).

## [Unreleased]

Nothing yet.

## [1.0.0-stage4] - 2026-11-28 (Stage 4: React client and final review)

Merged in PRs #35 (P0 Suhasini), #36 (A1 Akshaya), #37 (G1 Geethika), #38 (S1 Suhasini), #41 (Geethika's reviewer notes) and the release PR #39; tagged `v1.0.0-stage4` with CI green on `main` after Akshaya and Geethika commented "approved for release" (decision D4). Review note: `docs/review/stage-4-review.md`.

### Added
- React client `frontend/` (React + Vite, ADR-011) for all three roles (SRS 3.1, UI-01..UI-05):
  - USER: dashboard and wallets, transfer, pay merchant, history and transaction detail (A1 Akshaya, S1 Suhasini);
  - MERCHANT: account, payments received, statistics (S1 Suhasini);
  - ADMIN: users & merchants, wallets with freeze/unfreeze/deactivate (A1 Akshaya); test funding, transactions & ledger entries, reversal, reconciliation, statistics (G1 Geethika).
- Money stays integer paise in the client (string parsing, Indian formatting identical to the backend, guard tests); one idempotent submit hook `useFinancialSubmit` for every money form (same key on retry, button disabled in flight); the client never computes a balance.
- `displayName` in the login response (decision D3).
- CI jobs "Frontend (lint, types, tests, build)" and "Frontend integration (real backend)"; the integration test drives the real backend through the client's API modules and ends with reconciliation PASS.
- Stage 4 review material in `docs/review/`: audit, demo environment and script, one demo guide per member (rehearsal 16/16, 12/12 and 14/14 PASS), local-check, brain-query and traceability write-ups, this release's review note.
- `simulate-transfer -Evaluate` Stage 4 runs (TQ-7) in `docs/testing/stage-4-skill-evaluation.md`: Run 1, Run 2 on final `main` and the Run 3 rehearsal all Overall PASS.
- Brain: [[react-client-money-and-idempotency]], Stage 4 project note and AI-session notes for every member.

### Changed
- Version 1.0.0 (`pom.xml`, OpenAPI info); `docs/api/openapi.json` regenerated.
- Branch protection on `main` (1 approving review, required CI checks, applies to admins; decision D5); the two frontend jobs are required checks as well.
- README, user guide and traceability matrix cover the client (UI rows).
- The simulate-transfer skill no longer hard-codes the jar version.

### Fixed
- DEF-007: the frontend CI job ran on Node 20, which Vitest 5 and jsdom 31 do not support; CI now uses Node 24 and `engines` requires `^22.22.2 || >=24.15.0`.

## v0.3.0-stage3 - 2026-11-27 (Stage 3: Testing and CI)

Merged in PRs #23 (M1 Akshaya), #24 (M2 Geethika), #25 and #26 (M3 Suhasini), #27 and #28 (CI results and review notes), then tagged `v0.3.0-stage3` with CI green on `main`.

### Added
- Complete REST API from SRS Table 3-1: registration and login with JWT, wallets, admin directory and wallet status, idempotent test funding, transfers, merchant payments, reversals, reconciliation, statistics, user and merchant views, `GET /api/v1/health` (M1 Akshaya, M2 Geethika, M3 Suhasini).
- Double-entry ledger engine as the sole writer of entries and balances; immutability triggers; FAILED transactions for rejected operations.
- `BEGIN IMMEDIATE` transaction manager (ADR-009); `503 SERVICE_BUSY` with `Retry-After` on write-lock timeout.
- 153 automated tests: unit, integration, API, security matrix, concurrency, failure injection, busy lock, durability (kill and restart), OpenAPI coverage, architecture rules, brain and skill validators; JaCoCo rule (>= 70% on the financial modules; 96.5% overall).
- Performance benchmark for NFR-PERF-01..03 (manual run, results in `docs/testing/test-execution-report.md`).
- Skills: `local-check` script (SK-02) and `simulate-transfer` script with evaluation cases (SK-01); brain skills updated.
- CI on every pull request: build, Checkstyle lint, tests + coverage, gitleaks, SKILL.md validation, brain validation, local-check.
- ADR-008 (currencies INR/USD and per-transaction limit), ADR-009, ADR-010.
- Documentation: README, user guide, branching strategy, module docs, test plan, test execution report, defect log, skill evaluations, CI plan, traceability matrix with issues and PRs, OpenAPI spec and Postman collection.
- Brain: frontmatter schema, 9 new notes (every member), Stage 1-3 review notes, AI-session notes.

### Changed
- Brain: 17 distilled Stage 1 research notes moved from `inbox/` to `research/`; 18 broken wikilinks fixed.
- `local-check` now calls `GET /api/v1/health` as required by SRS SK-02 (was `/actuator/health`).
- Spring Boot Actuator removed (health is the SRS endpoint, which reads the database).

### Fixed
- DEF-001 .. DEF-006, each with a regression test or evaluation (`docs/testing/defect-log.md`).

### Removed
- The unreviewed `stage3-handoff` branch (deleted from GitHub at the team's request after the audit; a backup bundle was kept locally).

## v0.2.0 - Stage 2: Design (merged in PR #4, 2026-11-26, no tag)
- Architecture, component, database and sequence designs; ADR-001..ADR-007; brain-refine, brain-query, first local-check skill; 7 distilled notes; development plan; traceability matrix.

## v0.1.0 - Stage 1: Requirements (merged in PRs #1-#3, 2026-11-21..26, no tag)
- SRS v1.2; brain vault (PARA, index, log); 17 research notes by all members; brain-ingest skill; AGENTS.md; Maven skeleton and CI skeleton.
