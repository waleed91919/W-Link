# Scripts

## Overview
The `scripts` directory provides build automation, code generation, modularization utilities, architectural diagramming, and verification pipelines for the W-Link ERP platform. Notable components include the local browser bridge server (enabling desktop Electron features and companion PWA testing inside standard web browsers), modal extraction and synchronisation tools, DOM audit checkers, and end-to-end integration test runners.

## Interface
- [`browser_bridge_server.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/browser_bridge_server.js): [browser_bridge_server.js:server] Local HTTP development server and IPC web bridge.
  - `module.exports = server`: Exported `http.Server` instance listening on configured `HOST` (default `127.0.0.1`) and `PORT` (default `3000`).
  - `[browser_bridge_server.js:generateClientBridgeScript]`: Compiles dynamic `/browser-bridge.js` polyfill script exposing `window.api` for web browsers.
  - `[browser_bridge_server.js:fakeIpcMain]`: IPC router intercepting `ipcMain.handle` calls and delegating to registered backend handlers over HTTP POST `/api/ipc`.
- [`analyze_modals.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/analyze_modals.js): [analyze_modals.js:main] CLI utility parsing `code.html` to discover and index modal candidate elements.
- [`audit_dom_check.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/audit_dom_check.js): [audit_dom_check.js:scanDir] Audits DOM element ID references across JavaScript files against IDs in `code.html` and `views/modals/*.html`.
- [`audit_ipc_check.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/audit_ipc_check.js): [audit_ipc_check.js:main] Cross-checks IPC invocation channels in `preload.js` against registered IPC handlers in `main.js` and `main/*.js`.
- [`check_modal_references.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/check_modal_references.js): [check_modal_references.js:main] Verifies modal ID usage across `js/`, `views/`, and `controllers/`.
- [`check_top_level_listeners.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/check_top_level_listeners.js): [check_top_level_listeners.js:main] Checks source files for unintended top-level DOM event listeners.
- [`check_views_modals.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/check_views_modals.js): [check_views_modals.js:main] Scans view modules for inline modal ID patterns.
- [`create_additional_modals.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/create_additional_modals.js): [create_additional_modals.js:main] Generates missing HTML modal partial templates in `views/modals/`.
- [`create_domain_bundles.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/create_domain_bundles.js): [create_domain_bundles.js:bundles] Combines individual modal files into domain bundles (`banking-modals.html`, `aufmass-modals.html`, `stammdaten-modals.html`, `email-modals.html`, `system-modals.html`).
- [`demo-proof-test-bau-01.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/demo-proof-test-bau-01.js): [demo-proof-test-bau-01.js:main] End-to-end verification script testing construction quotation and order confirmation flows against an isolated temporary SQLite database.
- [`extract_modals.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/extract_modals.js): [extract_modals.js:main] Automated extractor decomposing inline modals in `code.html` into modular `views/modals/` files.
- [`find_all_modals.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/find_all_modals.js): [find_all_modals.js:main] CLI utility finding and categorizing all modal definitions.
- [`fix_code_html.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/fix_code_html.js): [fix_code_html.js:main] Maintenance utility ensuring proper closing markup in `code.html`.
- [`generate_and_test.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/generate_and_test.js): [generate_and_test.js:main] Pipeline generating and validating test invoices (XRechnung B2G, ZUGFeRD B2B, B2C, DATEV exports).
- [`generate_architecture_diagram.py`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/generate_architecture_diagram.py): [generate_architecture_diagram.py:generate_svg_architecture_diagram] Python script rendering the 360-degree SVG architecture diagram and HTML viewer.
- [`map_modals.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/map_modals.js): [map_modals.js:main] Maps extracted modal HTML partial files to their respective DOM IDs and line boundaries.
- [`modularize_code_html.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/modularize_code_html.js): [modularize_code_html.js:main] Refactoring script replacing inline modals in `code.html` with modular loader includes.
- [`run_full_system_test.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/run_full_system_test.js): [run_full_system_test.js:main] Full-stack test runner executing end-to-end checks across ERP Modules 1-8.
- [`sync_modals.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/sync_modals.js): [sync_modals.js:autoInit] Compiles HTML files in `views/modals/` into the static template cache in `js/modal-loader.js`.
- [`sync_views.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/sync_views.js): [sync_views.js:escapeForTemplate] Compiles HTML files in `views/partials/` into template strings in `js/view-loader.js`.
- [`test_browser_integration.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/test_browser_integration.js): [test_browser_integration.js:runTests] Integration test sending HTTP requests to `browser_bridge_server.js` endpoints.
- [`test_renderer_ui.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/test_renderer_ui.js): [test_renderer_ui.js:testRendererUI] UI automation script testing Electron UI flows, modal interactions, and GAEB export actions.
- [`validate_modal_slices.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/validate_modal_slices.js): [validate_modal_slices.js:main] JSDOM-based validation tool ensuring extracted modal slices retain valid HTML structures.
- [`verify_modular_dom.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/scripts/verify_modular_dom.js): [verify_modular_dom.js:main] Verifies ID parity between monolithic and modularized DOM configurations.

## Invariants
- `[browser_bridge_server.js:filePath.startsWith(ROOT_DIR)]`: Path resolution is strictly constrained to prevent directory traversal outside `ROOT_DIR`.
- `[sync_modals.js:templates]`: Excludes composite bundle files (`*-modals.html`) to prevent redundant double-registration of templates.
- `[sync_views.js:escapeForTemplate]`: Enforces uniform CRLF line endings and escapes template literal backticks and variable expressions (`\${`).
- `[fix_code_html.js:target]`: Requires the anchor element `#view-sokabau` to be present prior to mutating `code.html`.
- `[test_renderer_ui.js:finally]`: Always terminates spawned Electron processes and restores original dialog hooks upon test completion or error.

## Side Effects
- `[browser_bridge_server.js:server.listen]`: Binds HTTP server to network socket on specified host and port.
- `[create_additional_modals.js:fs.writeFileSync]`: Writes modal HTML files into `views/modals/`.
- `[create_domain_bundles.js:fs.writeFileSync]`: Writes 7 aggregated bundle files into `views/modals/`.
- `[extract_modals.js:fs.writeFileSync]`: Creates extracted modal partial files in `views/modals/`.
- `[fix_code_html.js:fs.writeFileSync]`: Rewrites `code.html`.
- `[generate_architecture_diagram.py:open]`: Writes `Architektur/system_architektur_360.svg`, `output/system_architektur_360.svg`, and `output/system_architektur_view.html`.
- `[modularize_code_html.js:fs.writeFileSync]`: Overwrites `code.html` and creates `code.html.bak`.
- `[sync_modals.js:fs.writeFileSync]`: Updates `js/modal-loader.js`.
- `[sync_views.js:fs.writeFileSync]`: Updates `js/view-loader.js`.
- `[demo-proof-test-bau-01.js:process.env.RECHNUNGSPROGRAMM_DB_PATH]`: Creates and populates temporary SQLite test database files on disk.
- `[generate_and_test.js:fs.mkdirSync]`: Generates test files and directories under `tests/test_results/` and `output/invoices/`.
- `[test_renderer_ui.js:spawn]`: Launches an external Electron application process.

## Verification
- Run: `npm test`
