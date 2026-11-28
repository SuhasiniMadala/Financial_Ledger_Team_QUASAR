# Stage 4 Review - Financial Ledger, Team QUASAR

SB-2 review note for Stage 4 (SDLC section 7: Review). Release `v1.0.0-stage4` (decision D4). Issue #34, release PR #39.

Plan and decisions: `docs/review/stage-4-audit.md`. Demo order: `docs/review/stage-4-demo-script.md`. This note only states results that were actually run and recorded in the files linked below.

## 1. What Stage 4 delivered

| PR | Owner | Content | Review / merge |
|---|---|---|---|
| #35 (P0) | Suhasini | audit against SRS v1.2 and SDLC Stage 4, decisions D1-D6, plan cleanup | approved by Geethika, merged `2c17747` |
| #36 (A1) | Akshaya | React client foundation (`frontend/`, ADR-011), login/register, USER dashboard, ADMIN users & merchants and wallets, `displayName` in the login response (D3) | approved by Suhasini, merged `890cbdf` |
| #37 (G1) | Geethika | ADMIN test funding, transactions & ledger entries, reversal, reconciliation, statistics; demo environment, brain-query and traceability write-ups | approved by Suhasini, merged `1fa1325` |
| #38 (S1) | Suhasini | USER transfer, pay merchant, history; MERCHANT account, payments, statistics; two frontend CI jobs; real-backend integration test; simulate-transfer evaluation; demo guide and script; DEF-007 | approved by Geethika, merged `8c878c6` |
| #41 | Geethika | her reviewer notes in her 2026-11-28 AI-session note (replaced #40, which was closed) | approved by Suhasini, merged `0fe45cc` |
| #39 (R1) | Suhasini, with evidence from all three | rehearsal evidence, Run 2/3 of simulate-transfer, this note, CHANGELOG, version 1.0.0 | open at the time of writing |

## 2. SDLC Stage 4 deliverables and evidence

| Deliverable | Status | Evidence |
|---|---|---|
| 1. Live demonstration of the FRs in the React client (SRS 3.1, UI-01..UI-05) | rehearsed: Member 1 16/16 PASS, Member 2 12/12 PASS, Member 3 14/14 PASS | `docs/review/demos/member-1-auth-wallet.md`, `member-2-ledger.md`, `member-3-transfers-payments.md` |
| 2. `simulate-transfer` end-to-end (SK-01) | Run 1 (pre-integration), Run 2 (final `main` `8c878c6`) and Run 3 rehearsal: all **Overall PASS** (steps 1-6, E01-E14 PASS, E15 NOT RUN by design); safety refusals S1/S2 exit 2 | `docs/testing/stage-4-skill-evaluation.md` |
| 3. `local-check` live (SK-02) | Akshaya rehearsal: first run FAIL (5 test errors), second run on identical code **PASS** (154 tests, health UP, server stopped); CI job "local-check skill on a clean machine" green on `main` | `docs/review/local-check-demonstration.md` |
| 4. `brain-query` live | rehearsal answer recorded; Geethika checked the two main cited notes: **PASS** | `docs/review/brain-query-demonstration.md` |
| 5. Walk-through brain note -> requirement -> issue -> ADR -> code -> test -> PR | FR-CON-08 / FR-TRF-05 chain written up; test passes, line numbers and links checked | `docs/review/traceability-walkthrough.md` |
| 6. Final release tag | `v1.0.0-stage4` after the release PR is merged, CI is green on `main` and Akshaya and Geethika have commented "approved for release" | `CHANGELOG.md` `[1.0.0-stage4]` |
| SB-2 review note, TQ-7 results, CHANGELOG, AI-session notes | this note; TQ-7 in `stage-4-skill-evaluation.md`; one Stage 4 AI-session note per member in `brain/projects/ai-sessions/` | - |

## 3. Test results (final code)

| Check | Result | Where |
|---|---|---|
| `mvn -B verify` on version 1.0.0 | 154 tests, 0 failures, 0 errors, 0 skipped; 0 Checkstyle violations; coverage rule met; BUILD SUCCESS (2026-11-28 20:05, `financial-ledger-1.0.0.jar`) | this PR (R1) |
| Client: lint, typecheck, `npm test`, build | 111 tests in 12 files passed, build OK (2026-11-28) | S1 / R1 |
| Client against a real backend (`npm run test:integration`) | 6 passed, ends with reconciliation PASS (the 1 skipped test is the CI-only credentials check) | `stage-4-skill-evaluation.md` Run 2 |
| CI on every PR | 9 jobs: build, Checkstyle, tests + coverage, gitleaks, SKILL.md validation, brain validation, local-check, frontend (lint, types, tests, build), frontend integration (real backend) | `.github/workflows/ci.yml` |

The rehearsals checked stored balances, not only HTTP statuses (for example Member 3 rows 3, 4 and 6 and Member 2 row 3 were confirmed through the API). Reconciliation was run at the end of Member 2's rehearsal (row 11: PASS, 4 accounts, 5 transactions, 8 entries, 0 discrepancies, INR debits = credits ₹9,000.00) and by simulate-transfer Run 3 on Member 3's demo database (PASS, 0 discrepancies).

## 4. What worked

- **Audit before building.** A fresh `mvn -B verify` and an SRS walk-through (P0) showed that the backend was complete and that only the client, the live runs and the release were missing. That kept Stage 4 small and focused.
- **One client foundation first, then screens in parallel.** A1 provided the API client, the money helpers and `useFinancialSubmit`; G1 and S1 built their screens on it without conflicts.
- **The backend rules hold in the browser.** Money stays integer paise (string parsing, guard tests), every money form uses the same idempotent submit hook, and the client never computes a balance ([[react-client-money-and-idempotency]], ADR-011). The live retry test proved it: backend stopped, "Could not reach the server", backend restarted, **Retry (same request)** -> one transfer, balance reduced once (Member 3 row 4).
- **A real-backend integration test in CI** catches drift between the client and the API contract.
- **Recording failures instead of hiding them**: the first CI run of S1 (DEF-007), the first Run 2 attempt (a leftover server on port 8080) and Akshaya's first local-check run are all written down with their cause or with "cause not identified".

## 5. What did not work

- **DEF-007:** the frontend CI job first ran on Node 20, but Vitest 5 and jsdom 31 need Node 22.22+ / 24.15+. Fixed by moving CI to Node 24 and stating the requirement in `package.json`, the README and ADR-011. Akshaya's laptop (Node 22.16) still cannot run the client tests, so her AI note records that honestly (unticked).
- **Akshaya's first local-check run failed with 5 test errors** on `main` `8c878c6`; the second run on identical code (`51609ae` differs only in documentation) passed, as does the same job in CI. The cause was not identified; the live review run will show whether it repeats.
- **Laptop capacity.** Geethika's laptop was busy with another project, so she ran her rehearsal on Suhasini's laptop (fresh local database). Her demo guide says so; her AI-session note still says "against my local backend", which refers to that laptop's local backend.
- **Web uploads by hand.** Several uploads went to the wrong folder or used an old copy: `docs/member-2-ledger.md` (deleted again), a separate PR #40 instead of a commit on the release branch (closed and replaced by #41), and upload `dc8272f`, which overwrote Akshaya's local-check rows with an older file. Suhasini restored Akshaya's file exactly as committed in `e9ba363` (`77f6ed6`) and put the right brain-query and traceability files back (`b953857`). Lesson: check the branch, the folder and the file list before every commit.
- **Maven Central HTTP 429** made a CI job red twice (once on `main` after A1, once on PR #39). A re-run of the failed job fixed it both times; nothing was weakened.
- **Leftover processes on Windows.** On this laptop `java` is the Oracle `javapath` stub, so stopping the started process did not stop the JVM, and a leftover server kept port 8080 (Run 2 first attempt, same class as DEF-005). Servers are now stopped by matching the `java.exe` command line.

## 6. What we would change

- Run every member's rehearsal on the presenting laptop from the start, with one script that resets the demo database, instead of three separate "universes" of demo data.
- Pin the Node version in CI and in `engines` from the first frontend PR.
- Push with `git` from a clone instead of web uploads for multi-file changes; a PR template line "base branch checked" would have caught #40.
- Keep the personal reviewer lines short and fill them in right after running the checks, not at the end.

## 7. Before the tag

- [ ] PR #39 approved (1 review) and all required checks green, then merged.
- [ ] Akshaya and Geethika each comment **approved for release** on PR #39.
- [ ] CI green on `main` after the merge; then tag `v1.0.0-stage4` and create the GitHub Release from the `CHANGELOG.md` entry.
- [ ] After the live review: fill the "live review" rows (demo guides, local-check, brain-query, simulate-transfer Run 3) with what was actually shown.

Related: [[stage-4-client-and-review]], [[stage-3-review]], [[react-client-money-and-idempotency]], [[api-idempotency-and-retry-semantics]].
