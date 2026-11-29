# Zeiterfassung Subsystem

## Overview
The Zeiterfassung (time tracking) subsystem manages employee time tracking, labor law compliance under the German Working Hours Act (Arbeitszeitgesetz - ArbZG), statutory minimum wage recording and retention rules (Mindestlohngesetz - MiLoG § 17), collective wage and travel compensation calculations (BRTV Bau), and mobile geofencing validation.

## Interface
- [`ZeiterfassungConstants`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/zeiterfassung/constants.js#L1): Enumerations and wage group master data.
  - `TAETIGKEITEN` [constants.js:3]
  - `STATUS` [constants.js:13]
  - `LOHNGRUPPEN` [constants.js:21]
- [`GeofenceUtils`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/zeiterfassung/geofence_utils.js#L1): Geographic coordinate distance calculations and site validation.
  - `calculateHaversineDistance(lat1, lon1, lat2, lon2)` [geofence_utils.js:3]
  - `validatePunchEvent(eventData, targetLocation)` [geofence_utils.js:19]
- [`ArbzgCalculator`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/zeiterfassung/arbzg_calculator.js#L1): Working hours and legal rest period calculator (§§ 3, 4, 5 ArbZG).
  - `calculateWorkTime(start, ende, manuellePauseMin)` [arbzg_calculator.js:3]
  - `checkRuhezeit(vorherigesEnde, neuesterStart)` [arbzg_calculator.js:56]
  - `pruefeArbzgKonformitaet(zeiteintraege)` [arbzg_calculator.js:74]
- [`TarifCalculator`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/zeiterfassung/tarif_calculator.js#L1): Construction collective bargaining compensation (BRTV Bau) and monthly aggregations.
  - `calculateBRTVWegezeit(distanzKm, taeglicheHeimfahrt, abwesenheitStunden)` [tarif_calculator.js:3]
  - `calculateMonatsuebersicht(zeiteintraege, mitarbeiter)` [tarif_calculator.js:34]
- [`RetentionManager`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/zeiterfassung/retention_manager.js#L1): Revision-proof persistence, GoBD audit trails, and MiLoG retention management.
  - `checkMilogAufzeichnungsfrist(zeitVon, createdAt)` [retention_manager.js:3]
  - `checkMilogAufbewahrungsfrist(zeitVon, referenceDate)` [retention_manager.js:29]
  - `saveZeiteintrag(db, data, auditLogger)` [retention_manager.js:51]
  - `getZeiteintraege(db, filter)` [retention_manager.js:192]
  - `deleteZeiteintrag(db, idOrUuid, auditLogger, meta)` [retention_manager.js:233]
  - `hardDeleteZeiteintrag(db, idOrUuid, auditLogger, referenceDate)` [retention_manager.js:296]
  - `generateUUID()` [retention_manager.js:328]

## Invariants
- Mandatory statutory break (§ 4 ArbZG): Min 30 minutes for work > 6.0 h, min 45 minutes for work > 9.0 h. Effective break is `max(manuellePauseMin, gesetzlichePflichtPauseMin)` [arbzg_calculator.js:19-26].
- Absolute daily ceiling (§ 3 ArbZG): Net working time cannot exceed 10.0 hours [arbzg_calculator.js:32].
- Shift rest period (§ 5 ArbZG): Minimum 11.0 continuous hours required between shifts [arbzg_calculator.js:64].
- MiLoG recording deadline (§ 17 Abs. 1 MiLoG): Entries recorded > 7 calendar days after execution are flagged as `VERSPAETET` [retention_manager.js:16, 22].
- MiLoG retention lock (§ 17 Abs. 2 MiLoG): Physical hard-deletion of records is prohibited for 24 months from the work date [retention_manager.js:38-47, 303].
- GoBD revision immutability: Records with status `FREIGEGEBEN` or `ABGERECHNET` cannot be modified or soft-deleted [retention_manager.js:76, 244].
- Geofence site radius is bounded at 250 meters from site coordinates [geofence_utils.js:35].

## Side Effects
- Mutates SQLite database table `zeiterfassung` (`INSERT`, `UPDATE`, `DELETE`) [retention_manager.js:84, 309].
- Dispatches audit logs via `auditLogger.appendAuditLog` for creations, status progressions, delayed recordings, and hard deletions [retention_manager.js:143, 160, 311].
- Throws an `Error` on revision locks or premature deletion requests [retention_manager.js:80, 245, 304].

## Verification
- Run: `npm test`
