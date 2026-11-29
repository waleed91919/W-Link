# Banking & Reconciliation Repository

## Overview
Provides database operations for bank account configuration, statement import with hash deduplication, automated and manual open items (OPOS) reconciliation, and SEPA direct debit lifecycle handling according to ISO 20022 and German banking standards.

## Interface
- `[accounts_repo.js:getBankKonten]` - Retrieves all bank accounts ordered by default account flag and ID.
- `[accounts_repo.js:saveBankKonto]` - Persists new or updated bank accounts with IBAN and BIC validation, enforcing a unique default account.
- `[accounts_repo.js:deleteBankKonto]` - Safely deletes bank accounts without transactions or deactivates accounts with existing transaction history.
- `[transactions_repo.js:importBankTransactions]` - Imports bank statement transactions with hash- and primanota-based deduplication, updating closing balances.
- `[transactions_repo.js:getBankTransaktionen]` - Queries bank transactions filtered by account, reconciliation status, date range, or search string, including linked payment assignments.
- `[reconciliation_repo.js:runOposMatching]` - Matches open bank transactions against receivable invoices (`dokumente`) and payable invoices (`eingangsrechnungen`) using heuristic matching rules.
- `[reconciliation_repo.js:applyPaymentMatching]` - Persists payment allocations into `zahlung_zuordnungen`, updates invoice payment states (including VOB/B § 17 deductions and architect cuts), and locks fully settled documents.
- `[reconciliation_repo.js:unmatchTransaction]` - Unlinks payment allocations, reverses document and transaction payment states, resets architect deductions, and marks allocation records as cancelled.
- `[sepa_repo.js:getKundenMandate]` - Retrieves customer SEPA direct debit mandates, optionally filtered by customer ID.
- `[sepa_repo.js:saveSepaMandat]` - Creates or updates SEPA mandates with IBAN validation and synchronizes bank details with the customer master record.
- `[sepa_repo.js:deleteSepaMandat]` - Deletes SEPA mandates without existing runs or revokes status to `'WIDERRUFEN'` if position history exists.
- `[sepa_repo.js:getOffeneRechnungenFuerSepa]` - Fetches open receivable invoices with active SEPA mandates eligible for direct debit runs.
- `[sepa_repo.js:createSepaRun]` - Validates creditor identifier and pre-notification deadlines, compiles ISO 20022 `pain.008` XML, and persists direct debit run records and positions.
- `[sepa_repo.js:getSepaLaeufe]` - Lists all created SEPA direct debit runs with bank account metadata.
- `[sepa_repo.js:getSepaLaufDetails]` - Fetches single SEPA run details and associated transaction positions.
- `[sepa_repo.js:exportSepaRunXml]` - Finalizes SEPA direct debit XML export, marking run as `'EXPORTIERT'` and advancing first-time mandates (`'FRST'`) to recurring (`'RCUR'`).
- `[sepa_repo.js:storniereSepaLauf]` - Cancels non-submitted SEPA direct debit runs and reverts updated mandate sequence types.
- `[sepa_repo.js:markiereRuecklastschrift]` - Marks a specific direct debit position as chargeback (`'RUECKLASTSCHRIFT'`) and rolls back sequence types to `'FRST'`.

## Invariants
- `[accounts_repo.js:saveBankKonto]` - `kontoname` and `iban` are required; IBAN must pass checksum validation via `SepaController.validateIban`.
- `[accounts_repo.js:saveBankKonto]` - Setting `ist_standard = 1` resets `ist_standard = 0` on all other bank accounts within the same transaction.
- `[accounts_repo.js:deleteBankKonto]` - Accounts with dependent entries in `bank_transaktionen` cannot be deleted; they must be soft-deactivated (`aktiv = 0`).
- `[transactions_repo.js:importBankTransactions]` - `kontoId` must exist in `bank_konten`; transactions with duplicate `dedup_hash` or matching `primanota` within the same account are skipped.
- `[reconciliation_repo.js:applyPaymentMatching]` - Fully settled documents must be marked `status = 'Bezahlt'`, `isLocked = 1`, and re-hashed via `calculateDocumentContentHash`.
- `[reconciliation_repo.js:unmatchTransaction]` - Zuordnung record must exist and not already be cancelled (`storno_flag = 0`).
- `[sepa_repo.js:saveSepaMandat]` - `kunde_id`, `mandatsreferenz`, and valid `iban` are required.
- `[sepa_repo.js:createSepaRun]` - Valid creditor ID (`glaeubiger_id`) passing ISO 7064 check is strictly required; pre-notification deadline (default 14 days) must be satisfied unless explicit confirmation flag `preNotFristBestaetigt` is true.
- `[sepa_repo.js:storniereSepaLauf]` - SEPA runs with status `'EINGEREICHT'` cannot be cancelled.

## Side Effects
- `[accounts_repo.js:saveBankKonto]` - Mutates `bank_konten` and appends audit log record via `appendAuditLog`.
- `[accounts_repo.js:deleteBankKonto]` - Updates or deletes records in `bank_konten` and appends audit log.
- `[transactions_repo.js:importBankTransactions]` - Inserts rows into `bank_transaktionen`, updates balance and date in `bank_konten`, and writes audit log.
- `[reconciliation_repo.js:applyPaymentMatching]` - Inserts rows into `zahlung_zuordnungen`, updates `bank_transaktionen`, `dokumente`, and `eingangsrechnungen`, writing audit logs.
- `[reconciliation_repo.js:unmatchTransaction]` - Updates `dokumente`, `eingangsrechnungen`, `bank_transaktionen`, updates `zahlung_zuordnungen` with `storno_flag = 1`, and writes audit logs.
- `[sepa_repo.js:saveSepaMandat]` - Inserts/updates `kunden_sepa_mandate`, updates `kunden`, and appends audit log.
- `[sepa_repo.js:deleteSepaMandat]` - Updates or deletes `kunden_sepa_mandate`, updates `kunden`, and appends audit log.
- `[sepa_repo.js:createSepaRun]` - Inserts into `sepa_lastschrift_laeufe` and `sepa_lastschrift_positionen`, updates `kunden_sepa_mandate`, and writes audit logs.
- `[sepa_repo.js:exportSepaRunXml]` - Updates status in `sepa_lastschrift_laeufe`, updates `sequenz_typ` in `kunden_sepa_mandate`, and writes audit log.
- `[sepa_repo.js:storniereSepaLauf]` - Updates `sepa_lastschrift_laeufe`, `sepa_lastschrift_positionen`, and `kunden_sepa_mandate`, writing audit log.
- `[sepa_repo.js:markiereRuecklastschrift]` - Updates `sepa_lastschrift_positionen` and `kunden_sepa_mandate`, writing audit log.

## Verification
- Run: `npm test`
