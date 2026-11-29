# Musterbriefe Module

## Overview
The Musterbriefe module provides standardized correspondence templates for German construction law (VOB/B and BGB). It supplies 18 legal notice templates (e.g. Behinderungsanzeige, Bedenkenanmeldung, Verzugsanmahnung, Mängelrüge, EFB-Anschreiben) with placeholder interpolation for customer, project, and deadline data, alongside clipboard copying and online reference links.

## Interface
- `[musterbriefe-data.js:MUSTERBRIEFE_DATA]` Static data array of 18 template records with `id`, `titel`, `paragraph`, `fristhinweis`, `url`, and `vorlage_text`.
- `[musterbriefe-ui.js:fillPlaceholders]` Replaces template variables (`{datum}`, `{frist}`, `{betrag}`, `{kunde}`, `{projekt}`) with current date and active state context.
- `[musterbriefe-ui.js:renderMusterbriefe]` Renders the main Musterbriefe view container, search bar, item list, and detail editor panel.
- `[musterbriefe-ui.js:filterMusterbriefe]` Filters the template list by title, keyword, or legal paragraph.
- `[musterbriefe-ui.js:selectMusterbrief]` Displays selected template with customer/project dropdown pickers and editable text area.
- `[musterbriefe-ui.js:updateMusterbriefPreview]` Re-populates the preview textarea when customer or project dropdown values change.
- `[musterbriefe-ui.js:copyMusterbrief]` Copies current preview text to system clipboard and displays a confirmation toast.

## Invariants
- `[musterbriefe-data.js:MUSTERBRIEFE_DATA]` Standardized templates are fixed and read-only; user modifications are made in the interactive preview textarea without altering base definitions.
- `[musterbriefe-ui.js:fillPlaceholders]` Guarantees safe fallbacks (e.g. `[Kundenname einfügen]`) if referenced customer or project is unselected or missing from state.

## Side Effects
- `[musterbriefe-ui.js:renderMusterbriefe]` Replaces inner HTML of `#view-musterbriefe` DOM element.
- `[musterbriefe-ui.js:copyMusterbrief]` Writes text to system clipboard via `document.execCommand('copy')` and triggers toast notification.

## Verification
- Run: `npm test`
