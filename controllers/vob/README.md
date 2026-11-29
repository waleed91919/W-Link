# VOB Construction Legal Correspondence Subsystem

## Overview
The VOB correspondence subsystem generates legally compliant notices and calculates statutory guarantees under German construction contract law (VOB/B and BGB). It covers formal notices of disruption (§ 6 VOB/B), notifications of concern (§ 4 Abs. 3 VOB/B), contractor security guarantees (§ 650f BGB), and formal inspection/acceptance requests (§ 12 VOB/B / § 640 BGB).

## Interface
- [`VobDates`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/vob/vob-dates.js#L1): Date and calendar utility functions for construction timelines.
  - `formatCurrency(amount)` [vob-dates.js:6]
  - `formatDate(d)` [vob-dates.js:16]
  - `addCalendarDays(startDate, days)` [vob-dates.js:33]
  - `addWorkingDays(startDate, days)` [vob-dates.js:42]
- [`VobAbnahme`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/vob/vob-abnahme.js#L1): Formal acceptance request generator.
  - `generateAbnahmeaufforderung(params)` [vob-abnahme.js:12]
- [`VobBedenken`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/vob/vob-bedenken.js#L1): Notice of concern generator for liability discharge under § 13 Abs. 3 VOB/B.
  - `generateBedenkenanmeldung(params)` [vob-bedenken.js:8]
- [`VobBehinderung`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/vob/vob-behinderung.js#L1): Notice of delay and construction disruption generator.
  - `generateBehinderungsanzeige(params)` [vob-behinderung.js:4]
- [`VobSicherung`](file:///f:/server/Rechnungsprogramm_Geb_V2/controllers/vob/vob-sicherung.js#L1): Contractor security calculator and formal demand letter engine under § 650f BGB.
  - `calculateBauhandwerkersicherung(params)` [vob-sicherung.js:8]
  - `generateBauhandwerkersicherungSchreiben(params)` [vob-sicherung.js:46]

## Invariants
- Working day calculation strictly accounts for Sundays and German statutory public holidays (fixed and Gauss-computed Easter movable holidays) [vob-dates.js:48-67].
- Acceptance notices (§ 12 VOB/B) enforce a 12-working-day review period and mandate textform instruction under § 640 Abs. 2 Satz 2 BGB whenever client is a consumer (B2C) [vob-abnahme.js:24, 33-38].
- Contractor security formula follows § 650f Abs. 1 BGB strictly: `securityAmount = (contractSum + approvedNachtraege - paymentsReceived) * 1.10` [vob-sicherung.js:21].
- § 650f security demands are flagged invalid if the client qualifies for the consumer single-family home exception [vob-sicherung.js:33].

## Side Effects
- Pure document generators and calculation routines; generates plaintext and styled HTML outputs without persistent side effects.

## Verification
- Run: `npm test`
