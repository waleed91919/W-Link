# Settings Subsystem

## Overview
Manages enterprise configuration, company profile data, GoBD compliance locks, automated and GFS grandfather-father-son database backups, SMTP email accounts with encrypted credential storage, dunning level workflows (`Mahnwesen` levels 1-3), and native PDF generation.

## Interface
- `createDatabaseBackup()`: Triggers GoBD-compliant database snapshot creation [`settings-backup.js:createDatabaseBackup`].
- `exportManualBackup()`: Opens native file dialog to export SQLite database backup [`settings-backup.js:exportManualBackup`].
- `loadBackupHistory()`: Populates backup history table with file sizes, timestamps, and SHA-256 hashes [`settings-backup.js:loadBackupHistory`].
- `verifyBackupItem(backupId)`: Validates integrity and checksum of an archive backup [`settings-backup.js:verifyBackupItem`].
- `restoreBackupItem(backupId)`: Restores SQLite database from historical backup record [`settings-backup.js:restoreBackupItem`].
- `openRestoreModal()`: Displays safety confirmation dialog for database restoration [`settings-backup.js:openRestoreModal`].
- `closeRestoreModal()`: Dismisses restore modal dialog [`settings-backup.js:closeRestoreModal`].
- `handleRestoreBackup()`: Executes database restoration once confirmation string is matched [`settings-backup.js:handleRestoreBackup`].
- `AUFBEWAHRUNGSFRISTEN_BEG_IV`: Statutory retention periods under Bürokratieentlastungsgesetz IV [`settings-form.js:AUFBEWAHRUNGSFRISTEN_BEG_IV`].
- `loadEinstellungenToForm()`: Populates application settings into settings form inputs [`settings-form.js:loadEinstellungenToForm`].
- `saveEinstellungen()`: Persists company information, payment terms, and backup preferences [`settings-form.js:saveEinstellungen`].
- `toggleExperimentalModules(checked)`: Toggles visibility of experimental modules in the navigation [`settings-form.js:toggleExperimentalModules`].
- `updateFokusmodusStatusLabel(isExp)`: Updates focus mode indicator label [`settings-form.js:updateFokusmodusStatusLabel`].
- `handleLogoUpload(event)`: Encodes uploaded company logo to Base64 data URL [`settings-form.js:handleLogoUpload`].
- `removeLogo()`: Removes stored company logo [`settings-form.js:removeLogo`].
- `generateMahnungPdf(id)`: Initiates dunning letter generation for overdue invoices [`settings-mahnung.js:generateMahnungPdf`].
- `closeMahnungModal()`: Closes dunning letter modal [`settings-mahnung.js:closeMahnungModal`].
- `confirmMahnungLevel()`: Confirms dunning level (1, 2, or 3), applies dunning fees, and renders document [`settings-mahnung.js:confirmMahnungLevel`].
- `generateMahnungItemsHtml(rech, MAHNGEBUHR)`: Builds position rows for dunning notices [`settings-mahnung.js:generateMahnungItemsHtml`].
- `buildMahnungHtmlTemplate(context)`: Assembles complete dunning letter HTML with GiroCode QR [`settings-mahnung.js:buildMahnungHtmlTemplate`].
- `generatePdf(id, isAngebot)`: Generates printable HTML, locks finalized invoices, and opens PDF preview [`settings-print.js:generatePdf`].
- `renderInvoiceForZugferdExport(rech, kunde)`: Renders invoice layout into DOM print template for background PDF extraction [`settings-print.js:renderInvoiceForZugferdExport`].
- `restorePrintTemplateContent(previousHtml)`: Restores DOM print template to prior content [`settings-print.js:restorePrintTemplateContent`].
- `openPdfPreview(htmlContent, filename)`: Opens interactive preview modal [`settings-print.js:openPdfPreview`].
- `closePdfPreview()`: Closes PDF preview modal [`settings-print.js:closePdfPreview`].
- `executePrint(mode)`: Triggers native Electron PDF print or filesystem download [`settings-print.js:executePrint`].
- `renderSmtpKonten()`: Renders configured SMTP email accounts list [`settings-smtp.js:renderSmtpKonten`].
- `setzeStandardKonto(id)`: Marks an SMTP account as system default [`settings-smtp.js:setzeStandardKonto`].
- `onSmtpPortChange()`: Configures SSL/TLS and STARTTLS defaults based on selected port [`settings-smtp.js:onSmtpPortChange`].
- `openSmtpKontoModal(konto)`: Opens SMTP account configuration dialog [`settings-smtp.js:openSmtpKontoModal`].
- `closeSmtpKontoModal()`: Dismisses SMTP modal [`settings-smtp.js:closeSmtpKontoModal`].
- `leseSmtpFormular()`: Reads SMTP form inputs [`settings-smtp.js:leseSmtpFormular`].
- `testSmtpConnectionFromModal()`: Sends test handshake to configured SMTP host [`settings-smtp.js:testSmtpConnectionFromModal`].
- `saveSmtpKontoFromModal()`: Stores SMTP account credentials into safe storage [`settings-smtp.js:saveSmtpKontoFromModal`].
- `deleteSmtpKontoMitConfirm(konto)`: Deletes an SMTP account [`settings-smtp.js:deleteSmtpKontoMitConfirm`].
- Child subdirectories:
  - [Settings Templates](./templates/README.md): Document templates, DIN 5008 print previews, and formatting utilities.

## Invariants
- `[settings-print.js:generatePdf]`: Generating a PDF for an active invoice irrevocably finalizes and locks the document (`isLocked = true`) under GoBD compliance rules.
- `[settings-mahnung.js:generateMahnungPdf]`: Mahnungen can only be generated for invoices in status `Überfällig` that have already undergone GoBD locking.
- `[settings-backup.js:handleRestoreBackup]`: Restoring a database snapshot requires typing the explicit confirmation keyword `"BESTÄTIGEN"`.
- `[settings-form.js:AUFBEWAHRUNGSFRISTEN_BEG_IV]`: Enforces legal retention constraints under Bürokratieentlastungsgesetz IV (8 years for invoices, 10 years for books/annual financial statements).

## Side Effects
- `[settings-backup.js]`: Executes database backups, restores, and checksum verification via IPC `window.api`.
- `[settings-form.js]`: Modifies persistent application settings in the SQLite database via `window.api.saveEinstellung`.
- `[settings-smtp.js]`: Connects to external SMTP mail servers across the network for testing and saves encrypted credentials.
- `[settings-print.js]`: Modifies DOM elements `#print-template` and `#pdf-preview-container`, triggering Electron `printToPDF`.

## Verification
- Run: `npm test`
