# Main Process Core Services

## Overview
The `main` component encapsulates the Electron main-process backend services powering the application. It provides GoBD-compliant cryptographic audit logging, an automated revisionssichere database backup engine with Grandfather-Father-Son (GFS) retention rules and BEG IV statutory archiving schedules, secure SMTP document emailing with OS-level credential protection, loopback HTTP server integration for IDS Connect 2.5 wholesale catalog orders, HTML defect report and inspection protocol compilation, and hybrid PDF/A-3 document construction embedding Factur-X / ZUGFeRD 2.x and XRechnung electronic invoices according to EN 16931 standards.

## Interface
- [`createAuditLogger(db)`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/audit.js#L98-L190): Factory instantiating GoBD audit logger bound to SQLite instance, returning `{ appendAuditLog, verifiziereAuditKette, SCHEME_V2 }`.
- [`calculateDocumentContentHash(doc)`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/audit.js#L38-L93): Computes deterministic canonical SHA-256 hash of immutable document content fields.
- [`sha256Hex(value)`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/audit.js#L15-L17): Utility returning SHA-256 hex digest of string input.
- [`BackupService`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/backup.js#L46-L536): Revisionssichere Auto-Backup Engine supporting WAL checkpoints, gzip level 9 compression, SHA-256 verification, and disaster recovery restore.
- [`BackupService.AUFBEWAHRUNGSFRISTEN_BEG_IV`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/backup.js#L28-L44): Statutory document retention periods under Bürokratieentlastungsgesetz IV (BEG IV).
- [`backup-service.js`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/backup-service.js#L4-L5): Re-export proxy pointing to `BackupService`.
- [`createEmailService(deps, overrides)`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/email.js#L112-L639): Factory for SMTP email dispatch service with OS keychain credential encryption, attachment delivery, and retry tracking.
- [`baueTransportOptionen(konto)`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/email.js#L3-L17): Compiles secure nodemailer transport configuration enforcing TLS v1.2 and STARTTLS stripping defense.
- [`baueStandardText(typ, kontext, template)`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/email.js#L70-L80): Template interpolator for document notification emails.
- [`uebersetzeSmtpFehler(err)`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/email.js#L82-L91): Localized translator for common SMTP socket, timeout, and authentication failures.
- [`normalisierePdfBuffer(value)`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/email.js#L93-L106): Normalizes various buffer or typed array formats to Node Buffer.
- [`IDSConnectService`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/ids-connect-service.js#L10-L391): Local loopback HTTP callback server and browser launcher for IDS Connect 2.5 wholesale shopping carts with CSRF token verification.
- [`MaengelPdfBuilder.buildMahnschreibenHtml(mangel, partner, stufe, optionen, companyInfo)`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/maengel-pdf-builder.js#L14-L16): Generates formal HTML notice for defect reprimands and deadline setting under BGB § 641 Abs. 3.
- [`MaengelPdfBuilder.buildMangelProtokollHtml(mangel, fotos, historie, companyInfo)`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/maengel-pdf-builder.js#L21-L135): Generates comprehensive site defect and photo inspection reports formatted for A4 printing.
- [`ZugferdBuilder.build(params)`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/zugferd-builder.js#L76-L129): Compiles PDF/A-3b hybrid electronic invoices with embedded Factur-X / ZUGFeRD CII XML and fallback visual page generation.
- [`AF_RELATIONSHIP_ALTERNATIVE`](file:///f:/server/Rechnungsprogramm_Geb_V2/main/zugferd-builder.js#L14): Constant specifying `Alternative` relationship for ZUGFeRD 2.x / Factur-X 1.09.2 compliant attachments.
- Subdirectories:
  - [`./ipc/README.md`](./ipc/README.md): Electron IPC dispatch, handler registration, and domain controllers.
  - [`./services/README.md`](./services/README.md): GAEB X84 XML schema validator services.

## Invariants
- `[audit.js:calculateDocumentContentHash]`: Excludes mutable status and accounting fields (`status`, `faellig`, `isLocked`, `mahnung*`) from the canonical SHA-256 hash calculation so status progression preserves content immutability.
- `[audit.js:appendAuditLog]`: Formulates an unbroken cryptographic hash chain where `current_hash = SHA-256(previous_hash | timestamp | entity_type | entity_id | action | payloadHash)`; missing action throws immediately.
- `[backup.js:createBackup]`: Requires passing `PRAGMA integrity_check` and `PRAGMA foreign_key_check` before snapshotting; truncates WAL before copy.
- `[backup.js:restoreBackup]`: Verifies SHA-256 checksum and SQLite database integrity of target backup file, generates mandatory `PRE_RESTORE` snapshot before touching active database, removes `-wal` and `-shm` sidecars, and restarts application.
- `[backup.js:cleanupGfsRetention]`: Strictly preserves all `MANUAL`, `RESTORE_ROLLBACK`, and monthly/yearly `G` backups, retaining weekly backups for 56 days and daily backups for 14 days.
- `[email.js:baueTransportOptionen]`: Enforces `requireTLS: !isSecure` on non-465 ports to block STARTTLS stripping, enforces TLS minVersion `TLSv1.2`, and `rejectUnauthorized: true`.
- `[ids-connect-service.js:validateSession]`: Performs constant-time CSRF token comparison via `crypto.timingSafeEqual`.
- `[ids-connect-service.js:launchShop]`: Strictly requires `https:` URL protocol and blocks dangerous protocol handlers (`file`, `ms-`, `powershell`, etc.).
- `[zugferd-builder.js:build]`: Validates presence of CII XML containing `<rsm:CrossIndustryInvoice`; embeds TTF font subsets on fallback visual page to satisfy PDF/A requirements.

## Side Effects
- `[audit.js:createAuditLogger]`: Modifies SQLite table schema (`ALTER TABLE audit_logs ADD COLUMN hash_scheme...`) and writes immutable audit log rows.
- `[backup.js:createBackup]`: Writes compressed `.sqlite.gz` archives to backup directory and prunes expired backup files from disk.
- `[backup.js:restoreBackup]`: Overwrites active SQLite database file and invokes `app.relaunch()` / `app.exit(0)`.
- `[email.js:createEmailService]`: Performs external network SMTP transport, records dispatch history, and optionally writes outbox PDF copies to disk.
- `[ids-connect-service.js:startLocalServer]`: Listens on local TCP loopback port on 127.0.0.1, receives external shopping cart HTTP callbacks, and launches system default web browser via `shell.openExternal`.

## Verification
- Run: `npm test`
