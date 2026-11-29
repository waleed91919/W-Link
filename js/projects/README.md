# Projects Subsystem

## Overview
Coordinates construction project management (`Bauvorhaben`), including project lifecycle tracking, budget and turnover calculations, construction diaries (`Bautagebuch`), formal acceptance protocols (`Abnahmeprotokoll` according to VOB/B § 14), supplemental claims (`Nachträge`), project controlling with § 48b EStG subcontractor verification, and measurement document flows.

## Interface
- `generateAufmassDocumentHtml(params)`: Renders formal HTML measurement document for print or preview [`project-aufmass-print.js:generateAufmassDocumentHtml`].
- `printAufmassBlattAction(blattId)`: Opens PDF preview of an individual measurement sheet [`project-aufmass-print.js:printAufmassBlattAction`].
- `printActiveSplitPositionAufmass()`: Generates PDF preview of current split-view position measurements [`project-aufmass-print.js:printActiveSplitPositionAufmass`].
- `printCurrentAufmassBlattModal()`: Prints currently edited measurement modal content [`project-aufmass-print.js:printCurrentAufmassBlattModal`].
- `calculateSchlussaufmassForProjekt()`: Merges all project sheets into a cumulative final measurement report [`project-aufmass-print.js:calculateSchlussaufmassForProjekt`].
- `selectWeatherQuick(wetterStr)`: Sets quick weather preset in construction diary [`project-bautagebuch.js:selectWeatherQuick`].
- `loadProjektBautagebuch(projectId)`: Loads and displays daily construction log entries [`project-bautagebuch.js:loadProjektBautagebuch`].
- `saveBautagebuchEntry()`: Saves a daily construction log entry with workforce, equipment, and obstruction notes [`project-bautagebuch.js:saveBautagebuchEntry`].
- `loadProjektAbnahmen(projectId)`: Fetches project formal acceptance protocols [`project-bautagebuch.js:loadProjektAbnahmen`].
- `openAbnahmeModal()`: Displays formal acceptance protocol creation modal [`project-bautagebuch.js:openAbnahmeModal`].
- `closeAbnahmeModal()`: Closes formal acceptance modal [`project-bautagebuch.js:closeAbnahmeModal`].
- `addMangelRow()`: Appends defect inspection row to acceptance protocol [`project-bautagebuch.js:addMangelRow`].
- `removeMangelRow(idx)`: Removes defect entry from protocol [`project-bautagebuch.js:removeMangelRow`].
- `renderMaengelList()`: Renders defect rows in modal [`project-bautagebuch.js:renderMaengelList`].
- `initSignCanvas(canvasId)`: Initializes HTML5 canvas for digital signatures [`project-bautagebuch.js:initSignCanvas`].
- `clearCanvas(canvasId)`: Clears signature canvas [`project-bautagebuch.js:clearCanvas`].
- `saveAbnahmeprotokollData()`: Persists acceptance protocol and signatures [`project-bautagebuch.js:saveAbnahmeprotokollData`].
- `calculateProjektUmsatz(pRechnungen, paidStornoOriginalNrs)`: Computes consolidated project revenue handling cumulative and periodic billings [`project-calculations.js:calculateProjektUmsatz`].
- `loadProjektControlling(projectId)`: Loads controlling figures, contribution margin, and incoming supplier invoices [`project-controlling.js:loadProjektControlling`].
- `openEingangsrechnungModal()`: Opens incoming invoice entry modal [`project-controlling.js:openEingangsrechnungModal`].
- `closeEingangsrechnungModal()`: Hides incoming invoice modal [`project-controlling.js:closeEingangsrechnungModal`].
- `calculateERBrutto()`: Calculates gross total and checks § 48b tax withholding warnings [`project-controlling.js:calculateERBrutto`].
- `checkSubcontractorWarningInModal()`: Evaluates supplier § 48b exemption status [`project-controlling.js:checkSubcontractorWarningInModal`].
- `saveEingangsrechnungData()`: Saves incoming invoice and handles Bauabzugsteuer retentions [`project-controlling.js:saveEingangsrechnungData`].
- `deleteEingangsrechnungAction(erId)`: Deletes an incoming supplier invoice [`project-controlling.js:deleteEingangsrechnungAction`].
- `showProjektDetails(id)`: Navigates to project detail dashboard and populates statistics [`project-detail.js:showProjektDetails`].
- `updateProjektHeaderUI(p, kunde)`: Updates project name, client, and status badge [`project-detail.js:updateProjektHeaderUI`].
- `updateProjektStatusUI(p)`: Updates status pill classes [`project-detail.js:updateProjektStatusUI`].
- `updateProjektNotizenUI(p)`: Updates project notes container [`project-detail.js:updateProjektNotizenUI`].
- `updateProjektProgressUI(umsatz, budget, progressVal, rest)`: Updates budget progress bar and remaining balance [`project-detail.js:updateProjektProgressUI`].
- `populateProjektRechnungenTable(pRechnungen)`: Renders associated invoices table [`project-detail.js:populateProjektRechnungenTable`].
- `populateProjektAngeboteTable(pAngebote)`: Renders associated offers table [`project-detail.js:populateProjektAngeboteTable`].
- `createRechnungForProjekt()`: Opens invoice creation dialog pre-filled with project context [`project-detail.js:createRechnungForProjekt`].
- `createAngebotForProjekt()`: Opens offer creation dialog pre-filled with project context [`project-detail.js:createAngebotForProjekt`].
- `closeProjektDetails()`: Closes project details and returns to project list [`project-detail.js:closeProjektDetails`].
- `switchProjektTab(tabKey)`: Toggles active sub-tab view (finanzen, aufmass, nachtraege, bautagebuch, controlling, efb, kalkulation, maengel) [`project-detail.js:switchProjektTab`].
- `loadProjektEFB(projectId)`: Loads and renders standard EFB price breakdown sheets [`project-detail.js:loadProjektEFB`].
- `loadProjektKalkulation(projectId)`: Loads preliminary and final costing views [`project-detail.js:loadProjektKalkulation`].
- `loadProjektMaengel(projectId)`: Loads project warranty defect management list [`project-detail.js:loadProjektMaengel`].
- `openAufmassUebergabeModal()`: Opens dialog to transfer measurements into invoice or order documents [`project-document-flow.js:openAufmassUebergabeModal`].
- `closeAufmassUebergabeModal()`: Closes measurement transfer modal [`project-document-flow.js:closeAufmassUebergabeModal`].
- `onUebergabeTypChange()`: Toggles cumulative billing calculation views [`project-document-flow.js:onUebergabeTypChange`].
- `executeAufmassUebergabe()`: Transfers consolidated quantities into target document line items [`project-document-flow.js:executeAufmassUebergabe`].
- `applyApprovedNachtraegeToCurrentInvoice()`: Appends approved supplemental orders into invoice positions [`project-document-flow.js:applyApprovedNachtraegeToCurrentInvoice`].
- `createAbschlagFromAufmassUI()`: Generates cumulative partial invoice from verified measurements [`project-document-flow.js:createAbschlagFromAufmassUI`].
- `createSchlussrechnungFromProjekt()`: Provisions final cumulative invoice with all prior deductions [`project-document-flow.js:createSchlussrechnungFromProjekt`].
- `verifyAufmassBlattUI(blattId)`: Approves measurement sheet from draft to verified state [`project-document-flow.js:verifyAufmassBlattUI`].
- `loadSecurityRetentionsUI(pId)`: Loads security retention overview [`project-document-flow.js:loadSecurityRetentionsUI`].
- `loadEinbehaltPanel()`: Renders warranty retentions management panel [`project-document-flow.js:loadEinbehaltPanel`].
- `releaseSecurityRetentionUI(retentionId, mode)`: Releases or substitutes security retentions via bank guarantee [`project-document-flow.js:releaseSecurityRetentionUI`].
- `createRechnungFromVorgaengerUI(vorgaengerId, vorgaengerTyp)`: Direct creation of invoice from predecessor document [`project-document-flow.js:createRechnungFromVorgaengerUI`].
- `openProjektModal(id)`: Opens project creation or editing modal [`project-form.js:openProjektModal`].
- `closeProjektModal()`: Dismisses project modal [`project-form.js:closeProjektModal`].
- `saveProjekt()`: Validates and saves project master data [`project-form.js:saveProjekt`].
- `renderProjekte(searchQuery)`: Renders project card grid with search filtering [`project-list.js:renderProjekte`].
- `createProjektCardElement(p, kunde, umsatz, progressVal, statusColor)`: Generates project overview card DOM element [`project-list.js:createProjektCardElement`].
- `loadProjektNachtraege(projectId)`: Fetches and displays supplemental contract claims [`project-nachtrag.js:loadProjektNachtraege`].
- `updateNachtragSums(e, g, a)`: Updates total sums for submitted, approved, and rejected supplements [`project-nachtrag.js:updateNachtragSums`].
- `openNachtragModal(nachtragId)`: Opens supplement editing dialog [`project-nachtrag.js:openNachtragModal`].
- `closeNachtragModal()`: Closes supplement modal [`project-nachtrag.js:closeNachtragModal`].
- `addNachtragPositionRow()`: Appends line item to supplement claim [`project-nachtrag.js:addNachtragPositionRow`].
- `removeNachtragPositionRow(idx)`: Deletes line item from supplement [`project-nachtrag.js:removeNachtragPositionRow`].
- `renderNachtragPositionsTable()`: Renders position lines and subtotals [`project-nachtrag.js:renderNachtragPositionsTable`].
- `updateNachtragPos(idx, field, val)`: Updates supplement position field [`project-nachtrag.js:updateNachtragPos`].
- `saveNachtragData()`: Saves supplemental offer and associated items [`project-nachtrag.js:saveNachtragData`].
- `updateNachtragStatusAction(nachtragId, status)`: Updates supplement approval status and syncs approved lines into project BoQ [`project-nachtrag.js:updateNachtragStatusAction`].
- `deleteNachtragAction(nachtragId)`: Deletes a supplemental claim [`project-nachtrag.js:deleteNachtragAction`].
- Child subdirectories:
  - [Project Aufmaß](./aufmass/README.md): Quantity surveying, measurement sheets, GAEB/DA11 file interchange, and calculation formulas.

## Invariants
- `[project-document-flow.js:executeAufmassUebergabe]`: Projects must have a valid `kundeId`; documents in protected statuses (`Festgeschrieben`, `Bezahlt`, `Storniert` or `isLocked = true`) cannot be modified without audit approval.
- `[project-calculations.js:calculateProjektUmsatz]`: Draft and cancelled invoices are excluded from turnover; cumulative billing uses the maximum accumulated performance value.
- `[project-controlling.js:checkSubcontractorWarningInModal]`: Subcontractors without valid § 48b EStG exemption certificates require a mandatory 15% construction withholding tax deduction.
- `[project-form.js:saveProjekt]`: Name and client are mandatory; project end date must not be earlier than start date.

## Side Effects
- `[project-bautagebuch.js, project-controlling.js, project-document-flow.js, project-form.js, project-nachtrag.js]`: Executes IPC persistence calls via `window.api` modifying SQLite database tables.
- Mutates DOM dashboards, card grids, signature canvases, and modal dialogs.

## Verification
- Run: `npm test`
