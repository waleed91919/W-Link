# Repositories Layer

## Overview
Central repository data-access package providing the domain database facade (`dbAPI`) and individual repository modules for commercial documents, construction site management, measurement sheets (REB 23.003 / DA11), change orders (Nachträge), time tracking (MiLoG), SOKA-BAU returns, wholesale imports (IDS Connect / DATANORM), and EFB pricing sheets.

## Interface
- Child Subsystems:
  - [`./banking/README.md`](./banking/README.md): Banking accounts, transaction imports, reconciliation, and SEPA direct debit runs.
  - [`./gaeb/README.md`](./gaeb/README.md): GAEB X83 XML tender parsing, persistence, loader, and document linking.
- Local Repository Modules:
  - `[index.js:initRepositories]` - Assembles database facade (`dbAPI`) and individual repository module instances.
  - `[document_repo.js:createDocumentRepo]` - Factory function providing document lifecycle methods.
  - `[document_repo.js:getDocumentById]` - Retrieves single document with line items and deduction entries.
  - `[document_repo.js:saveDocument]` - Atomically saves invoice, quote, order confirmation, or delivery note with GoBD lock checks, stock deductions, and audit logging.
  - `[document_repo.js:bulkSaveDocuments]` - Transactional bulk save for multiple documents.
  - `[document_repo.js:deleteDocument]` - Deletes draft document and reverses article stock deduction; locked or numbered invoices are blocked from deletion.
  - `[document_repo.js:updateDocumentStatus]` - Updates document status fields with audit logging.
  - `[document_repo.js:entsperreBeleg]` - Unlocks locked document with mandatory audit justification.
  - `[document_repo.js:buchenGutschrift]` - Posts credit note referencing an original invoice.
  - `[document_repo.js:storniereRechnung]` - Creates GoBD cancellation invoice and marks original invoice as cancelled.
  - `[document_repo.js:verifiziereAuditKette]` - Verifies SHA-256 cryptographic audit trail integrity.
  - `[kunden_artikel_repo.js:createKundenArtikelRepo]` - Factory function for customers and article master data.
  - `[kunden_artikel_repo.js:saveArtikel]` - Inserts or updates article record.
  - `[kunden_artikel_repo.js:deleteArtikel]` - Soft-deletes article if referenced in documents or deletes physically if unreferenced.
  - `[kunden_artikel_repo.js:saveKunde]` - Inserts or updates customer record with § 48b tax exemption sync and auto-numbering.
  - `[kunden_artikel_repo.js:deleteKunde]` - Soft-deletes customer if historical documents/projects exist.
  - `[kunden_artikel_repo.js:bulkSaveKunden]` - Batch persists customer records in single transaction.
  - `[aufmass_repo.js:createAufmassRepo]` - Factory function for measurement and quantity surveying.
  - `[aufmass_repo.js:getAufmassById]` - Retrieves measurement header and line items by ID.
  - `[aufmass_repo.js:saveAufmassForPosition]` - Persists room formula lines for an invoice line item.
  - `[aufmass_repo.js:getAufmassBlaetter]` - Retrieves REB 23.003 measurement sheets and lines for a project.
  - `[aufmass_repo.js:saveAufmassBlatt]` - Saves measurement sheet header and formula rows.
  - `[aufmass_repo.js:mergeSchlussaufmass]` - Merges verified measurement sheets into project bill of quantities with contract pricing.
  - `[aufmass_repo.js:exportGAEBX31]` - Generates GAEB X31 XML measurement data from project sheets.
  - `[aufmass_repo.js:importGAEBX31]` - Imports GAEB X31 XML measurement data into project sheets.
  - `[aufmass_repo.js:importDA11]` - Imports REB 23.003 DA11 measurement files into draft sheets.
  - `[aufmass_repo.js:verifyAufmassBlatt]` - Verifies measurement sheet (`VERIFIED`) enabling inclusion in final billing.
  - `[aufmass_repo.js:getKumulativeAbrechnung]` - Aggregates cumulative billing history and VOB/B payment balances.
  - `[controlling_bautagebuch_repo.js:createControllingBautagebuchRepo]` - Factory function for site diaries, claims, inspections, and project controlling.
  - `[controlling_bautagebuch_repo.js:getNachtraege]` - Lists VOB/B change orders (Nachträge) for a project.
  - `[controlling_bautagebuch_repo.js:saveNachtrag]` - Persists change order header and line items.
  - `[controlling_bautagebuch_repo.js:updateNachtragStatus]` - Transitions change order status and auto-imports approved claims into project LV.
  - `[controlling_bautagebuch_repo.js:uebernehmeNachtragInsLV]` - Imports approved change order items into project LV (`projekt_positionen`).
  - `[controlling_bautagebuch_repo.js:getBautagebuch]` - Retrieves daily construction log entries for a project.
  - `[controlling_bautagebuch_repo.js:saveBautagebuch]` - Saves daily construction report with weather, personnel, equipment, and photos.
  - `[controlling_bautagebuch_repo.js:getAbnahmeprotokolle]` - Retrieves formal VOB inspection certificates.
  - `[controlling_bautagebuch_repo.js:saveAbnahmeprotokoll]` - Saves formal VOB inspection certificate with warranty and retention terms.
  - `[controlling_bautagebuch_repo.js:getEingangsrechnungen]` - Lists incoming vendor/subcontractor invoices.
  - `[controlling_bautagebuch_repo.js:saveEingangsrechnung]` - Saves incoming invoice with § 48b tax withholding checks.
  - `[controlling_bautagebuch_repo.js:deleteEingangsrechnung]` - Deletes unpaid incoming invoices.
  - `[controlling_bautagebuch_repo.js:getControllingStats]` - Computes target vs actual project costs across labor, materials, equipment, and subcontractors.
  - `[controlling_bautagebuch_repo.js:saveProjekt]` - Persists project master record and line items, preventing duplicate project creation from source quotes.
  - `[controlling_bautagebuch_repo.js:getProjektMitPositionen]` - Retrieves project with associated LV positions.
  - `[controlling_bautagebuch_repo.js:getVobMeldungen]` - Queries § 4 Abs. 3 / § 6 Abs. 1 VOB/B delay and concern notices.
  - `[controlling_bautagebuch_repo.js:saveVobMeldung]` - Saves VOB delay or defect notice.
  - `[controlling_bautagebuch_repo.js:generateVobMeldungPdfHtml]` - Renders HTML representation of VOB notice.
  - `[efb_repo.js:createEfbRepo]` - Factory function for EFB pricing sheets 221 and 223 (VHB Bund).
  - `[efb_repo.js:getEfbProfile]` - Retrieves EFB surcharge profile for a project.
  - `[efb_repo.js:saveEfbProfile]` - Saves EFB wage base and surcharge percentages.
  - `[efb_repo.js:getEfbKalkulation]` - Computes Formblatt 221 and 223 pricing sheets.
  - `[backup_repo.js:createBackupRepo]` - Factory function for SQLite backup and restore operations.
  - `[backup_repo.js:createBackup]` - Triggers automated or manual backup via `backupService`.
  - `[backup_repo.js:getBackupHistory]` - Lists backup execution history records.
  - `[backup_repo.js:verifyBackup]` - Verifies backup file integrity.
  - `[backup_repo.js:restoreBackup]` - Restores database state from a backup archive.
  - `[kalkulation_datanorm_maengel_repo.js:createKalkulationDatanormMaengelRepo]` - Factory function for costing, DATANORM catalogs, and defect management.
  - `[kalkulation_datanorm_maengel_repo.js:saveZuschlagskalkulationStamm]` - Saves master surcharge costing profile.
  - `[kalkulation_datanorm_maengel_repo.js:startDatanormImport]` - Imports DATANORM catalog files into database.
  - `[kalkulation_datanorm_maengel_repo.js:getMaengelKataster]` - Queries defect registry records.
  - `[kalkulation_datanorm_maengel_repo.js:saveMangel]` - Persists defect record with photo attachments.
  - `[zeiterfassung_repo.js:createZeiterfassungRepo]` - Factory function for MiLoG time tracking and personnel master data.
  - `[zeiterfassung_repo.js:saveMitarbeiter]` - Saves employee master data.
  - `[zeiterfassung_repo.js:getZeiteintraege]` - Queries time tracking records.
  - `[zeiterfassung_repo.js:saveZeiteintrag]` - Persists time record with ArbZG compliance checks.
  - `[zeiterfassung_repo.js:getZeiterfassungMonatsauswertung]` - Computes monthly time summary and ArbZG compliance report.
  - `[ids_connect_repo.js:createIdsConnectRepo]` - Factory function for IDS Connect wholesale interface.
  - `[ids_connect_repo.js:saveIdsKonto]` - Saves wholesaler account credentials.
  - `[ids_connect_repo.js:importCartToDocument]` - Imports IDS shopping cart XML items into document positions.
  - `[sokabau_subcontractor_repo.js:createSokabauSubcontractorRepo]` - Factory function for SOKA-BAU monthly returns and subcontractor compliance.
  - `[sokabau_subcontractor_repo.js:generateSokaMonatsmeldung]` - Generates monthly SOKA-BAU declaration from time records.
  - `[sokabau_subcontractor_repo.js:saveSokaMeldung]` - Persists SOKA-BAU monthly report.
  - `[sokabau_subcontractor_repo.js:exportSokaFiles]` - Exports SOKA-BAU DTA/XML files.
  - `[sokabau_subcontractor_repo.js:getSubcontractorCompliance]` - Evaluates compliance status of subcontractor exemption certificates (§ 48b, SOKA-BAU UB).
  - `[gaeb_tender_repo.js:createGaebTenderRepo]` - Factory function for GAEB tender pricing drafts.
  - `[gaeb_tender_repo.js:createTenderDraft]` - Creates tender pricing draft for an imported X83 dataset.
  - `[gaeb_tender_repo.js:saveTenderDraft]` - Saves unit prices and bidder requirements with strict zero-price confirmation rules.
  - `[gaeb_tender_repo.js:getTenderDraftForExport]` - Validates and formats tender draft for X84 price quote export.
  - `[system_repo.js:createSystemRepo]` - Factory function for global configuration and full state export.
  - `[system_repo.js:getFullState]` - Loads entire ERP state for frontend bootstrapping.
  - `[system_repo.js:saveEinstellung]` - Persists application setting key-value pair.
  - `[system_repo.js:getEinstellung]` - Retrieves setting value by key.
  - `[workflow_repo.js:createWorkflowRepo]` - Factory function for commercial workflow transitions.
  - `[workflow_repo.js:createRechnungFromVorgaenger]` - Creates invoice from predecessor quote, order confirmation, or delivery note.
  - `[workflow_repo.js:createAbschlagFromAufmass]` - Creates cumulative partial invoice from verified measurement sheets.
  - `[workflow_repo.js:createSchlussrechnung]` - Creates final invoice (`SCHLUSSRECHNUNG`) with full measurement and change order deductions.
  - `[workflow_repo.js:getVorgangskette]` - Traces complete commercial lifecycle chain for a project.

## Invariants
- `[document_repo.js:saveDocument]` - Modifications to locked documents (`isLocked = 1`) or frozen quotes (`freeze_snapshot_json`) are rejected.
- `[document_repo.js:deleteDocument]` - Deletion of locked documents or invoices with assigned numbers is blocked.
- `[document_repo.js:storniereRechnung]` - Storno invoices require negative amounts and non-empty reference number.
- `[controlling_bautagebuch_repo.js:saveProjekt]` - Duplicate project creation for the same source quote (`source_angebot_id`) is prevented.
- `[controlling_bautagebuch_repo.js:updateNachtragStatus]` - Only change orders with status `'GENEHMIGT'` can be imported into project LV.
- `[aufmass_repo.js:mergeSchlussaufmass]` - Only measurement sheets with status `'VERIFIED'`, `'FINALIZED'`, or `'FREIGEGEBEN'` are merged into billing (unless explicitly overridden).
- `[gaeb_tender_repo.js:saveTenderDraft]` - Unit price of 0,00 € requires explicit confirmation (`is_zero_confirmed = 1`); text notes cannot be priced.

## Side Effects
- `[document_repo.js:saveDocument]` - Inserts/updates `dokumente`, `positionen`, `rechnung_verrechnungen`, mutates `artikel.bestand`, and writes audit log.
- `[kunden_artikel_repo.js:deleteArtikel]` - Mutates `artikel` (soft or hard delete) and writes audit log.
- `[kunden_artikel_repo.js:deleteKunde]` - Mutates `kunden` (soft or hard delete) and writes audit log.
- `[controlling_bautagebuch_repo.js:saveProjekt]` - Inserts/updates `projekte` and `projekt_positionen`.
- `[controlling_bautagebuch_repo.js:saveBautagebuch]` - Inserts/updates `bautagebuch`.
- `[aufmass_repo.js:saveAufmassBlatt]` - Inserts/updates `aufmass_blaetter` and `aufmass_zeilen`.
- `[workflow_repo.js:createSchlussrechnung]` - Inserts `dokumente`, links `aufmass_blaetter`, and writes audit log.
- `[backup_repo.js:restore]` - Overwrites database file and restarts Electron application.

## Verification
- Run: `npm test`
