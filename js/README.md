# JavaScript Application Layer

## Overview
The JavaScript application layer (`js/`) serves as the client-side core of W-Link ERP. It coordinates state initialization, navigation routing, dynamic view and modal injection, UI event dispatching, customer and product master data, financial rounding standards (SSoT `Money`), GoBD immutable hash chaining, export/import engines (DATEV EXTF, REB DA11, GAEB DA XML X31/X83/X84/X89, E-Invoice / XRechnung / ZUGFeRD), and provides backward-compatibility facade layers connecting modular subsystems to global browser execution.

## Interface
- Subdirectory Modules:
  - [Banking](./banking/README.md): Bank account management, CAMT.053/MT940 statement import, OPOS reconciliation, and SEPA direct debit batch runs.
  - [Dashboard](./dashboard/README.md): Revenue/overdue KPIs, recent invoice listings, pagination, quote versions, and bulk document actions.
  - [Editor](./editor/README.md): Invoice and quote document editing, item calculation, discount handling, and VOB safety retentions.
  - [E-Invoice](./einvoice/README.md): Semantic validation and serialization for EN 16931, XRechnung 3.0, and Factur-X / ZUGFeRD.
  - [GAEB](./gaeb/README.md): Construction bill-of-quantities parser, DOM extraction, and hierarchy building.
  - [GAEB Tender](./gaeb_tender/README.md): Interactive tender pricing controller, draft state management, and itemized calculations.
  - [GAEB X84](./gaeb_x84/README.md): Standards-compliant Phase 84 offer export serializer and pre-export validator.
  - [Musterbriefe](./musterbriefe/README.md): Standardized VOB/BGB construction legal correspondence templates and placeholder filler.
  - [Projects](./projects/README.md): Project management, site diaries (Bautagebuch), construction defect tracking, and quantity takeoff (Aufmaß).
  - [Reports](./reports/README.md): Business intelligence analytics, tax reporting, CSV/PDF exporting, and revenue chart visualization.
  - [Settings](./settings/README.md): Company profile, email SMTP configuration, dunning parameters, print layout design, and database backup.
- Direct File Symbols:
  - `[artikel.js:renderArtikel]`: Renders article master catalog table with search filtering.
  - `[artikel.js:renderArtikelBilderPreview]`: Renders uploaded image thumbnails in article modal.
  - `[artikel.js:removeArtikelBild]`: Removes image from article draft by index.
  - `[artikel.js:handleArtikelBildUpload]`: Handles image selection and converts images to data URLs.
  - `[artikel.js:openArtikelModal]`: Opens article editor modal dialog.
  - `[artikel.js:closeArtikelModal]`: Closes article editor modal dialog.
  - `[artikel.js:exportArtikelCsv]`: Exports article catalog to CSV file and initiates download.
  - `[artikel.js:importArtikelCsv]`: Imports article rows from user-uploaded CSV file.
  - `[banking.js:bankingState]`: Global state store for banking accounts, transactions, filters, and SEPA runs.
  - `[berichte.js]`: Facade module aggregating reporting calculations, filters, UI, and export handlers.
  - `[da11.js:DA11Service]`: Service class for REB-VB 23.003 / DA11 fixed-width (80-char) quantity takeoff export and import.
  - `[dashboard.js]`: Facade module aggregating dashboard KPI, charts, table, and action logic.
  - `[datev.js:DATEVExporter]`: Generates DATEV EXTF 700 format export files with tax account mappings (SKR03/04).
  - `[datev.js:exportDATEV]`: Triggers browser download of generated DATEV EXTF CSV file.
  - `[editor.js:isSavingRechnung]`: Concurrency guard preventing duplicate invoice saves.
  - `[editor.js:EMAIL_STANDARD_TEXTE]`: Template strings for standard invoice, quote, reminder, and notice emails.
  - `[einstellungen.js]`: Facade module exporting settings forms, backups, templates, print layout, and SMTP handlers.
  - `[einvoice.js:EInvoiceEngine]`: Facade class delegating e-invoice profiles, validation, and XML rendering.
  - `[gaeb-x31.js:GaebX31Service]`: Generates and parses GAEB DA XML 3.3 Phase X31 quantity determination files.
  - `[gaeb.js:GAEBEngine]`: Facade class routing GAEB DA XML operations to underlying parsing modules.
  - `[gobd.js:GoBDAuditEngine]`: Revisionssicherheit engine calculating immutable SHA-256 document content hashes and audit log entries.
  - `[init.js:init]`: Bootstrapping function loading SQLite state via IPC, running due invoice checks, and navigating to dashboard.
  - `[kunden.js:renderKunden]`: Renders customer address book table with search filter.
  - `[kunden.js:toggleKundeTypeFields]`: Toggles B2B, B2C, and B2G input fields (Leitweg-ID, Peppol-ID, § 13b flags).
  - `[kunden.js:openKundeModal]`: Opens customer creation and editing modal.
  - `[kunden.js:closeKundeModal]`: Closes customer modal dialog.
  - `[kunden.js:setKundeLeitwegFehler]`: Displays validation error on Leitweg-ID input.
  - `[kunden.js:clearKundeLeitwegFehler]`: Clears validation error on Leitweg-ID input.
  - `[kunden.js:saveKunde]`: Validates and commits customer master record via IPC.
  - `[kunden.js:exportKundenCsv]`: Exports customer directory to CSV file and triggers download.
  - `[kunden.js:importKundenCsv]`: Imports customer records from user-selected CSV file.
  - `[kunden.js:toggleQuickPaste]`: Toggles quick multi-line address paste box.
  - `[kunden.js:processQuickPaste]`: Parses unstructured address text into structured form fields.
  - `[modal-loader.js:ModalLoader]`: Central loader mounting and managing all application HTML modal dialogs.
  - `[money.js:Money]`: Single source of truth for commercial 2-decimal rounding with `Number.EPSILON` precision.
  - `[navigation.js:switchView]`: View router switching active application screen and updating navbar active states.
  - `[navigation.js:viewConfig]`: Configuration registry defining page titles, subtitles, and render callbacks.
  - `[navigation.js:applyFocusMode]`: Toggles visibility of experimental views based on user configuration.
  - `[notifications.js:toggleNotifications]`: Toggles notification dropdown panel.
  - `[notifications.js:renderNotifications]`: Checks overdue invoices and low inventory items, populating notification list.
  - `[notifications.js:initNotificationCheck]`: Sets up recurring background interval checking for alerts.
  - `[projekte.js]`: Facade module aggregating project calculations, diary, defect tracking, and aufmass.
  - `[state.js:state]`: Central in-memory reactive state object mirroring database collections.
  - `[utils.js:formatCurrency]`: Formats numeric amounts to German Euro currency strings (`Intl.NumberFormat`).
  - `[utils.js:sanitize]`: Sanitizes string for basic HTML XSS protection.
  - `[utils.js:escapeHtml]`: Replaces HTML entity characters.
  - `[utils.js:formatDateISO]`: Converts localized date strings to ISO date (`YYYY-MM-DD`).
  - `[utils.js:formatDateDE]`: Formats date object or ISO string to German format (`DD.MM.YYYY`).
  - `[utils.js:getGermanHolidays]`: Calculates German statutory public holidays including Easter-dependent days.
  - `[utils.js:isArbeitstag]`: Evaluates whether a given date is a German working business day.
  - `[utils.js:showToast]`: Renders transient toast alert message banner.
  - `[utils.js:safeConfirm]`: Displays accessible promise-based confirmation modal.
  - `[utils.js:safeAlert]`: Displays accessible promise-based informational alert modal.
  - `[view-loader.js]`: Self-initializing loader that injects pre-compiled HTML view templates into placeholder containers.

## Invariants
- `[money.js:Money]` All financial arithmetic must pass through `Money` methods (`round2`, `percent`, `taxFor`, `sum2`, `toDatev`) to avoid binary floating-point inaccuracies.
- `[gobd.js:GoBDAuditEngine:validateImmutability]` Documents marked `isLocked` or having status `'Festgeschrieben'` or `'Bezahlt'` cannot be edited directly; alterations require cancellation or credit notes.
- `[kunden.js:saveKunde]` Mandatory customer fields (`name`, `adresse`, `plz`, `ort`) must be present; for B2G customers, `leitweg_id` is mandatory and must pass checksum validation.
- `[da11.js:DA11Service:pad]` Output lines must strictly maintain 80-character fixed-width records terminated by CRLF.

## Side Effects
- `[init.js:init]` Queries IPC `window.api.getFullState`, updating global `state`, mutating document statuses, and triggering background overdue checks.
- `[navigation.js:switchView]` Modifies view container CSS display classes and executes view render routines.
- `[modal-loader.js:ModalLoader]` Directly mutates `document.body` injecting modal templates on startup.
- `[view-loader.js]` Replaces view placeholder elements in `document` with complete HTML templates.
- `[kunden.js:saveKunde]` Dispatches IPC `window.api.saveKunde`, updating database and customer list DOM.
- `[datev.js:exportDATEV]` and `[artikel.js:exportArtikelCsv]` Create client-side file blobs and trigger browser downloads.

## Verification
- Run: `npm test`
