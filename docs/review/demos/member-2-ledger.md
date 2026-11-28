# Demo Guide - Member 2 (Geethika M): Ledger, Test Funding, Reversals and Reconciliation

Environment: `docs/review/demo-environment.md`. Runs after Member 1's demo (Asha and Ravi have INR wallets at ₹0.00; Ravi's wallet is ACTIVE). Time: about 6 minutes.

Fill **Actual** and **Status** during the rehearsal and the live review. PASS only for what you saw yourself.

## Scenarios

| # | Requirement | Role | Client screen / action | API call | Expected | Automated test | Actual | Status |
|---|---|---|---|---|---|---|---|---|
| 1 | FR-WAL-07, ACC-03 | ADMIN | Wallets -> Asha's wallet -> **Test funding** -> 5000 -> Add simulated funds | `POST /admin/wallets/{id}/test-funding` + `Idempotency-Key` | "Test funding recorded", ₹5,000.00, a `T-...` link (201) | `TestFundingApiTest`, `AdminLedger.test.tsx` | Rehearsal 2026-11-28 (Geethika, on Suhasini's laptop, fresh database): Asha's W-P8ZHJ1DSXK, 5000.00 -> "Test funding recorded", "₹5,000.00 credited to W-P8ZHJ1DSXK. Transaction T-33N8SN78MTNM (COMPLETED)." with the T-... link | PASS |
| 2 | FR-WAL-07 | ADMIN | Test funding for Ravi: 2000 | same | ₹2,000.00 recorded | same | Rehearsal 2026-11-28: Ravi's W-M96TE8WN2Y, 2000 -> "₹2,000.00 credited to W-M96TE8WN2Y. Transaction T-P6YRW7BK44Y6 (COMPLETED)." | PASS |
| 3 | UI-02 | ADMIN | Test funding with `10.505` | none (client check) | "Use at most two decimal places (paise)." Nothing sent | `money.test.ts`, `AdminLedger.test.tsx` | Rehearsal 2026-11-28: `10.505` on Asha's wallet -> "Use at most two decimal places (paise)." under the form; nothing sent (stored balances afterwards still Asha 500000 paise, Ravi 200000 paise) | PASS |
| 4 | FR-LED-01/02, ACC-03, golden rule | ADMIN | open the funding's `T-...` link | `GET /admin/transactions/{id}` | 2 entries: `SYS-FUND-INR` DEBIT ₹5,000.00 and Asha CREDIT ₹5,000.00; "Debits = credits: balanced" | `LedgerServiceTest`, `TestFundingApiTest.goldenRule` | Rehearsal 2026-11-28: T-33N8SN78MTNM ledger entries: seq 1 SYS-FUND-INR DEBIT ₹5,000.00 (balance after ₹5,000.00), seq 2 W-P8ZHJ1DSXK CREDIT ₹5,000.00 (balance after ₹5,000.00); "Debits ₹5,000.00 = credits ₹5,000.00: balanced" | PASS |
| 5 | FR-ADM-03, FR-LED-04 | ADMIN | click Asha's account in the entries table | `GET /admin/accounts/{id}/entries` | entry with sequence no., direction, amount, balance after | `AdminLedgerQueryApiTest` | Rehearsal 2026-11-28: "Ledger entries of W-P8ZHJ1DSXK", 1 total: seq 2, 2026-11-28 12:36:15 UTC, T-33N8SN78MTNM, CREDIT, ₹5,000.00, balance after ₹5,000.00 | PASS |
| 6 | FR-ADM-03 | ADMIN | Transactions & Ledger, filter Type = TEST_FUNDING | `GET /admin/transactions?type=TEST_FUNDING` | the two fundings only | `AdminLedgerQueryApiTest` | Rehearsal 2026-11-28: Type = TEST_FUNDING -> T-P6YRW7BK44Y6 (SYS-FUND-INR -> W-M96TE8WN2Y, ₹2,000.00) and T-33N8SN78MTNM (SYS-FUND-INR -> W-P8ZHJ1DSXK, ₹5,000.00), both COMPLETED, newest first (the same filter through the API returns exactly these two) | PASS |
| -  | | | **Member 3 demo runs here** (transfer T-501 Asha -> Ravi ₹1,000.00, payment, failed attempt) | | | | | |
| 7 | FR-LED-07, ACC-04 | ADMIN | Transactions & Ledger -> open Asha's ₹1,000.00 TRANSFER -> reason "sent to wrong recipient" -> Reverse | `POST /admin/transactions/{id}/reversal` + key | "Reversed by T-..."; the new REVERSAL has mirror-image entries (DEBIT Ravi, CREDIT Asha); the original is unchanged but shows "Reversed by" | `ReversalApiTest`, `AdminLedger.test.tsx` | Rehearsal 2026-11-28: transfer T-58YMJ39SDFY4 (Asha -> Ravi ₹1,000.00, "rent share"; made through the API as the Member 3 part) reversed with reason "sent to wrong person" -> "Reversed by T-QP0RN73H7BRX (mirror-image entries). The original is unchanged." Original still shows seq 5 W-P8ZHJ1DSXK DEBIT and seq 6 W-M96TE8WN2Y CREDIT ₹1,000.00, balanced. REVERSAL T-QP0RN73H7BRX (checked through the API, page not screenshotted): seq 7 W-P8ZHJ1DSXK CREDIT ₹1,000.00 (after ₹5,000.00), seq 8 W-M96TE8WN2Y DEBIT ₹1,000.00 (after ₹2,000.00), reversalOf T-58YMJ39SDFY4 | PASS |
| 8 | FR-LED-09, BR-10 | ADMIN | open the same transfer again | `GET /admin/transactions/{id}` | no Reverse form any more (reversed once only). Swagger alternative: second reversal -> 409 ALREADY_REVERSED | `ReversalApiTest` | Rehearsal 2026-11-28: T-58YMJ39SDFY4 reopened: COMPLETED, "Reversed by T-QP0RN73H7BRX", page ends after the ledger entries - no Reverse form. A second reversal sent through the API -> 409 | PASS |
| 9 | FR-LED-09 | ADMIN | open the REVERSAL or a FAILED transaction | same | no Reverse form (422 NOT_REVERSIBLE if forced through the API) | `ReversalApiTest` | Rehearsal 2026-11-28: FAILED T-5FS55APZQZEM (₹6,000.00, INSUFFICIENT_FUNDS) -> "No entries. FAILED transactions never post entries (FR-LED-03).", no Reverse form. Forced through the API -> 422 NOT_REVERSIBLE | PASS |
| 10 | FR-LED-08 | ADMIN | reason "short" on another completed transaction | none (client check) | "The reason must be 10 to 500 characters." | `AdminLedger.test.tsx` | Rehearsal 2026-11-28: Ravi's funding T-P6YRW7BK44Y6, reason `short` -> "The reason must be 10 to 500 characters."; nothing sent (the funding is still COMPLETED and not reversed) | PASS |
| 11 | FR-REC-01..08, NFR-SAFE-02 | ADMIN | Reconciliation -> Run reconciliation | `POST /admin/reconciliations` | **PASS**; INR total debits = total credits; counts of accounts/transactions/entries; 0 discrepancies | `ReconciliationApiTest` | Rehearsal 2026-11-28: Result **PASS**, run R-EAMR0WH75J at 12:44:27 UTC, 9 ms; checked 4 accounts, 5 transactions, 8 entries; 0 discrepancies; INR total debits ₹9,000.00 = total credits ₹9,000.00, equal: yes | PASS |
| 12 | FR-ADM-07 | ADMIN | Statistics | `GET /admin/statistics` | users, merchants, wallets by status, COMPLETED/FAILED counts, totals by type, latest reconciliation PASS | `AdminLedgerQueryApiTest.statistics`, `AdminLedger.test.tsx` | Rehearsal 2026-11-28: users 2, merchants 0, wallets ACTIVE 2 / FROZEN 0 / DEACTIVATED 0, transactions COMPLETED 4 / FAILED 1; completed totals: REVERSAL 1 ₹1,000.00, TEST_FUNDING 2 ₹7,000.00, TRANSFER 1 ₹1,000.00 (INR); latest reconciliation PASS at 12:44:27 UTC, 0 discrepancies (R-EAMR0WH75J) | PASS |

## Not shown live (and why)

| Requirement | Why not live | Evidence instead |
|---|---|---|
| FR-LED-05, NFR-SAFE-06 (database rejects UPDATE/DELETE) | needs direct SQL on the file | `LedgerImmutabilityTest`; optionally `sqlite3` on a copy of the demo file: `UPDATE ledger_entry SET amount_minor = 1` fails with the trigger message |
| SRS 4.7.2 #2 (reconciliation FAIL after a manual balance edit) | corrupts the demo database | `ReconciliationDetectsCorruptionTest` (BALANCE_MISMATCH with expected, actual, difference) |
| FR-CON-07 / NFR-SAFE-01 (rollback on failure) | needs fault injection | `RollbackFailureInjectionTest` (3 failure points), `TransferRollbackTest` |

## What to say

- Money only enters through test funding: System Funding (an asset) is debited and the wallet (a liability) credited, so System Funding balance = sum of all wallets ([[double-entry-accounting-principles]]).
- Nothing is ever edited: a mistake is fixed by a new REVERSAL with mirror-image entries ([[immutable-ledger-and-audit-trails]], ADR-003).
- Reconciliation is read-only and runs on one snapshot, so transfers committing meanwhile cannot cause false alarms (ADR-007, [[financial-reconciliation-and-auditability]]).
