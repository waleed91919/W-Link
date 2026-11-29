# Editor Save & Lifecycle Operations

## Overview
Coordinates document persistence, status transitions, versioning, cancellations (`Storno`), credit notes (`Gutschrift`), and document workflow transformations (converting offers to order confirmations, delivery notes, projects, or final invoices). Persists form data through IPC handlers (`window.api` and `InvoiceModel`) while enforcing data integrity rules and audit invariants.

## Interface
- `saveAngebotEntwurf()`: Collects offer form data and saves it in editable `ENTWURF` state [`editor-save-angebot.js:saveAngebotEntwurf`].
- `registerAngebotVersand()`: Validates, freezes snapshot state, and registers dispatched offer status `VERSENDET` [`editor-save-angebot.js:registerAngebotVersand`].
- `deleteAngebot(id)`: Permanently deletes an offer document by ID [`editor-save-angebot.js:deleteAngebot`].
- `convertToAuftrag(angId)`: Converts an accepted offer into an order confirmation (`Auftragsbestätigung`) [`editor-save-angebot.js:convertToAuftrag`].
- `convertToLieferschein(angId)`: Converts an accepted offer into a customer delivery note (`Lieferschein`) [`editor-save-angebot.js:convertToLieferschein`].
- `convertToRechnung(angId)`: Populates the invoice creation modal with items and conditions from an offer or delivery note [`editor-save-angebot.js:convertToRechnung`].
- `createRechnungFromVorgaengerViaApi(angId)`: Direct server-side generation of an invoice from an offer or order predecessor [`editor-save-angebot.js:createRechnungFromVorgaengerViaApi`].
- `syncAngebotFieldToRechnung(srcId, targetId)`: Synchronizes field values between offer and invoice DOM inputs [`editor-save-angebot.js:syncAngebotFieldToRechnung`].
- `collectAngebotFormData()`: Aggregates offer modal inputs and calculations into an offer document payload [`editor-save-angebot.js:collectAngebotFormData`].
- `createNextAngebotVersion()`: Creates a new draft negotiation version based on an existing offer [`editor-save-angebot.js:createNextAngebotVersion`].
- `acceptAngebotFromModal()`: Transitions offer status to `ANGENOMMEN` and records acceptance version [`editor-save-angebot.js:acceptAngebotFromModal`].
- `rejectAngebotFromModal()`: Sets offer status to `ABGELEHNT` [`editor-save-angebot.js:rejectAngebotFromModal`].
- `createProjektFromAngebotModal()`: Provisions a new construction project derived from the accepted offer [`editor-save-angebot.js:createProjektFromAngebotModal`].
- `navigateToAngebotProjekt(projId)`: Closes the modal and navigates to the linked project detail view [`editor-save-angebot.js:navigateToAngebotProjekt`].
- `saveRechnung()`: Validates form controls, calculates § 35a labor components, runs EN 16931 checks, and saves the invoice [`editor-save-rechnung.js:saveRechnung`].
- `storniereRechnung(id)`: Executes a full GoBD cancellation invoice and updates the original document status [`editor-save-status.js:storniereRechnung`].
- `buchenGutschrift(id, betragNetto, grund)`: Issues a partial price reduction credit note without cancelling the original invoice [`editor-save-status.js:buchenGutschrift`].
- `markAsPaid(id)`: Marks an outstanding invoice as paid [`editor-save-status.js:markAsPaid`].
- `deleteRechnung(id)`: Deletes an invoice record from the database [`editor-save-status.js:deleteRechnung`].

## Invariants
- `[editor-save-angebot.js:registerAngebotVersand]`: Dispatched offers must pass `AngebotController.validateAngebot` checks before freezing into an immutable snapshot (`freeze_snapshot_json`).
- `[editor-save-angebot.js:createNextAngebotVersion]`: Version incrementation increments the counter (`v${version + 1}`) while preserving prior frozen versions in the audit trail.
- `[editor-save-rechnung.js:saveRechnung]`: Document numbers (`nr`) must be unique per document type; B2G customer types require valid EN 16931 formatting and Leitweg-ID validation.
- `[editor-save-status.js:storniereRechnung]`: Storno generates an offsetting reversal invoice linked to the original document.
- `[editor-save-status.js:buchenGutschrift]`: Credit notes cannot be issued against already cancelled invoices (`status === 'Storniert'`), and duplicate credit numbers (`GUT-${nr}`) are prohibited.

## Side Effects
- `[editor-save-angebot.js, editor-save-rechnung.js, editor-save-status.js]`: Persists documents, cancellations, or project records to SQLite database via `window.api` and `InvoiceModel`.
- Mutates global memory caches `state.angebote`, `state.rechnungen`, `state.artikel`, and `state.projekte`.
- Modifies DOM modal state, updates view tables, and displays user toasts (`showToast`).

## Verification
- Run: `npm test`
