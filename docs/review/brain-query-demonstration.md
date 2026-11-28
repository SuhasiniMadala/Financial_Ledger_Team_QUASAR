# brain-query - Live Demonstration (SDLC 1 workflow skills, SDLC 7 Stage 4)

Owner: Geethika M (refined the vault and wrote the brain validator in Stage 3, issue #11). Time: about 4 minutes.

`brain-query` is an agent skill (`brain/skills/brain-query/SKILL.md`): an AI assistant answers a question using **only** the vault, the SRS and the repository, and cites every note it used. There is no script; the skill is run by asking the assistant in this repository.

## Exact question

> Explain how a wallet transfer moves through the system, which architectural decision governs transaction handling, and which tests verify its correctness.

## How to run it live

1. Open the repository in VS Code with Claude Code (or another assistant that reads `AGENTS.md`).
2. Type: `Use the brain-query skill to answer: Explain how a wallet transfer moves through the system, which architectural decision governs transaction handling, and which tests verify its correctness.`
3. Show the answer on screen. Then open two or three of the cited notes in Obsidian (or VS Code) and show that they say what the answer claims.
4. Paste the full answer below under "Recorded runs".

## How to judge the answer (check live, out loud)

A correct answer uses the skill's output format (`Question / Answer / Evidence / Gaps`) and is supported by these files, which all exist in the repository:

| Claim the answer should contain | Source that proves it |
|---|---|
| A transfer is one SQLite transaction that takes the write lock first (`BEGIN IMMEDIATE`), then checks the idempotency key, then validates and posts | [[sqlite-write-lock-and-driver-behaviour]], [[sqlite-concurrency-and-acid-transactions]]; ADR-002, ADR-009; `config/SqliteImmediateTransactionManager.java`; FR-CON-01/02 |
| Same key + same body replays the stored response; different body is 409 | [[api-idempotency-and-retry-semantics]]; ADR-005; `module/idempotency/service/IdempotencyService.java`; FR-TRF-04..08 |
| Debit source and credit destination with equal amounts; only the Ledger module writes entries and balances; checked before commit | [[double-entry-accounting-principles]]; ADR-003; `module/ledger/service/LedgerService.java`; FR-TRF-14, FR-LED-02, NFR-MAIN-02 |
| Rejections are committed as FAILED transactions with no entries | [[immutable-ledger-and-audit-trails]]; FR-TRF-13, FR-LED-03 |
| Tests | `TransferApiTest` (SRS 4.3.2 scenarios), `ConcurrencyApiTest` (overdraft race, same key 10x), `TransferRollbackTest`, `RollbackFailureInjectionTest`, `LedgerServiceTest`; [[testing-concurrency-and-failure-injection]] |
| Stage 4 client side | [[react-client-money-and-idempotency]]; ADR-011; `frontend/src/hooks/useFinancialSubmit.ts` |

Mark the run **FAIL** if the answer cites a note or file that does not exist, states something the cited note does not say, or invents a requirement ID. "Gaps" must be honest (e.g. if the vault has no note on something).

## Recorded runs

Paste the real output. Do not edit it afterwards except to remove anything sensitive.

### Rehearsal (2026-11-28, Geethika M, on Suhasini's laptop, Claude Code)

```
Question: Explain how a wallet transfer moves through the system, which architectural
decision governs transaction handling, and which tests verify its correctness.
Requirements touched: FR-TRF-01, FR-TRF-05..08, FR-TRF-13, FR-TRF-14, FR-CON-01/02/06/08,
FR-LED-01..03, NFR-SAFE-01/03/05, UI-04/05.

Answer:
1. Client. The Transfer screen converts the typed rupees to integer paise by string parsing
   (never parseFloat) and submits through useFinancialSubmit, which sends a new
   Idempotency-Key for a new request and the SAME key and body on a retry after a network
   error, timeout or 503. The button is disabled while the request is in flight (UI-04, UI-05).
2. One write transaction, lock first. TransferService passes the request to
   IdempotencyService.execute, which runs everything inside ONE SQLite write transaction.
   SqliteImmediateTransactionManager replaces the driver's deferred BEGIN with
   BEGIN IMMEDIATE for read-write transactions, so the single write lock is taken BEFORE any
   balance or idempotency key is read (FR-CON-01/02). If the lock is not free within the
   5000 ms busy timeout, nothing changes and the answer is 503 SERVICE_BUSY with Retry-After
   (FR-CON-06).
3. Idempotency check inside the lock. The key is looked up for this caller: same SHA-256
   fingerprint of method + path + body -> the stored response is replayed
   (Idempotent-Replayed: true), nothing new is written; different fingerprint ->
   409 IDEMPOTENCY_KEY_REUSED. Two identical concurrent requests cannot both see "key not
   used yet" because the second waits for the lock (FR-TRF-05..08, FR-CON-08).
4. Rules and posting. If a business rule fails (e.g. insufficient funds, invalid
   destination, same wallet), the Ledger module records a FAILED transaction with no
   entries and the API answers 422 with its transaction ID (FR-TRF-13, FR-LED-03).
   Otherwise LedgerService.postCompleted writes the COMPLETED transaction, a DEBIT on the
   payer wallet and an equal CREDIT on the payee wallet, updates both balances, and refuses
   to continue if debits != credits (FR-TRF-14, FR-LED-01/02). Only the Ledger module
   writes entries and balances.
5. Commit. The idempotency record (hash + stored 201/422 response) is inserted in the same
   transaction, then COMMIT releases the lock: either all of it is stored or none of it
   (FR-TRF-07, NFR-SAFE-01). Committed entries are append-only; a mistake is corrected by
   a REVERSAL with mirror-image entries, never by UPDATE/DELETE.

Governing decisions: ADR-002 (SQLite WAL + BEGIN IMMEDIATE locking), refined by ADR-009
(explicit BEGIN IMMEDIATE in a custom transaction manager, because sqlite-jdbc would
otherwise re-take the lock right after every commit); ADR-005 (Idempotency-Key with
SHA-256 fingerprint); ADR-003 (double-entry immutable ledger as the single source of
truth); ADR-011 for the client side.

Tests: TransferApiTest (SRS 4.3.2 scenarios: success, replay, insufficient funds, invalid
amounts); ConcurrencyApiTest (2 x Rs 400 from Rs 500 -> exactly one wins; 100 concurrent
debits never overdraw; 10 identical concurrent requests -> one transaction,
sameKeyConcurrentlyExecutesOnce); BusyTimeoutTest (503, nothing recorded, retry succeeds
once); TransferRollbackTest and RollbackFailureInjectionTest (crash mid-write -> nothing
remains); LedgerServiceTest (debits = credits); client: useFinancialSubmit.test.ts.
Live: simulate-transfer steps 3-4.

Evidence: [[sqlite-write-lock-and-driver-behaviour]], [[sqlite-concurrency-and-acid-transactions]]
(FR-CON-01/02/06) -> ADR-002, ADR-009 -> config/SqliteImmediateTransactionManager.java;
[[api-idempotency-and-retry-semantics]] (FR-TRF-05..08, FR-CON-08) -> ADR-005 ->
module/idempotency/service/IdempotencyService.java (execute, lines 55-78);
[[double-entry-accounting-principles]], [[immutable-ledger-and-audit-trails]]
(FR-TRF-14, FR-LED-01..03) -> ADR-003 -> module/ledger/service/LedgerService.java
(postCompleted; balance check at line 124), module/transfer/service/TransferService.java;
[[testing-concurrency-and-failure-injection]] -> ConcurrencyApiTest, BusyTimeoutTest,
TransferRollbackTest, RollbackFailureInjectionTest;
[[react-client-money-and-idempotency]] (UI-04, UI-05) -> ADR-011 ->
frontend/src/hooks/useFinancialSubmit.ts.

Gaps: The vault does not describe the exact order of the individual business-rule checks
inside TransferService (that comes from the code, not a note). Most resource notes cite
"SRS v1.4" in their Sources, while README.md and the Stage 4 audit refer to SRS v1.2;
the version label in those notes should be checked (brain-ingest/refine task).
```

Accuracy check: notes opened and confirmed: [[api-idempotency-and-retry-semantics]], [[sqlite-write-lock-and-driver-behaviour]] - both say what the answer claims; result: PASS

### Live review (date, presenter)

```
(paste here)
```

Accuracy check: ... ; result: PASS / FAIL
