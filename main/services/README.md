# GAEB Schema Validation Services

## Overview
The `main/services` component provides schema validation services for construction data exchange formats. Specifically, it provides the GAEB DA XML X84 schema validation engine which validates outgoing tender bids against official GAEB DA XML schemas (supporting versions 3.2 and 3.3). It dynamically resolves schema definitions across packaged Electron application bundles and unpackaged testing or development environments.

## Interface
- [`validateXML(xml, gaebVersion)`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/services/gaeb-x84-schema-validator.js#L11-L86): Validates an XML document string against the official GAEB DA XML 84 XSD schema for the target version (`'3.2'` or `'3.3'`). Returns `{ valid: boolean, errors: string[] }`.

## Invariants
- `[gaeb-x84-schema-validator.js:validateXML]`: Restricts `gaebVersion` strictly to `['3.2', '3.3']`.
- `[gaeb-x84-schema-validator.js:validateXML]`: Enforces root element tag `<GAEB>` and strict XML namespace matching `http://www.gaeb.de/GAEB_DA_XML/DA84/${gaebVersion}`.
- `[gaeb-x84-schema-validator.js:validateXML]`: Parses schemas with `nonet: true` to prevent external network XML entity expansion.

## Side Effects
- `[gaeb-x84-schema-validator.js:fs:readFileSync]`: Synchronously reads the corresponding `.xsd` schema file from the filesystem.

## Verification
- Run: `npm test`
