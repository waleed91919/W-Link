# Controllers Package

## Overview
The `controllers` package houses the core application and business logic for the W-Link ERP construction management desktop application. It implements enterprise business rules, construction law compliance (VOB/B, VOB/C, BGB, HOAI), financial processing (cumulative billing, § 48 EStG Bauabzugsteuer, § 13b UStG, SEPA, SOKA-BAU), labor compliance (ArbZG, MiLoG), and document workflow orchestration for construction companies (Bauhandwerk, Ausbaugewerbe, Hoch- und Tiefbau).

## Interface
- Child Subsystems:
  - [`./banking/README.md`](./banking/README.md): Electronic statement parsing (CAMT/MT940/CSV), OPOS reconciliation, and statutory default interest engine.
  - [`./efb/README.md`](./efb/README.md): German public procurement price sheets (EFB 221, 222, 223) under VHB Bund.
  - [`./vob/README.md`](./vob/README.md): Construction legal correspondence (§§ 4, 6, 12 VOB/B, § 650f BGB).
  - [`./zeiterfassung/README.md`](./zeiterfassung/README.md): Employee time tracking, ArbZG rest periods, MiLoG audit trails, and BRTV Bau travel allowances.
- Local Controller Modules:
  - [`AngebotController`](./AngebotController.js): Quote lifecycle, snapshot freezing, versioning, and project conversion.
    - `normalizeInEndsumme`, `round2`, `calculateTotals`, `freezeAngebot`, `createVersion`, `acceptAngebot`, `createProjektFromAngebot`, `validateAngebot` [AngebotController.js:8]
  - [`AufmassController`](./AufmassController.js): REB 23.003 formula evaluation and VOB Part C overmeasurement deduction rules.
    - `evaluateFormula`, `calculateREBFormula`, `loadAufmassForPosition`, `saveAufmassForPosition`, `calculateAufmassTotals`, `validateAufmass`, `applyUebermessungRule`, `calculateNettoAufmass` [AufmassController.js:14]
  - [`BankingController`](./BankingController.js): Banking facade delegating to `StatementParser`, `OposMatching`, `InterestCalculator`, and `BankingUtils`.
    - `BASE_INTEREST_RATES`, `CURRENT_BASE_RATE`, `parseCamt053`, `parseMt940`, `parseCsvStatement`, `matchTransaction`, `matchTransactionsAgainstOpos`, `getBaseRateForDate`, `calculateDefaultInterest`, `calculateLatePaymentFee`, `calculateMahnungClaims`, `calculateTransactionHash`, `validateIban` [BankingController.js:8-88]
  - [`BautagebuchController`](./BautagebuchController.js): Site diary validation, labor hour totals, and warranty period calculation.
    - `validateTagebuch`, `calculateTotalHours`, `calculateWarrantyEndDate`, `validateAbnahmeprotokoll` [BautagebuchController.js:6]
  - [`BautagebuchMobileController`](./BautagebuchMobileController.js): Mobile construction incident reporting, VOB incident storage, and print rendering.
    - `buildDailyReport`, `createBedenkenanzeige`, `createBehinderungsanzeige`, `generateUUID`, `saveVobMeldung`, `getVobMeldungen`, `deleteVobMeldung`, `generateVobHtml`, `BEDENKEN_KATEGORIEN`, `BEHINDERUNG_URSACHEN` [BautagebuchMobileController.js:8]
  - [`ControllingController`](./ControllingController.js): Project financial KPIs, budget variance monitoring, and § 48b EStG compliance checks.
    - `checkSec48bCompliance`, `calculateProjectKPIs` [ControllingController.js:6]
  - [`CumulativeBillingController`](./CumulativeBillingController.js): VOB/B § 16 cumulative billing, prior bill netting, and security retention management.
    - `calculateCumulativeInvoice`, `getEscrowDeadline`, `createSecurityRetentionEntry`, `effectivePreviousNet` [CumulativeBillingController.js:9]
  - [`DatanormParser`](./DatanormParser.js): DATANORM 4.0 / 5.0 streaming and text parser with CP850 character decoding.
    - `getCp850Table`, `decodeCp850`, `parsePrice`, `parseLine`, `parseDatanormText`, `importDatanormFileStream`, `importDatanormFiles` [DatanormParser.js:14]
  - [`EFBController`](./EFBController.js): Procurement pricing facade integrating EFB 221, 222, and 223 modules.
    - `getDefaultProfile`, `getDefaultBgkDetails`, `parsePct`, `mergeProfile`, `calculateEFB221`, `getPositionCostBreakdown`, `calculateEFB223`, `generateEFB221Html`, `generateEFB223Html`, `calculateEFB222`, `generateEFB222Html` [EFBController.js:11]
  - [`IDSConnectController`](./IDSConnectController.js): IDS Connect 2.5 wholesale interface for SHK/electrical supplier catalogs and cart exchange.
    - `buildLaunchUrl`, `parseShoppingCartXml`, `generateCartExportXml`, `parseOpenMasterdataResponse`, `calculateCalculatedPrices` [IDSConnectController.js:11]
  - [`InvoiceController`](./InvoiceController.js): Invoice validation, tax line calculations, Leitweg-ID validation, and cancellation/credit notes.
    - `round2`, `calculateTotals`, `sumPreviousRetention`, `computeProjectBalance`, `validateSaveDocument`, `calculateDueDateWorkingDays`, `computeLeitwegIdChecksum`, `validateLeitwegId`, `createStornoData`, `createGutschriftData` [InvoiceController.js:12]
  - [`KalkulationController`](./KalkulationController.js): Cost estimation engine (Mittellohn, Zuschlagssätze, unit pricing, profit margins).
    - `getDefaultProfile`, `calculateMittellohnStructure`, `calculatePosition`, `calculateProjectKalkulation` [KalkulationController.js:9]
  - [`MaengelController`](./MaengelController.js): Defect tracking kataster, deadline traffic-light engine, and § 641 Abs. 3 BGB Druckzuschlag calculation.
    - `getValidStatuses`, `calculateFristAmpel`, `calculateDruckzuschlag`, `generateMahnschreibenText`, `generateMahnschreibenHtml`, `saveMangel`, `updateMangelStatus`, `getKataster`, `executeErsatzvornahme`, `deleteMangel` [MaengelController.js:10]
  - [`NachtragController`](./NachtragController.js): Change order management and supplementary offer calculation under VOB/B § 2 and BGB § 650b.
    - `calculateNachtragTotals`, `validateNachtrag`, `getRechtsgrundlageLabel`, `buildLvPositionsForNachtrag`, `extractApprovedPositionsForInvoice` [NachtragController.js:12]
  - [`SepaController`](./SepaController.js): ISO 20022 pain.008 XML direct debit generator, TARGET2 holiday calendar, and Creditor ID validator.
    - `validateIban`, `validateBic`, `maskIban`, `isTarget2BankingDay`, `calculateTarget2DueDate`, `generateMandateReference`, `buildPreNotification`, `generatePain00800108`, `generatePain00800102`, `validateGlaeubigerId` [SepaController.js:12]
  - [`SokaBauController`](./SokaBauController.js): Construction social funds contribution calculation and DTA-Bau / XML declaration generator.
    - `getBeitragssaetze`, `getMindestlohnGrenzen`, `calculateArbeitnehmerMonat`, `calculateMonatsmeldungGesamt`, `generateDtaBauString`, `generateSokaBauXml` [SokaBauController.js:10]
  - [`SubcontractorComplianceController`](./SubcontractorComplianceController.js): Auditor for subcontractor certifications, insurance coverage, and social security clearances.
    - `verifySubcontractorCompliance`, `auditAllSubcontractors` [SubcontractorComplianceController.js:8]
  - [`SubcontractorController`](./SubcontractorController.js): German withholding tax (§ 48 EStG Bauabzugsteuer 15%), reverse-charge (§ 13b UStG), and § 35a EStG tax deductions.
    - `checkSec48bStatus`, `calculateBauabzugsteuer`, `validateReverseCharge`, `calculateSec35aBreakdown` [SubcontractorController.js:8]
  - [`VobCorrespondenceController`](./VobCorrespondenceController.js): Facade for VOB correspondence generators (disruption, concern, security, acceptance).
    - `formatCurrency`, `formatDate`, `addCalendarDays`, `addWorkingDays`, `generateBehinderungsanzeige`, `generateBedenkenanmeldung`, `calculateBauhandwerkersicherung`, `generateBauhandwerkersicherungSchreiben`, `generateAbnahmeaufforderung` [VobCorrespondenceController.js:8]
  - [`WorkflowController`](./WorkflowController.js): Cross-document pipeline orchestrator (quote -> confirmation -> cumulative invoice -> final invoice), DA11 measurement import, and warranty retention release.
    - `normalizeOz`, `sollBetrag`, `offenerBetrag`, `buildRechnungFromVorgaenger`, `buildPositionenFromAufmass`, `buildSchlussrechnung`, `parseDa11ToImport`, `nextBelegNr`, `buildRetentionRelease` [WorkflowController.js:12]
  - [`ZeiterfassungController`](./ZeiterfassungController.js): Time tracking facade integrating labor compliance, collective agreements, and persistence managers.
    - `calculateWorkTime`, `calculateBRTVWegezeit`, `checkRuhezeit`, `validatePunchEvent`, `calculateMonatsuebersicht`, `pruefeArbzgKonformitaet`, `checkMilogAufzeichnungsfrist`, `checkMilogAufbewahrungsfrist`, `saveZeiteintrag`, `getZeiteintraege`, `deleteZeiteintrag`, `hardDeleteZeiteintrag` [ZeiterfassungController.js:12]

## Invariants
- Immutability of accepted proposals: Accepting an offer freezes the document state, disallowing mutations without creating an explicit new version [AngebotController.js:77].
- VOB/B cumulative progression: Final invoices deduct all previous net progress billings and cumulative payments before determining final payable balance [CumulativeBillingController.js:34].
- Construction tax withholding: 15% Bauabzugsteuer (§ 48 EStG) must be applied to construction payments unless an authenticated exemption certificate (§ 48b EStG) is valid on payment date [SubcontractorController.js:52].
- Pressure retention on defects: Remedy withholding under § 641 Abs. 3 BGB equals double (2.0x) estimated remedy costs [MaengelController.js:63].
- Measurement deduction thresholds: VOB/C rules dictate openings <= 2.5 m² (area) or <= 0.1 m³ (volume) are overmeasured and not deducted [AufmassController.js:140].
- SEPA & Banking compliance: ISO 20022 message generations enforce valid Creditor Identifier syntax, uppercase IBANs, and strict TARGET2 settlement dates [SepaController.js:80, 192].
- Electronic invoicing compliance: Leitweg-ID format and ISO 7064 Mod 97-10 checksum validation are enforced for public sector invoices [InvoiceController.js:233].
- Time tracking compliance: 10h daily ceiling and 11h minimum rest intervals (ArbZG), 7-day recording window and 24-month retention lock (MiLoG § 17) [ZeiterfassungController.js:15].

## Side Effects
- Database transactions: Performs `INSERT`, `UPDATE`, and `DELETE` operations on SQLite tables (`zeiterfassung`, `maengel`, `bautagebuch_vob`, `dokumente`, `nummernkreise`) [ZeiterfassungController.js:21, MaengelController.js:122, BautagebuchMobileController.js:82, WorkflowController.js:149].
- Audit logging: Writes append-only audit trail records via `auditLogger.appendAuditLog` for sensitive operations (invoices, time tracking, defects, compliance) [ZeiterfassungController.js:21, MaengelController.js:132].
- External export file generation: Generates SEPA pain.008 XML, SOKA-BAU DTA/XML, IDS Connect XML, and VOB HTML print documents [SepaController.js:212, SokaBauController.js:140, IDSConnectController.js:56].
- Error handling: Throws runtime errors on invariant violations, locked records, or invalid XML/SEPA structures.

## Verification
- Run: `npm test`
