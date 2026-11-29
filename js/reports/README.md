# Reports Module

## Overview
The reports module provides business intelligence, revenue analytics, tax reporting (Steuerbericht), and data export functions. It computes sales volumes, profit margins, tax buckets (19%, 7%, 0%, § 13b UStG reverse charge), top customer rankings, top-selling articles, and outputs reports via print, PDF, and CSV formats.

## Interface
- `[report-calc.js:getBezahlteUndStornierteRechnungen]` Filters and resolves paid invoices and cancellation pairs.
- `[report-calc.js:calculateReportMetrics]` Aggregates financial KPIs (gross, net, tax, open receivables, profit margin).
- `[report-calc.js:calculateSteuerberichtData]` Computes tax report breakdowns separated by tax rate buckets and reverse charge.
- `[report-export.js:openSteuerberichtModal]` Generates report content and displays the tax report preview modal.
- `[report-export.js:closeSteuerberichtModal]` Closes tax report modal dialog.
- `[report-export.js:generateSteuerberichtHtml]` Renders printable HTML layout for tax reporting.
- `[report-export.js:printTaxReport]` Prepares and triggers print dialog for the tax report.
- `[report-export.js:executeReportPrint]` Triggers system print interface for current reports view.
- `[report-export.js:exportSteuerberichtPDF]` Exports tax report as PDF document via Electron printToPDF IPC.
- `[report-export.js:exportSteuerberichtCSV]` Generates tax report CSV file and triggers client download.
- `[report-filter.js:initBerichte]` Initializes event listeners and default filter states for reporting view.
- `[report-filter.js:toggleReportFilterDropdown]` Toggles dropdown visibility for time range selection.
- `[report-filter.js:selectReportFilter]` Updates selected time range filter and triggers view refresh.
- `[report-filter.js:handleReportTimeFilterChange]` Handles start and end date input changes for custom date ranges.
- `[report-filter.js:getFilteredRechnungen]` Filters invoices according to selected time range and active criteria.
- `[report-filter.js:getReportPeriodText]` Returns formatted string describing current report period.
- `[report-ui.js:renderReportMetrics]` Renders KPI cards (revenue, net profit, open receivables, taxes) into DOM.
- `[report-ui.js:renderTopSellers]` Renders ranked list of top-selling products and service items into DOM.
- `[report-ui.js:renderTopCustomers]` Renders ranked list of highest-revenue customers into DOM.
- `[report-ui.js:renderBerichte]` Main orchestrator rendering metrics, tables, and trend charts.
- `[report-ui.js:renderTrendChart]` Renders sales trend bar chart onto HTML `<canvas>` element.

## Invariants
- `[report-calc.js:calculateReportMetrics]` Revenue calculation counts strictly paid invoices and valid non-countered cancellation records.
- `[report-filter.js:getFilteredRechnungen]` Invoice filtering accepts strictly valid date periods (`all`, `year`, `quarter`, `month`, `custom`).
- `[report-calc.js:calculateSteuerberichtData]` § 13b UStG reverse charge transactions must be segregated from standard VAT buckets and tracked in a zero-tax liability bucket.

## Side Effects
- `[report-ui.js:renderBerichte]` Updates report summary widgets, top seller/customer lists, and canvas charts in DOM.
- `[report-export.js:executeReportPrint]` Triggers browser print dialog via `window.print()`.
- `[report-export.js:exportSteuerberichtCSV]` Generates CSV blob and triggers browser file download.
- `[report-export.js:exportSteuerberichtPDF]` Dispatches IPC call to Electron PDF export service or invokes browser print fallback.

## Verification
- Run: `npm test`
