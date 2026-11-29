# Models

## Overview
The `models` package serves as the client-side data access layer (DAL) and repository abstraction for core business documents and construction measurements within the W-Link ERP system. It encapsulates SQLite database interactions mediated either through custom database interfaces or the Electron IPC bridge (`window.api`). The models handle document lifecycle events including quote persistence, measurement calculations (Aufmaß), invoice creation, GoBD-compliant credit memos (Gutschriften), cancellation stornos, and payment matching.

## Interface
- [`AngebotModel`](file:///f:/server/Rechnungsprogramm_Geb_V2/models/AngebotModel.js#L4-L24): [AngebotModel.js:AngebotModel] Data access model for quotes/offers and project references.
  - `constructor(dbInterface)`: Initializes model with injected database interface or defaults to `window.api`.
  - `saveAngebot(angebot)`: Persists quote document via `this.db.saveDocument(angebot)`.
  - `getAngebote()`: Retrieves full application state snapshot and extracts the quotes collection.
  - `saveProjekt(projekt)`: Persists project data via `this.db.saveProjekt(projekt)`.
- [`AufmassModel`](file:///f:/server/Rechnungsprogramm_Geb_V2/models/AufmassModel.js#L4-L97): [AufmassModel.js:AufmassModel] Data access model for construction measurements (Aufmaß) according to REB 23.003 / VOB.
  - `constructor(dbInterface)`: Initializes model with injected database interface or defaults to `window.api`.
  - `getAufmassByPositionId(positionId)`: Fetches measurement data linked to a specific invoice item ID.
  - `saveAufmassForPosition(positionId, aufmassData)`: Saves or updates measurement data for a specific invoice position.
  - `getAufmassById(id)`: Fetches single measurement record and line items by primary ID.
  - `getAufmasseByRechnungId(rechnungId)`: Retrieves all measurement sheets linked to an invoice ID.
  - `getAufmasseByProjektId(projektId)`: Retrieves all measurement sheets linked to a project ID.
  - `saveAufmass(aufmassData)`: Persists complete measurement record with its calculation formulas.
  - `deleteAufmass(id)`: Deletes measurement record by ID.
- [`InvoiceModel`](file:///f:/server/Rechnungsprogramm_Geb_V2/models/InvoiceModel.js#L4-L112): [InvoiceModel.js:InvoiceModel] Data access model for invoices, cumulative billing, stornos, and GoBD status lifecycles.
  - `constructor(dbInterface)`: Initializes model with injected database interface or defaults to `window.api`.
  - `saveDocument(doc)`: Saves or updates invoice documents in SQLite.
  - `deleteDocument(id)`: Deletes document by ID from SQLite.
  - `storniereRechnung(updatedOriginal, stornoDoc)`: Executes GoBD cancellation of an original invoice and creates an audit-logged cancellation credit memo.
  - `buchenGutschrift(updatedOriginal, gutschriftDoc)`: Books a reduction credit note without full cancellation, setting status to `Gemindert/Teilgutgeschrieben`.
  - `markAsPaid(doc)`: Marks invoice as paid via payment matching (`MANUELL_BEZAHLT`) or status update.
  - `getFullState()`: Fetches the entire relational state snapshot from SQLite.

## Invariants
- `[AngebotModel.js:this.db]`: All operations guard against missing database handles, returning `null` on writes and `[]` on queries if `this.db` is undefined.
- `[AufmassModel.js:fallback]`: If the underlying database interface lacks dedicated Aufmaß methods (`getAufmassByPositionId`, `getAufmassById`, `getAufmasseByRechnungId`, `getAufmasseByProjektId`), the model falls back to filtering `this.db.getFullState().aufmasse`.
- `[InvoiceModel.js:markAsPaid:offener_betrag]`: Validates open balances; throws an `Error` if remaining open amount (`offener_betrag` or `brutto`) exceeds `0.009` to enforce use of the banking module for partial payments.
- `[InvoiceModel.js:storniereRechnung:atomicity]`: Prefers atomic transactional execution via `this.db.storniereRechnung`; rolls back both original document status change and credit memo generation if either fails.
- `[InvoiceModel.js:buchenGutschrift:atomicity]`: Enforces atomic transaction when `this.db.buchenGutschrift` is provided.

## Side Effects
- `[AngebotModel.js:saveAngebot]`: Persists quote records to SQLite database via `this.db.saveDocument(angebot)`.
- `[AngebotModel.js:saveProjekt]`: Persists project records via `this.db.saveProjekt(projekt)`.
- `[AufmassModel.js:saveAufmass]`: Inserts or updates measurement entities and calculation rows in SQLite.
- `[AufmassModel.js:deleteAufmass]`: Removes measurement records from SQLite.
- `[InvoiceModel.js:storniereRechnung]`: Mutates original document status, inserts cancellation credit note, creates GoBD audit entries, and returns updated state.
- `[InvoiceModel.js:buchenGutschrift]`: Mutates document status to `Gemindert/Teilgutgeschrieben`, creates credit note, and returns updated state.
- `[InvoiceModel.js:markAsPaid]`: Inserts payment matching entry or updates document status to `Bezahlt`.
- Global Registrations: Registers `window.AngebotModel`, `window.AufmassModel`, and `window.InvoiceModel` onto the global browser scope.

## Verification
- Run: `npm test`
