# Settings Document Templates Subsystem

## Overview
Provides HTML document rendering, formatting helpers, and print layout composition for invoices, offers, delivery notes, and order confirmations. Implements German business letter layout standards (DIN 5008 address window, 3-column company footer, EPC-QR payment codes, § 13b UStG reverse-charge declarations, and § 35a EStG labor notices).

## Interface
- `formatGermanDate(d)`: Formats dates into localized German `DD.MM.YYYY` strings [`template-editor.js:formatGermanDate`].
- `formatIban(iban)`: Groups IBAN characters into readable blocks of 4 [`template-editor.js:formatIban`].
- `getAngebotKonditionenText(rech, faelligStr, customKonditionen)`: Resolves contractual terms based on contract basis (VOB/B, BGB-Verbraucherbau, BGB-Werkvertrag) [`template-email.js:getAngebotKonditionenText`].
- `buildInvoiceDocumentHtml(rech, kunde, isAngebot)`: Generates complete DIN 5008 compliant HTML document for print, preview, and PDF/A-3 export [`template-preview.js:buildInvoiceDocumentHtml`].
- `buildDocumentHeader(context)`: Helper for assembling header and recipient address blocks [`template-print.js:buildDocumentHeader`].
- `buildDocumentFooter(context)`: Helper for assembling 3-column company, banking, and legal footer [`template-print.js:buildDocumentFooter`].

## Invariants
- `[template-editor.js:formatGermanDate]`: Returns empty string if date is falsy; guarantees two-digit padding for day and month.
- `[template-email.js:getAngebotKonditionenText]`: Defaults terms to statutory provisions (§ 16 VOB/B, § 650m BGB, or § 632a BGB) if no custom terms are configured.
- `[template-preview.js:buildInvoiceDocumentHtml]`: Document items enforce CSS page-break avoidance (`page-break-inside: avoid; break-inside: avoid`) for reliable multi-page PDF generation.

## Side Effects
- `[template-preview.js:buildInvoiceDocumentHtml]`: Constructs HTML string markup including SVG/Base64 payment QR codes. Pure string generation with no database or network side effects.

## Verification
- Run: `npm test`
