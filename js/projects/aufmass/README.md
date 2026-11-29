# Project Aufmaß Subsystem

## Overview
Coordinates quantity surveying, measurement sheet management, split-view line calculations, formula assistants (REB 23.003 compliant), and external GAEB/DA11 data interchange. Provides interfaces for importing and exporting GAEB X31, DA11, and tender XML documents, as well as managing measurement sheets and line item computations.

## Interface
- `calcSplitZeileFormula()`: Evaluates arithmetic formula for a split line item [`aufmass-calc.js:calcSplitZeileFormula`].
- `recalcSplitDetailTotal()`: Sums total evaluated quantities across split lines [`aufmass-calc.js:recalcSplitDetailTotal`].
- `calcAufmassZeileFormula()`: Calculates result for standard sheet measurement formula [`aufmass-calc.js:calcAufmassZeileFormula`].
- `openFormelassistentModal()`: Opens modal helper for geometric calculation formulas [`aufmass-calc.js:openFormelassistentModal`].
- `closeFormelassistentModal()`: Dismisses formula helper modal [`aufmass-calc.js:closeFormelassistentModal`].
- `onFormelVorlageChange()`: Updates input parameters when a geometric template is selected [`aufmass-calc.js:onFormelVorlageChange`].
- `onCustomFormulaInput()`: Parses custom expression input [`aufmass-calc.js:onCustomFormulaInput`].
- `parseAndBuildParameterInputs()`: Dynamically renders parameter input fields for mathematical formulas [`aufmass-calc.js:parseAndBuildParameterInputs`].
- `recalcFormelassistentLive()`: Computes live preview result in formula assistant [`aufmass-calc.js:recalcFormelassistentLive`].
- `applyFormelassistentResult()`: Transfers formula assistant result to targeted measurement field [`aufmass-calc.js:applyFormelassistentResult`].
- `exportProjektDA11()`: Exports project measurements according to DA11 / REB 23.003 format [`aufmass-export.js:exportProjektDA11`].
- `exportProjektGAEBX31()`: Exports quantity measurements into GAEB XML X31 format [`aufmass-export.js:exportProjektGAEBX31`].
- `importProjektGAEBX31()`: Imports measurement records from GAEB X31 files into draft sheets [`aufmass-export.js:importProjektGAEBX31`].
- `importProjektDA11()`: Parses and imports REB 23.003 DA11 files into draft measurement sheets [`aufmass-export.js:importProjektDA11`].
- `handleGAEBFileUpload(event)`: Handles GAEB X83 tender file upload, parses structure, and saves import [`aufmass-export.js:handleGAEBFileUpload`].
- `renderGAEBPositionsTable(importId, items)`: Renders imported GAEB items in split-view table [`aufmass-export.js:renderGAEBPositionsTable`].
- `switchAufmassSubTab(tab)`: Toggles between Aufmaß sub-tabs [`aufmass-table.js:switchAufmassSubTab`].
- `loadSplitViewPositions()`: Loads project positions for split-view measurement editing [`aufmass-table.js:loadSplitViewPositions`].
- `renderSplitPositionsTable()`: Renders position list in the split view [`aufmass-table.js:renderSplitPositionsTable`].
- `selectSplitPosition(oz)`: Focuses specific bill-of-quantities item code for detailed quantity entry [`aufmass-table.js:selectSplitPosition`].
- `addSplitAufmassZeile()`: Appends calculation row to active split measurement position [`aufmass-table.js:addSplitAufmassZeile`].
- `removeSplitAufmassZeile(id)`: Removes line from split measurement table [`aufmass-table.js:removeSplitAufmassZeile`].
- `toggleSplitZeileVorzeichen(id)`: Inverts row addition/deduction sign (+ / -) [`aufmass-table.js:toggleSplitZeileVorzeichen`].
- `renderSplitDetailZeilenTable()`: Renders rows and formulas for active position [`aufmass-table.js:renderSplitDetailZeilenTable`].
- `saveSplitDetailAufmass()`: Persists split measurement entries via IPC [`aufmass-table.js:saveSplitDetailAufmass`].
- `selectAufmassWizardTyp(typ)`: Selects measurement type in creation wizard [`aufmass-table.js:selectAufmassWizardTyp`].
- `selectAufmassWizardVariante(variante)`: Configures measurement calculation variant [`aufmass-table.js:selectAufmassWizardVariante`].
- `openAufmassWizardModal()`: Opens step-by-step measurement creation wizard [`aufmass-table.js:openAufmassWizardModal`].
- `closeAufmassWizardModal()`: Closes measurement wizard [`aufmass-table.js:closeAufmassWizardModal`].
- `wizardNextStep()`: Advances wizard forward [`aufmass-table.js:wizardNextStep`].
- `wizardPrevStep()`: Steps wizard backwards [`aufmass-table.js:wizardPrevStep`].
- `updateWizardBadges()`: Updates status indicators in wizard header [`aufmass-table.js:updateWizardBadges`].
- `finishAufmassWizard()`: Finalizes wizard setup and provisions new measurement sheet [`aufmass-table.js:finishAufmassWizard`].
- `loadProjektAufmassBlaetter()`: Retrieves measurement sheets for current project from database [`aufmass-table.js:loadProjektAufmassBlaetter`].
- `openAufmassBlattModal()`: Opens modal for editing single measurement sheet [`aufmass-table.js:openAufmassBlattModal`].
- `closeAufmassBlattModal()`: Closes measurement sheet modal [`aufmass-table.js:closeAufmassBlattModal`].
- `addAufmassBlattZeile()`: Appends calculation row to current measurement sheet [`aufmass-table.js:addAufmassBlattZeile`].
- `removeAufmassBlattZeile(id)`: Removes measurement sheet row [`aufmass-table.js:removeAufmassBlattZeile`].
- `toggleAufmassZeileVorzeichen(id)`: Inverts calculation row sign [`aufmass-table.js:toggleAufmassZeileVorzeichen`].
- `renderAufmassBlattZeilenTable()`: Renders lines in sheet modal [`aufmass-table.js:renderAufmassBlattZeilenTable`].
- `updateAufmassZeile(id, field, value)`: Updates cell value in measurement row [`aufmass-table.js:updateAufmassZeile`].
- `saveAufmassBlattData()`: Persists measurement sheet rows and recalculates sheet totals [`aufmass-table.js:saveAufmassBlattData`].
- `deleteAufmassBlattAction(id)`: Deletes measurement sheet [`aufmass-table.js:deleteAufmassBlattAction`].

## Invariants
- `[aufmass-export.js:exportProjektDA11, exportProjektGAEBX31, importProjektGAEBX31, importProjektDA11]`: Execution requires a valid active project selection (`window.currentViewProjektId`).
- `[aufmass-export.js:importProjektDA11, importProjektGAEBX31]`: Imported sheets and rows default to `DRAFT` status and must be verified before inclusion in billing.
- `[aufmass-export.js:handleGAEBFileUpload]`: Files uploaded must conform to GAEB XML specifications parsable by `GAEBEngine.parseGAEBXML`.

## Side Effects
- `[aufmass-export.js]`: Triggers Electron native file dialogs and executes disk/database I/O via `window.api.exportDA11`, `window.api.importDA11`, `window.api.exportGAEBX31`, and `window.api.importGAEBX31`.
- `[aufmass-table.js, aufmass-calc.js]`: Directly manipulates DOM modal trees and updates state variables `splitPositionsData`, `currentAufmassZeilen`, and `currentSplitZeilen`.

## Verification
- Run: `npm test`
