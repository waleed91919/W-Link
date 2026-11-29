# E-Invoice Module

## Overview
The e-invoice module implements standards-compliant electronic invoice generation and validation conforming to EN 16931, XRechnung 3.0 / 2.3, and ZUGFeRD / Factur-X 1.0 (CII - Cross Industry Invoice). It encapsulates profile constants, UN/ECE Rec 20 unit mappings, Leitweg-ID checksum validation (ISO 7064 MOD 97-10), and strict compliance checks prior to invoice export.

## Interface
- `[einvoice-profiles.js:EInvoiceProfiles]` Class exposing guideline URNs and conversion utilities:
  - `GUIDELINE_XRECHNUNG_30`: Guideline URN for XRechnung 3.0.
  - `GUIDELINE_XRECHNUNG_23`: Guideline URN for XRechnung 2.3.
  - `GUIDELINE_FACTURX_EN16931`: Guideline URN for Factur-X EN16931.
  - `EXEMPTION_REASON_13B`: Legal text for § 13b UStG reverse charge exemption.
  - `UNIT_CODES`: Mapping dictionary between colloquial units and UN/ECE Rec 20 codes.
  - `mapUnitToUNECERec20(einheit)`: Resolves unit string to official UN/ECE Rec 20 code.
  - `getZUGFeRDProfileInfo(profile)`: Returns guideline profile descriptor and target XML filename.
- `[einvoice-ui.js:EInvoiceUI]` Base placeholder UI class for e-invoice display components.
- `[einvoice-validation.js:EInvoiceValidation]` Validation rules engine:
  - `computeLeitwegIdChecksum(base)`: Calculates 2-digit ISO 7064 MOD 97-10 checksum for Leitweg-ID prefix.
  - `validateLeitwegId(leitwegId)`: Validates format and checksum of German public administration routing ID.
  - `validateForEN16931(invoice, customer, seller)`: Verifies semantic invoice data against EN 16931 business rules (BR-CO-10, BR-CO-14/15, BG-23).
  - `assertExportfaehigerBeleg(invoice)`: Verifies document is finalized, saved, and locked before export.
- `[einvoice-viewer.js:EInvoiceViewer]` XML document builder and calculation engine:
  - `round2(value)`: Rounds float to 2 decimal places with epsilon protection.
  - `toDate102(dateStr)`: Formats date string to UN/CEFACT format 102 (`YYYYMMDD`).
  - `parseAddressString(rawAdresse)`: Parses raw multi-line address text into street, zip, and city.
  - `resolveAddress(source)`: Normalizes structured or multi-line address from party record.
  - `getSellerTaxRegistrations(seller)`: Extracts VAT and tax number registrations for seller.
  - `getBuyerVatId(customer)`: Retrieves buyer VAT ID.
  - `resolvePositionCategory(invoice, pos)`: Resolves tax category and exempt reason for invoice line item.
  - `computeTotals(invoice)`: Aggregates taxable basis, tax totals, allowances, and grand totals.
  - `resolveItemName(pos, fallbackIdx, extraArticles)`: Resolves descriptive name for line item (BT-153).
  - `generateXRechnungXML(invoice, customer, seller, options)`: Builds complete XRechnung XML string.
  - `buildPostalAddressXML(addr)`: Serializes BG-5/BG-8 postal trade address XML fragment.
  - `buildElectronicAddressXML(email)`: Serializes electronic communication address XML fragment.
  - `buildCII(invoice, customer, seller, guidelineId)`: Serializes complete UN/CEFACT CII XML document.
  - `generateZUGFeRDXML(invoice, customer, seller, options)`: Generates ZUGFeRD / Factur-X XML string.
  - `escapeXML(str)`: Escapes special XML characters (`&`, `<`, `>`, `"`, `'`).

## Invariants
- `[einvoice-validation.js:assertExportfaehigerBeleg]` Blocks e-invoice export if `invoice.id` is missing or `<= 0`, or if invoice is neither locked (`isLocked === true`) nor has status in `['Festgeschrieben', 'Bezahlt', 'Überfällig', 'Ausstehend']`.
- `[einvoice-validation.js:validateLeitwegId]` Leitweg-ID must match format `Grobadressierung[-Feinadressierung]-Prüfziffer` and satisfy ISO 7064 MOD 97-10 checksum verification.
- `[einvoice-validation.js:validateForEN16931]` Invoices must contain invoice number, date, line items with non-zero quantities and valid unit prices, matching net/tax/gross totals, and verified seller/buyer postal and tax identities.

## Side Effects
- `[einvoice-profiles.js:mapUnitToUNECERec20]` Emits console warnings when encountering unrecognized units that fallback to default codes.
- `[einvoice-viewer.js:generateXRechnungXML]` and `[einvoice-viewer.js:generateZUGFeRDXML]` Generate serialized XML string payloads for export and document attachment.

## Verification
- Run: `npm test`
