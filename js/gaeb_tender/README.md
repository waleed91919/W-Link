# GAEB Tender Module

## Overview
The GAEB tender module manages the interactive bidding and pricing workflow for imported GAEB tender files. It controls tender draft creation, multi-version pricing iterations, hierarchy tree navigation, contractor inquiry inputs (Bieterangaben), unit price calculations with zero-price confirmation, and export validation towards Phase X84 offer files.

## Interface
- `[tender_controller.js:GaebTenderController]` Orchestrates tender UI interactions and IPC operations:
  - `openModal(importId, draftId)`: Opens tender pricing modal and mounts view partial if required.
  - `closeModal()`: Closes modal dialog and resets state manager.
  - `selectImport(importId)`: Selects GAEB import and transitions view to draft list.
  - `openDraft(draftId, importId)`: Loads and activates specific pricing draft.
  - `saveCurrentDraft()`: Persists currently active draft via IPC.
  - `cloneCurrentDraft()`: Clones active draft into a new draft version.
  - `exportX84(targetDraftId)`: Triggers pre-export validation and exports tender draft to `.X84` file via IPC.
  - `createAngebotFromDraft()`: Converts priced tender draft into a sales quote (Angebot) via IPC.
  - `selectItem(itemId)`: Selects active BoQ line item for detail view editing.
  - `onUnitPriceChange(value)`: Handles unit price input and recalculates item total.
  - `onZeroPriceConfirmed(checked)`: Updates confirmation flag for deliberate 0.00 € prices.
  - `onBiReqInput(biId, value)`: Stores bidder input for `<BiReq>` specification entries.
- `[tender_controller.js:openGaebTenderModal]` Global helper to open tender modal for given import or draft.
- `[tender_controller.js:closeGaebTenderModal]` Global helper to close tender modal.
- `[tender_state.js:GaebTenderStateManager]` Client-side state manager:
  - `init(loadResult, drafts)`: Initializes draft data, category trees, and items map.
  - `reset()`: Resets all active draft data and dirty flags.
  - `selectItem(itemId)`: Sets active item selection.
  - `getSelectedItem()`: Returns currently selected item object.
  - `updateItemPrice(itemDbId, updates)`: Updates item pricing and maintains gross/net calculations.
  - `updateBiReqAnswer(biId, value)`: Updates answer for bidder inquiry item.
  - `calculateTotals()`: Aggregates total net and gross tender prices.
- `[tender_view.js:GaebTenderView]` DOM view renderer:
  - `setViewMode(mode)`: Switches view between `'import-list'`, `'draft-list'`, and `'editor'`.
  - `renderImportList(imports)`: Renders table of available GAEB import files.
  - `renderDraftList(importInfo, drafts)`: Renders table of pricing drafts for an import.
  - `renderTree(state)`: Renders hierarchical BoQ category and item navigation tree.
  - `renderDetail(state)`: Renders item detail editor panel with prices, long texts, and `<BiReq>` inputs.
  - `renderFooter(state)`: Renders bottom bar with totals, pricing completeness stats, and action buttons.
  - `renderHeader(state)`: Renders header with tender metadata and draft version switchers.
  - `renderAll(state)`: Executes full re-render across tree, detail, header, and footer.
  - `showExportInfo(message, isError)`: Displays status banner for export operations.

## Invariants
- `[tender_controller.js:openModal]` Validates availability of required IPC functions (`listGaebImports`, `listTenderDrafts`, `createTenderDraft`, `loadTenderDraft`, `saveTenderDraft`, `cloneTenderDraft`, `validateX84Export`, `exportX84`, `createAngebotFromDraft`).
- `[tender_controller.js:exportX84]` Must execute pre-export validation (`window.api.validateX84Export`) before calling export; execution terminates if errors are present.
- `[tender_state.js:GaebTenderStateManager]` Tracks unsaved changes via `isDirty` flag and recalculates total price (`unit_price * qty`) whenever unit prices change.

## Side Effects
- `[tender_controller.js:openModal]` Fetches and mounts HTML modal template if not present, and loads imports via IPC.
- `[tender_controller.js:saveCurrentDraft]` Persists tender draft via IPC `window.api.saveTenderDraft`.
- `[tender_controller.js:cloneCurrentDraft]` Creates new draft record via IPC `window.api.cloneTenderDraft`.
- `[tender_controller.js:exportX84]` Invokes IPC `window.api.exportX84` writing the generated X84 XML file to disk.
- `[tender_controller.js:createAngebotFromDraft]` Calls IPC `window.api.createAngebotFromDraft`.
- `[tender_view.js:GaebTenderView]` Mutates modal dialog DOM elements, tree views, detail panels, and export status banners.

## Verification
- Run: `npm test`
