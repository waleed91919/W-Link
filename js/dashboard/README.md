# Dashboard Module

## Overview
The dashboard module provides central management of application metrics, KPI computation (revenue, outstanding balances, overdue items), document tables with filtering and pagination, bulk administrative actions, quote lifecycle transitions, and electronic invoice export triggers (XRechnung and ZUGFeRD).

## Interface
- `[dashboard-actions.js:extendPaymentDeadline]` Opens payment deadline extension modal for an invoice.
- `[dashboard-actions.js:closeExtendModal]` Closes payment deadline extension modal.
- `[dashboard-actions.js:confirmExtendDeadline]` Commits extended due date to document status via IPC.
- `[dashboard-actions.js:bulkAction]` Executes bulk operations (delete, status change, email dispatch, payment recording) across selected documents.
- `[dashboard-actions.js:neueVersionFromDashboard]` Creates a new version of an existing quote (Angebot).
- `[dashboard-actions.js:angebotAnnehmenFromDashboard]` Marks quote as accepted and updates document record via IPC.
- `[dashboard-actions.js:projektAnlegenFromDashboard]` Converts accepted quote into a project record via IPC.
- `[dashboard-actions.js:downloadXRechnungXML]` Generates or exports compliant XRechnung XML and initiates download.
- `[dashboard-actions.js:downloadZugferdPdf]` Exports hybrid ZUGFeRD PDF/A document via IPC or local PDF generator.
- `[dashboard-charts.js:renderUmsatzChart]` Stub/placeholder for revenue chart rendering.
- `[dashboard-charts.js:renderCashflowChart]` Stub/placeholder for cashflow chart rendering.
- `[dashboard-kpi.js:isRechnungBezahltOderStorniert]` Helper determining whether invoice is paid or countered by a paid cancellation invoice.
- `[dashboard-kpi.js:renderDashboard]` Computes revenue, outstanding, and overdue KPIs and renders recent invoices table.
- `[dashboard-table.js:getStatusBadge]` Generates HTML markup for status badges (Bezahlt, Ausstehend, Überfällig, etc.).
- `[dashboard-table.js:renderRechnungen]` Filters, paginates, and renders invoice table rows.
- `[dashboard-table.js:filterRechnungenData]` Filters document records by search query and status tab.
- `[dashboard-table.js:paginateRechnungen]` Slices dataset according to current page and page size.
- `[dashboard-table.js:createRechnungRow]` Generates HTML table row for a single invoice.
- `[dashboard-table.js:changeRechnungPage]` Updates active pagination page and re-renders table.
- `[dashboard-table.js:renderRechnungPagination]` Generates pagination controls and page indicator buttons in DOM.
- `[dashboard-table.js:filterRechnungen]` Sets active status filter and resets pagination to page 1.
- `[dashboard-table.js:handleGlobalSearch]` Updates search filter and refreshes invoice table view.
- `[dashboard-table.js:toggleAllSelections]` Toggles selection checkbox across all currently rendered invoices.
- `[dashboard-table.js:handleSelectionChange]` Synchronizes master checkbox state based on individual row selections.
- `[dashboard-table.js:getAngebotStatusBadge]` Generates HTML markup for quote status badges.
- `[dashboard-table.js:renderAngebote]` Renders table of open and accepted quotes into DOM.

## Invariants
- `[dashboard-actions.js:confirmExtendDeadline]` Requires a valid non-empty date value and an existing invoice in state.
- `[dashboard-actions.js:neueVersionFromDashboard]` Target quote must exist in application state and not be in a cancelled state.
- `[dashboard-table.js:paginateRechnungen]` Page number parameter is bounded within valid range `1` to `totalPages`.

## Side Effects
- `[dashboard-actions.js:confirmExtendDeadline]` Calls IPC `window.api.updateDocumentStatus` and refreshes full state.
- `[dashboard-actions.js:bulkAction]` Calls IPC `window.api.deleteDocument`, `window.api.updateDocumentStatus`, or `window.api.sendBelegEmail`, altering persistent document records.
- `[dashboard-actions.js:neueVersionFromDashboard]` Dispatches IPC `window.api.saveDocument` and updates global state.
- `[dashboard-actions.js:angebotAnnehmenFromDashboard]` Dispatches IPC `window.api.saveDocument`.
- `[dashboard-actions.js:projektAnlegenFromDashboard]` Dispatches IPC `window.api.saveProjekt` and reloads state.
- `[dashboard-actions.js:downloadXRechnungXML]` Calls IPC `window.api.exportXRechnungXml` and triggers browser file download.
- `[dashboard-actions.js:downloadZugferdPdf]` Calls IPC `window.api.exportZugferdPdf` and triggers browser file download.
- `[dashboard-kpi.js:renderDashboard]` Modifies KPI summary elements and recent invoice table rows in the DOM.
- `[dashboard-table.js:renderRechnungen]` Modifies table body, counter badges, and pagination controls in the DOM.

## Verification
- Run: `npm test`
