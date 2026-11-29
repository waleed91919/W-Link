# EFB Pricing Sheets Subsystem

## Overview
The EFB (Einheitliche Formblätter Preisermittlung) subsystem implements calculation engines and HTML print generators for German public tender pricing sheets according to the German Federal Procurement Manual (Vergabehandbuch Bund - VHB 2024/2026). It covers Formblatt 221 (Zuschlagskalkulation), Formblatt 222 (Endsummenkalkulation), and Formblatt 223 (Aufgliederung der Einheitspreise), including cross-sheet reconciliation (Verprobung).

## Interface
- [`EfbUtils`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/efb/efb-utils.js#L6): Standard markup profiles, site overhead (BGK) presets, numeric sanitization, and currency formatting.
  - `getDefaultProfile()` [efb-utils.js:10]
  - `getDefaultBgkDetails()` [efb-utils.js:46]
  - `_parseNumberOrZero(val, defaultVal)` [efb-utils.js:63]
  - `mergeProfile(profile)` [efb-utils.js:73]
  - `_formatCurrency(v)` [efb-utils.js:85]
- [`Efb221`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/efb/efb221.js#L8): Formblatt 221 calculation logic (Mittellohn, Zuschläge, Verrechnungslohn, and position-level EKT breakdown).
  - `calculateMittellohn(mergedProfile)` [efb221.js:10]
  - `calculateZuschlaege(profile, mergedProfile)` [efb221.js:22]
  - `calculateEndsumme(positions, kalkulationslohn, verrechnungslohn, zuschlaege)` [efb221.js:67]
  - `calculateEFB221(project, positions, profile)` [efb221.js:115]
  - `getPositionCostBreakdown(pos, vl, zuschlaege)` [efb221.js:169]
- [`Efb222`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/efb/efb222.js#L8): Formblatt 222 calculation logic (Endsummenkalkulation) and HTML price sheet generator.
  - `calculateEFB222(project, positions, bgkDetails, profile)` [efb222.js:10]
  - `generateEFB222Html(project, efb222Result, companyInfo)` [efb222.js:217]
- [`Efb223`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/efb/efb223.js#L8): Formblatt 223 itemized unit price breakdown logic and mathematical verification against EFB 221.
  - `calculateEFB223Positions(positions, vl, zuschlaege)` [efb223.js:10]
  - `verifyEFB223Verprobung(summeGesamtbetrag, angebotssumme221)` [efb223.js:48]
  - `calculateEFB223(positions, efb221Result)` [efb223.js:58]
- [`EfbHtml`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/efb/efb-html.js#L8): Standard DIN A4 print template generator for EFB 221 and EFB 223.
  - `generateEFB221Html(project, efb221Result, companyInfo)` [efb-html.js:10]
  - `generateEFB223Html(project, efb223Result, companyInfo)` [efb-html.js:137]

## Invariants
- Safe zero-preservation: `_parseNumberOrZero` preserves intentional `0.00%` markups and rates without triggering default fallback values [efb-utils.js:64].
- Verrechnungslohn (VL) derivation: Formblatt 221 computes `VL = Kalkulationslohn + Zuschlag Lohn (EUR)` [efb221.js:126], whereas Formblatt 222 derives `VL` endogenously by transferring uncovered residual overheads onto direct labor [efb222.js:133-136].
- Mathematical verification (Verprobung): EFB 223 total sum must reconcile with EFB 221 offer sum within a strict tolerance of `|Δ| < 0.05 €` [efb223.js:50].
- HTML documents strictly adhere to DIN A4 portrait pagination constraints with dedicated signature blocks [efb-html.js:26, efb222.js:235].

## Side Effects
- `calculateEFB223` throws an `Error` if the provided `efb221Result` lacks required sections (`abschnitt1` or `abschnitt2`) [efb223.js:60].
- Pure computation and string generation; no filesystem or network I/O.

## Verification
- Run: `npm test`
