# Editor Subsystem

## Overview
Provides core calculation, position editing, table rendering, document export (ZUGFeRD PDF/A-3 and XRechnung XML), and email dispatching for invoices and offers. Coordinates position line-item lifecycle, general contractor deductions (`Bauumlage`), cumulative billing settlements, and date previews.

## Interface
- `extractLaufendeNummer(nr)`: Extracts the final numeric sequence from a document number string [`editor-calculation.js:extractLaufendeNummer`].
- `calculateRechnungTotals()`: Calculates intermediate net totals, VAT breakdown, discounts, down payments, and security retentions [`editor-calculation.js:calculateRechnungTotals`].
- `exportZugferdPdfFromModal()`: Generates and exports a hybrid ZUGFeRD PDF/A-3 document [`editor-export.js:exportZugferdPdfFromModal`].
- `exportXRechnungXMLFromModal()`: Exports structured XML following the XRechnung / EN 16931 profile [`editor-export.js:exportXRechnungXMLFromModal`].
- `previewAngebotPdf()`: Renders preview PDF for the current offer [`editor-export.js:previewAngebotPdf`].
- `previewLieferscheinPdf(lsId)`: Generates PDF preview for delivery note [`editor-export.js:previewLieferscheinPdf`].
- `openAufmassModalForPosition(posId)`: Launches measurement calculation modal for a specific line item [`editor-export.js:openAufmassModalForPosition`].
- `collectERechnungExportData(options)`: Compiles verified invoice data for electronic invoicing export [`editor-export.js:collectERechnungExportData`].
- `validateERechnungForB2G(currentDoc, customer)`: Validates document compliance against EN 16931 rules [`editor-export.js:validateERechnungForB2G`].
- `renderEN16931Fehlerliste(errors)`: Displays visual error listing for failed electronic invoice validation [`editor-export.js:renderEN16931Fehlerliste`].
- `sortEN16931FehlerLeitwegZuerst(errors)`: Prioritizes Leitweg-ID errors at the top of error messages [`editor-export.js:sortEN16931FehlerLeitwegZuerst`].
- `openBelegEmailModal()`: Opens modal dialog configured to send document PDFs via SMTP [`editor-export.js:openBelegEmailModal`].
- `sendeBelegEmailFromModal()`: Dispatches document email via configured SMTP account [`editor-export.js:sendeBelegEmailFromModal`].
- `fuelleEmailTemplate(typ, kontext)`: Populates email subject and body placeholders [`editor-export.js:fuelleEmailTemplate`].
- `collectBelegEmailContext()`: Resolves email recipient and document context from current modal [`editor-export.js:collectBelegEmailContext`].
- `ladeEmailKontoSelect()`: Loads active SMTP accounts into dropdown [`editor-export.js:ladeEmailKontoSelect`].
- `openSmtpSetupHinweis()`: Navigates user to SMTP configuration settings [`editor-export.js:openSmtpSetupHinweis`].
- `closeEmailModal()`: Hides the email modal dialog [`editor-export.js:closeEmailModal`].
- `toggleEmailPdfKopie(checked)`: Toggles preference to store PDF copies during dispatch [`editor-export.js:toggleEmailPdfKopie`].
- `ladeEmailHistorie(belegTyp, belegId)`: Loads and renders previous email dispatch logs [`editor-export.js:ladeEmailHistorie`].
- `toggleEmailHistorie()`: Toggles collapsible history view [`editor-export.js:toggleEmailHistorie`].
- `wiederholeEmailVersandAusHistorie(historieId, belegTyp, belegId)`: Re-triggers failed email transmission [`editor-export.js:wiederholeEmailVersandAusHistorie`].
- `addRechnungPosition()`: Appends a blank item row to the current positions collection [`editor-positions.js:addRechnungPosition`].
- `removeRechnungPosition(id)`: Removes a line item row by ID [`editor-positions.js:removeRechnungPosition`].
- `handlePositionChange(id, field, value)`: Updates item fields and triggers recalculation [`editor-positions.js:handlePositionChange`].
- `getArtikelName(artikelId, customName)`: Formats article name with EAN if available [`editor-positions.js:getArtikelName`].
- `handleArtikelAutocomplete(posId, query)`: Matches user input against master article catalog [`editor-positions.js:handleArtikelAutocomplete`].
- `setRabattType(type)`: Switches global discount calculation between percentage and fixed Euro amount [`editor-positions.js:setRabattType`].
- `syncSicherheitseinbehalt(sourceId)`: Synchronizes retention percentage across input fields [`editor-positions.js:syncSicherheitseinbehalt`].
- `addBauumlagePosition(type, percentValue)`: Inserts general contractor apportionment deduction line item [`editor-positions.js:addBauumlagePosition`].
- `toggleBauumlageMenu(e)`: Toggles contractor deduction dropdown menu [`editor-positions.js:toggleBauumlageMenu`].
- `closeBauumlageMenu()`: Closes contractor deduction dropdown menu [`editor-positions.js:closeBauumlageMenu`].
- `createRechnungPositionRow(pos, index)`: Creates DOM row element for position table [`editor-render.js:createRechnungPositionRow`].
- `renderRechnungPositionen()`: Renders position rows and updates totals [`editor-render.js:renderRechnungPositionen`].
- `renderVerrechnungen()`: Renders list of prior invoices credited against current invoice [`editor-render.js:renderVerrechnungen`].
- `populateSelects()`: Populates customer, project, and object selection dropdowns [`editor-render.js:populateSelects`].
- `populateVerrechnungSelect()`: Populates deductible prior invoice options [`editor-render.js:populateVerrechnungSelect`].
- `updateRechnungDatePreviews()`: Updates calendar weekday previews and warns for non-working days (§ 193 BGB) [`editor-render.js:updateRechnungDatePreviews`].
- `applyUnternehmensartVisibility()`: Adapts form sections according to business industry profile [`editor-render.js:applyUnternehmensartVisibility`].
- Child subdirectories:
  - [Editor Events](./events/README.md): Event handlers, mode toggles, and form listeners.
  - [Editor Save](./save/README.md): Document persistence, cancellation, and lifecycle status transitions.

## Invariants
- `[editor-export.js:collectERechnungExportData]`: Electronic invoice export requires an existing, persisted document ID; unsaved drafts cannot be exported to XML/PDF/A-3.
- `[editor-export.js:validateERechnungForB2G]`: Invoices addressed to public entities (`B2G`) must conform to EN 16931 rules before export.
- `[editor-render.js:populateVerrechnungSelect]`: Invoices cannot be settled multiple times; prior invoices already settled in other invoices are excluded.
- `[editor-positions.js:addBauumlagePosition]`: Construction deduction positions require a positive net base sum.

## Side Effects
- `[editor-export.js]`: Calls `window.api.exportZugferdPdf`, `window.api.exportXRechnungXml`, and `window.api.sendBelegEmail` performing filesystem and SMTP network operations.
- `[editor-positions.js, editor-render.js]`: Modifies `state.currentRechnungPositionen` and the DOM table tree.
- `[editor-render.js:updateRechnungDatePreviews]`: Queries German holiday calendars and alters DOM preview warnings.

## Verification
- Run: `npm test`
