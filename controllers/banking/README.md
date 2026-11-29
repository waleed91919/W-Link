# Banking Subsystem

## Overview
The banking subsystem provides core financial algorithms and parsing utilities for electronic bank statements, automated open receivables (OPOS) matching, statutory default interest calculations (§ 288 BGB / VOB/B § 16), and transaction deduplication hashing. It operates in both Node.js and browser environments.

## Interface
- [`bankingUtils`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/banking/banking-utils.js#L1): Utility functions for IBAN/BIC normalization, SHA-256 deduplication hashing, and German currency/date parsing.
  - `_sha256(str)` [banking-utils.js:2]
  - `_sha256Js(ascii)` [banking-utils.js:12]
  - `_cleanText(text)` [banking-utils.js:75]
  - `_cleanIban(iban)` [banking-utils.js:80]
  - `_cleanBic(bic)` [banking-utils.js:84]
  - `_parseGermanAmount(amountStr)` [banking-utils.js:88]
  - `_parseDate(dateStr)` [banking-utils.js:108]
  - `validateIban(iban)` [banking-utils.js:127]
  - `calculateTransactionHash(params)` [banking-utils.js:134]
- [`interestCalculator`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/banking/interest-calculator.js#L1): German statutory default interest and late payment fee engine.
  - `CURRENT_BASE_RATE` [interest-calculator.js:2]
  - `BASE_INTEREST_RATES` [interest-calculator.js:3]
  - `getBaseRateForDate(date)` [interest-calculator.js:35]
  - `getVobPaymentTermDays(invoiceType)` [interest-calculator.js:56]
  - `calculateVobDueDate(invoiceDate, invoiceType, agreedDays)` [interest-calculator.js:72]
  - `checkInvoiceDefaultStatus(invoice, calculationDate)` [interest-calculator.js:91]
  - `calculateDefaultInterest(params)` [interest-calculator.js:176]
  - `calculateLatePaymentFee(isB2B, isOverdue)` [interest-calculator.js:278]
  - `calculateMahnungClaims(params)` [interest-calculator.js:288]
- [`oposMatching`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/banking/opos-matching.js#L1): Matching engine aligning bank transactions against open customer invoices and supplier expenses.
  - `_matchesNumberVariant(text, docNr)` [opos-matching.js:6]
  - `_isDateWithinDays(startDateStr, checkDateStr, maxDays)` [opos-matching.js:63]
  - `matchTransaction(tx, openInvoices, openExpenses, skontoToleranzTage)` [opos-matching.js:76]
  - `matchTransactionsAgainstOpos(params)` [opos-matching.js:86]
- [`statementParser`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/banking/statement-parser.js#L1): Bank statement parser for CAMT.053, CAMT.052, SWIFT MT940, and bank CSV exports (Sparkasse, Volksbank, Deutsche Bank, Commerzbank).
  - `parseCamt053(xmlString)` [statement-parser.js:2]
  - `_splitCsvLine(line, delimiter)` [statement-parser.js:161]
  - `_detectDelimiter(headerLine)` [statement-parser.js:185]
  - `_detectCsvProfile(headerLower)` [statement-parser.js:199]
  - `detectEncodingProblem(text)` [statement-parser.js:218]
  - `parseCsvStatement(csvString, forcedFormat, accountIbanFallback)` [statement-parser.js:223]
  - `parseMt940(mt940String, accountIbanFallback)` [statement-parser.js:395]

## Invariants
- German commercial interest method (act/360) is strictly enforced: `interestAmount = principal * (appliedInterestRate / 100) * (daysOverdue / 360)` [interest-calculator.js:257].
- Statutory interest margin: Base rate + 9.00% for B2B/B2G (§ 288 Abs. 2 BGB), Base rate + 5.00% for B2C consumer contracts (§ 288 Abs. 1 BGB) [interest-calculator.js:209].
- Statutory late payment fee (§ 288 Abs. 5 BGB) is strictly €40.00 for B2B contracts in default, and €0.00 for consumers or non-defaulted claims [interest-calculator.js:278].
- VOB payment terms default to 21 days for progress invoices and 30 days for final invoices, hard-capped at 60 calendar days (§ 16 Abs. 1 Nr. 3 / Abs. 3 Nr. 1 Satz 2 VOB/B) [interest-calculator.js:75].
- Strict default separation: Invoices overdue are marked `FAELLIG` until explicit reminder, 30-day statutory notice rule, or VOB/B grace lapse triggers `VERZUG` [interest-calculator.js:121-157].
- Standalone year numbers (2000..2099) are excluded from matching as invoice numbers to prevent spurious false matches [opos-matching.js:51].
- Deduplication hash incorporates occurrence index for identical intraday transactions [banking-utils.js:161].

## Side Effects
- `parseCamt053` throws an `Error` when provided invalid XML content [statement-parser.js:4].
- Pure computational and parsing functions; no database or network mutations.

## Verification
- Run: `npm test`
