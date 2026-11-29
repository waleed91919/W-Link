# Banking Module

## Overview
The banking module coordinates bank account management, bank statement imports (CAMT.053 XML, MT940, CSV), open-item (OPOS) payment matching with automated tolerance/discount reconciliation, and SEPA direct debit batch creation (pain.008.001.08 / pain.008.001.02) including debtor mandates and pre-notifications.

## Interface
- `[banking-import.js:initBankDropzone]` Initializes drag-and-drop listener on bank statement upload container.
- `[banking-import.js:liesseDateiMitEncodingFallback]` Reads statement file as UTF-8 with automatic fallback to Windows-1252 on encoding/mojibake detection.
- `[banking-import.js:handleBankFileUpload]` Parses and uploads bank statement files (`.xml`, `.sta`, `.swi`, `.csv`) to backend IPC.
- `[banking-transactions.js:ladeTransaktionen]` Queries bank transactions for active account and filter criteria.
- `[banking-transactions.js:renderTransaktionenTabelle]` Renders transaction rows with status badges and allocation details into table DOM.
- `[banking-opos-ui.js:starteOposAbgleich]` Initiates OPOS reconciliation matching algorithm across open invoices and transactions.
- `[banking-opos-ui.js:renderOposVorschlaege]` Renders match suggestions with scoring badges, discount indicators, and dispute reasons into DOM.
- `[banking-opos-ui.js:handleMatchDifferenzGrundChange]` Updates dispute difference reason for specific match proposal.
- `[banking-opos-ui.js:uebernehmeEinzelMatch]` Commits single match suggestion to payment allocation.
- `[banking-opos-ui.js:uebernehmeAlleAusgewaehltenMatches]` Commits batch of selected match proposals.
- `[banking-opos-ui.js:wendeMatchesAn]` Dispatches payment allocations to backend IPC and triggers re-matching.
- `[banking-opos-ui.js:entkoppleTransaktion]` Cancels transaction assignment with GoBD audit prompt and reverts document status.
- `[banking-sepa-ui.js:ladeSepaBereich]` Loads open invoices eligible for SEPA direct debit and existing SEPA runs.
- `[banking-sepa-ui.js:renderSepaBereich]` Renders selectable eligible SEPA invoices and summary totals into DOM.
- `[banking-sepa-ui.js:updateSepaAuswahlSumme]` Recalculates total sum of currently selected SEPA invoice items.
- `[banking-sepa-ui.js:renderSepaLaeufeTabelle]` Renders table of generated SEPA direct debit runs.
- `[banking-sepa-ui.js:storniereSepaLauf]` Prompts for GoBD-compliant reason and revokes SEPA run.
- `[banking-sepa-ui.js:zeigeSepaLaufDetails]` Opens modal exhibiting individual transaction items of a SEPA run.
- `[banking-sepa-ui.js:schliesseSepaLaufDetail]` Closes SEPA run details modal dialog.
- `[banking-sepa-ui.js:markiereRuecklastschrift]` Marks SEPA run position as return debit (Rücklastschrift) and restores invoice balance.
- `[banking-sepa-ui.js:erstelleSepaLastschriftlauf]` Generates SEPA pain.008 XML direct debit run for selected open invoices.
- `[banking-sepa-ui.js:downloadSepaXml]` Fetches and initiates download of SEPA XML payload.
- `[banking-sepa-ui.js:downloadXmlFile]` Triggers client-side browser download for generated XML blob.
- `[banking-sepa-ui.js:zeigePreNotificationModal]` Computes and renders pre-notification text template for mandate holder.
- `[banking-sepa-ui.js:schliessePreNotificationModal]` Closes pre-notification modal dialog.
- `[banking-ui.js:renderBanking]` Master initialization bootstrapping accounts, dropzone, tabs, and current view panel.
- `[banking-ui.js:renderBankingTabs]` Renders navigation tab buttons for banking panels.
- `[banking-ui.js:switchBankingTab]` Switches visible panel (`kontoauszug`, `opos`, `sepa`, `mandate`) and lazy-loads tab data.
- `[banking-ui.js:ladeBankKonten]` Loads company bank accounts and initializes default account selection.
- `[banking-ui.js:updateKontoSelector]` Updates `<select>` dropdown DOM elements with available company bank accounts.
- `[banking-ui.js:onBankingKontoChange]` Reacts to account selection change by refreshing active panel data.
- `[banking-ui.js:ladeKontenUndMandate]` Loads own bank accounts and debtor SEPA mandates.
- `[banking-ui.js:renderBankKontenListe]` Renders company bank accounts list into DOM.
- `[banking-ui.js:renderMandateListe]` Renders debtor SEPA mandates table into DOM.
- `[banking-ui.js:oeffneBankKontoModal]` Opens form modal for creating or editing company bank account.
- `[banking-ui.js:schliesseBankKontoModal]` Closes bank account form modal.
- `[banking-ui.js:speichereBankKontoForm]` Validates and persists bank account details via IPC.
- `[banking-ui.js:loescheBankKonto]` Requests confirmation and deletes/deactivates bank account via IPC.
- `[banking-ui.js:oeffneMandatModal]` Prepares and opens SEPA mandate creation modal with customer reference suggestions.
- `[banking-ui.js:fuelleMandatsreferenzVorschlag]` Auto-generates mandate reference code based on customer identification.
- `[banking-ui.js:schliesseMandatModal]` Closes SEPA mandate form modal.
- `[banking-ui.js:speichereMandatForm]` Validates and stores debtor SEPA mandate via IPC.
- `[banking-ui.js:loescheSepaMandat]` Prompts confirmation and revokes SEPA mandate via IPC.
- `[banking-ui.js:escapeHtml]` Sanitizes HTML string characters for safe DOM interpolation.

## Invariants
- `[banking-import.js:handleBankFileUpload]` Requires `bankingState.selectedKontoId` to be defined before initiating file parse and IPC transmission.
- `[banking-sepa-ui.js:erstelleSepaLastschriftlauf]` At least one invoice must be selected and a bank account (`bankingState.selectedKontoId`) designated.
- `[banking-ui.js:speichereBankKontoForm]` Mandatory fields `kontoname`, `iban`, and `kontoinhaber` must be non-empty; if `glaeubiger_id` is supplied, it must satisfy German creditor ID format (`DE##ZZZ###########`) and checksum validation via `SepaController.validateGlaeubigerId`.
- `[banking-ui.js:speichereMandatForm]` Requires valid `kundeId`, non-empty `mandatsreferenz`, and `iban`.

## Side Effects
- `[banking-import.js:handleBankFileUpload]` Reads client file from filesystem/dropzone, dispatches IPC `window.api.importBankTransactions`, updates transactions table and activates OPOS tab.
- `[banking-transactions.js:ladeTransaktionen]` Invokes IPC `window.api.getBankTransaktionen` updating `bankingState.transaktionen` and overwriting table DOM.
- `[banking-opos-ui.js:wendeMatchesAn]` Invokes IPC `window.api.applyPaymentMatching`, displaying toast notifications and re-triggering OPOS matching.
- `[banking-opos-ui.js:entkoppleTransaktion]` Invokes IPC `window.api.unmatchTransaction` and refreshes transaction state.
- `[banking-sepa-ui.js:erstelleSepaLastschriftlauf]` Invokes IPC `window.api.createSepaRun`, initiates browser file download via temporary `<a>` element and blob URL, and refreshes SEPA state.
- `[banking-sepa-ui.js:storniereSepaLauf]` Invokes IPC `window.api.storniereSepaLauf` with audit reason.
- `[banking-sepa-ui.js:markiereRuecklastschrift]` Invokes IPC `window.api.markiereRuecklastschrift` updating document open balances.
- `[banking-ui.js:speichereBankKontoForm]` Invokes IPC `window.api.saveBankKonto` and refreshes account list.
- `[banking-ui.js:loescheBankKonto]` Invokes IPC `window.api.deleteBankKonto`.
- `[banking-ui.js:speichereMandatForm]` Invokes IPC `window.api.saveSepaMandat`.
- `[banking-ui.js:loescheSepaMandat]` Invokes IPC `window.api.deleteSepaMandat`.

## Verification
- Run: `npm test`
