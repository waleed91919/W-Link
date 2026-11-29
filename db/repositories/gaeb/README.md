# GAEB X83 Repository

## Overview
Provides persistence, reconstruction, validation, and document linking operations for GAEB DA XML X83 tender files, category hierarchies (BoQCtgy), tender items, bidder requirements (BiReq), unit-price breakdowns, and quote conversions.

## Interface
- `[gaeb_utils.js:calculateFileHash]` - Computes 64-character hex SHA-256 hash of string or buffer content.
- `[gaeb_utils.js:detectGaebVersion]` - Determines GAEB XML standard version ('3.2' vs '3.3') from XML declarations.
- `[gaeb_persistence.js:saveX83Import]` - Transactionally saves parsed GAEB X83 tender data into `gaeb_imports`, `gaeb_categories`, `gaeb_items`, `gaeb_item_bireq`, and `gaeb_item_up_components` with deduplication and re-import guards.
- `[gaeb_loader.js:loadX83Import]` - Loads and reconstructs hierarchical GAEB BoQCtgy category tree and item list from database.
- `[gaeb_loader.js:listX83Imports]` - Lists all stored GAEB tender imports with statistics on item counts and links.
- `[gaeb_loader.js:getImportOriginalBuffer]` - Returns the raw binary BLOB buffer of an imported GAEB file.
- `[gaeb_linking.js:linkImportToAngebot]` - Associates an imported GAEB tender with an offer document in `dokumente`.
- `[gaeb_linking.js:getLinkedAngebote]` - Retrieves all offer documents linked to a specified GAEB import.
- `[gaeb_linking.js:isImportLinked]` - Checks if a GAEB import is referenced by any offer.
- `[gaeb_linking.js:deleteX83Import]` - Deletes GAEB tender import if not referenced by any offer or document positions.
- `[gaeb_linking.js:createAngebotFromDraft]` - Generates an offer document and positions in `positionen` from a GAEB draft, transferring unit prices and EKT cost splits.

## Invariants
- `[gaeb_persistence.js:saveX83Import]` - Overwrite or re-import is rejected if items or import are linked to active offers (`isImportLinked` or `linked_position_id IS NOT NULL`).
- `[gaeb_persistence.js:saveX83Import]` - Consistency check: if both `rawBytes` and `rawXml` are provided, their UTF-8 content must match.
- `[gaeb_linking.js:linkImportToAngebot]` - Document in `dokumente` must exist and have `type === 'angebot'`.
- `[gaeb_linking.js:deleteX83Import]` - Deletion fails if import has linked offers in `gaeb_import_angebote` or linked positions in `gaeb_items`.
- `[gaeb_linking.js:createAngebotFromDraft]` - Second run preserves idempotency by skipping items where `linked_position_id` is already assigned.

## Side Effects
- `[gaeb_persistence.js:saveX83Import]` - Inserts or deletes rows across `gaeb_imports`, `gaeb_categories`, `gaeb_items`, `gaeb_item_bireq`, and `gaeb_item_up_components`.
- `[gaeb_linking.js:linkImportToAngebot]` - Inserts record into `gaeb_import_angebote`.
- `[gaeb_linking.js:deleteX83Import]` - Deletes records from `gaeb_imports` (cascading to child tables).
- `[gaeb_linking.js:createAngebotFromDraft]` - Inserts records into `dokumente`, `positionen`, `gaeb_import_angebote`, and updates `gaeb_items.linked_position_id`.

## Verification
- Run: `npm test`
