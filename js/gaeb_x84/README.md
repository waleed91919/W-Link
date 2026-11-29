# GAEB X84 Export Module

## Overview
The GAEB X84 module executes pure, standards-compliant export of priced tender drafts to GAEB DA XML Phase 84 (Angebotsabgabe). Conforming strictly to official schemas for GAEB 3.2 and 3.3, it performs rigorous pre-validation, constructs category totals factoring item inclusion rules, and serializes XML with entity escaping.

## Interface
- `[index.js:exportTenderDraftToX84]` Orchestrates full X84 export pipeline (validate, map, serialize) returning XML string and metadata stats.
- `[gaeb_x84_validator.js:validateDraftForExport]` Validates draft completeness, GAEB version compatibility (3.2 / 3.3 only), pricing coverage, zero-price confirmations, and required `<BiReq>` bidder inquiries.
- `[gaeb_x84_mapper.js:mapDraftToX84Model]` Prepares export data model, maps project metadata, formats bidder addresses, and computes cent-exact category and BoQ totals (`in_total = 1`).
- `[gaeb_x84_mapper.js:sanitizeXmlId]` Sanitizes arbitrary identifiers to valid W3C XML `xs:ID` (NCName) tokens.
- `[gaeb_x84_mapper.js:getBidderAddress]` Resolves bidder company address details without performing direct database queries.
- `[gaeb_x84_mapper.js:extractOriginalXmlMetadata]` Extracts original tender metadata attributes from source XML DOM.
- `[gaeb_x84_serializer.js:serializeX84XML]` Serializes mapped data model into valid GAEB DA XML 84 string conforming to target schema version.
- `[gaeb_x84_serializer.js:serializeCategory]` Recursively formats category (`BoQCtgy`) elements, sub-categories, and totals.
- `[gaeb_x84_serializer.js:serializeItem]` Serializes individual line item (`Item`) with quantity, unit price, item total, and bidder comments.
- `[gaeb_x84_serializer.js:escapeXml]` Escapes standard XML characters (`&`, `<`, `>`, `"`, `'`).

## Invariants
- `[gaeb_x84_validator.js:validateDraftForExport]` GAEB version must strictly be `'3.2'` or `'3.3'`. All priceable items must contain a valid unit price; a price of `0.00 €` is rejected unless explicitly approved via `is_zero_confirmed = 1`. All required `<BiReq>` bidder inquiries must be answered. Items included in total (`in_total = 1`) cannot have unresolved quantities (`QtyTBD` or `menge == null`).
- `[gaeb_x84_mapper.js:mapDraftToX84Model]` Category and BoQ totals are aggregated strictly from items with `in_total = 1`.
- `[index.js:exportTenderDraftToX84]` Pure function pipeline that accepts pre-loaded plain objects and performs no direct SQL or database mutations.

## Side Effects
- `[gaeb_x84_serializer.js:serializeX84XML]` Generates serialized XML text conforming to GAEB DA XML 84 v3.2 / v3.3 specification.

## Verification
- Run: `npm test`
