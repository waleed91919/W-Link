# GAEB DA XML Engine

## Overview
The GAEB module provides parsing, DOM navigation, text extraction, and hierarchy construction for German construction bill-of-quantities (GAEB DA XML phases X83, X84, X89). It accurately resolves order codes (Ordnungszahlen / OZ), handles unit prices and optional quantities without data falsification, and differentiates base, alternative, contingency, and lump-sum positions.

## Interface
- `[xml_dom_utils.js:GAEB_XMLDomUtils]` Platform-agnostic XML/DOM utilities:
  - `getDOMParser()`: Obtains DOMParser instance across browser, Electron, and Node.js (`jsdom` / `@xmldom/xmldom`).
  - `getDirectChildElements(parent, tagName)`: Returns direct child elements filtered optionally by tag.
  - `findFirstDescendant(element, tagName)`: Finds first matching descendant element regardless of namespace.
  - `extractTextLines(containerElement)`: Extracts multi-line text from paragraph or text nodes preserving newlines.
  - `cleanText(str)`: Collapses excess whitespace into single spaces and trims text.
  - `escapeXML(str)`: Encodes predefined XML entities (`&`, `<`, `>`, `"`, `'`).
- `[item_reader.js:GAEB_ItemReader]` Position content extraction:
  - `extractKurztext(itemElem, ozCode)`: Extracts short description from `TextOutlTxt`, `TextOutl`, `OutlTxt`, or `OutlineText`.
  - `extractLangtext(itemElem)`: Extracts multi-line detailed description from `DetailTxt` or `CompleteText`.
  - `extractQuantitiesAndPrices(itemElem, isHinweistext)`: Extracts quantity, unit, unit price (UP), and total price (IT) while strictly honoring `QtyTBD` and missing tender prices.
- `[item_types.js:GAEB_ItemTypes]` Position classification and add-on data:
  - `determineItemType(itemElem, itemTypeAttr, isHinweistext, einheit)`: Determines position type (`NORMAL`, `GRUND`, `WAHL`, `BEDARF_MIT_GB`, `BEDARF_OHNE_GB`, `PAUSCHALE`, `HINWEISTEXT`) and end-sum inclusion flag (`in_endsumme_enthalten`).
  - `extractBieterangaben(itemElem)`: Extracts required contractor inquiry fields (`<BiReq>` / `<BiEl>`).
  - `extractUPComponents(itemElem)`: Extracts unit price breakdown into labor (Lohn), material (Stoff), equipment (Gerät), and misc (Sonstiges).
- `[hierarchy_builder.js:GAEB_HierarchyBuilder]` BoQ structure assembly:
  - `build(doc)`: Traverses XML DOM recursively to assemble BoQ category tree (`BoQCtgy`), item list, duplicate OZ warnings, and hierarchy paths.

## Invariants
- `[item_reader.js:extractQuantitiesAndPrices]` When an item indicates `QtyTBD` (quantity reservation), `menge` must strictly remain `null`. Missing unit prices (`<UP>`) in tender solicitations (X83) must remain `null` and must never default to `0.00`.
- `[item_types.js:determineItemType]` Items without quantity, unit, and unit price default to `isHinweistext` with `in_endsumme_enthalten = 0`. Base positions (`alnSerNo === '00'` or `Base`) have `in_endsumme_enthalten = 1`, whereas alternative/optional items (`is_wahl`) and contingency items without total have `in_endsumme_enthalten = 0`.
- `[hierarchy_builder.js:build]` Detects duplicate order codes (`fullOZ`), logging warnings and preserving stable item IDs.

## Side Effects
- `[xml_dom_utils.js:getDOMParser]` Dynamically attempts Node.js `jsdom` or `@xmldom/xmldom` require calls if running in a headless non-browser environment.

## Verification
- Run: `npm test`
