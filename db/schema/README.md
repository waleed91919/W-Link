# Database Schema & Migrations

## Overview
Defines the relational SQLite database architecture, tiered table initialization order, foreign keys, uniqueness constraints, GoBD audit triggers, automated schema migrations, and initial seed datasets across all ERP domain modules.

## Interface
- `[index.js:createSchema]` - Initializes the complete tiered database schema, tables, foreign keys, and indexes.
- `[index.js:runMigrations]` - Executes schema migration procedures, column additions, and consistency repairs.
- `[index.js:seedDefaultData]` - Seeds default system configuration, IDS Connect accounts, and SOKA-BAU contribution rates.
- `[index.js:ensureUniqueConstraints]` - Enforces unique indexes across documents and invoice offset records.
- `[index.js:ensureGoBDSchemaAndTriggers]` - Installs immutable audit log triggers and hash validation constraints.
- `[index.js:dedupeDuplicateDocumentNumbers]` - Resolves duplicate document numbers across history.
- `[index.js:dedupeDuplicateVerrechnungen]` - Deduplicates previous invoice offsetting allocations.
- `[index.js:dedupeDuplicateRetentions]` - Deduplicates warranty retention entries.
- `[core_schema.js:createSchema]` - Creates tables `audit_logs`, `einstellungen`, `email_versandhistorie`, `backup_history`, `sync_processed_mutations`, and `sync_conflicts`.
- `[articles_schema.js:createSchema]` - Creates tables `artikel`, `datanorm_kataloge`, `datanorm_warengruppen`, and `datanorm_rabattgruppen`.
- `[customers_schema.js:createSchema]` - Creates tables `kunden` and `subcontractor_compliance_nachweise`.
- `[documents_schema.js:createSchema]` - Creates tables `dokumente`, `positionen`, `rechnung_verrechnungen`, `invoice_cumulative_states`, and `security_retentions`.
- `[projects_schema.js:createSchema]` - Creates tables `projekte`, `projekt_source_migrations`, `projekt_positionen`, `efb_profile`, `zuschlagskalkulation_stamm`, and `zuschlagskalkulation_projekte`.
- `[banking_schema.js:createSchema]` - Creates tables `bank_konten`, `bank_transaktionen`, `zahlung_zuordnungen`, `kunden_sepa_mandate`, `sepa_lastschrift_laeufe`, and `sepa_lastschrift_positionen`.
- `[measurement_schema.js:createSchema]` - Creates tables `aufmass`, `aufmass_positionen`, `aufmass_blaetter`, and `aufmass_zeilen`.
- `[construction_schema.js:createSchema]` - Creates tables `nachtraege`, `nachtrag_positionen`, `bautagebuch`, `abnahmeprotokolle`, `eingangsrechnungen`, `maengelkataster`, `maengel_fotos`, `maengel_historie`, `bedenken_behinderungen`, `bauplaene`, `geraete_buchungen`, `lieferscheine_digital`, and `maengel`.
- `[workforce_schema.js:createSchema]` - Creates tables `mitarbeiter`, `zeiterfassung`, `soka_beitragssaetze`, `soka_bau_meldungen`, `soka_bau_arbeitnehmer_monat`, `soka_bau_ausfallzeiten`, `kolonnen`, and `kolonnen_mitarbeiter`.
- `[integrations_schema.js:createSchema]` - Creates tables `ids_connect_konten`, `ids_warenkoerbe`, and `ids_artikel_dokumente`.
- `[gaeb_schema.js:initGaebSchema]` - Creates GAEB X83 tables `gaeb_imports`, `gaeb_categories`, `gaeb_items`, `gaeb_item_bireq`, `gaeb_item_up_components`, `gaeb_import_angebote`, `gaeb_tender_drafts`, `gaeb_tender_item_prices`, and `gaeb_tender_bireq_answers`.
- `[gaeb_schema.js:runGaebMigrations]` - Runs GAEB schema migrations and trigger verifications.

## Invariants
- `[index.js:createSchema]` - Tiered execution order must be strictly preserved: Tier 1 (Master data), Tier 2 (Documents/Projects), Tier 3 (Construction/Measurement), Tier 4 (Indexes/Triggers).
- `[index.js:ensureUniqueConstraints]` - Prevents duplicate document numbers for non-draft documents and unique active project associations for source quotes.
- `[core_schema.js:createSchema]` - Audit log entries must preserve SHA-256 chain links (`previous_hash` matching previous record's `current_hash`).
- `[banking_schema.js:createSchema]` - Bank account IBANs and transaction deduplication hashes must be globally unique.
- `[gaeb_schema.js:initGaebSchema]` - Child entities (`gaeb_categories`, `gaeb_items`, etc.) must cascade on import deletion.

## Side Effects
- `[index.js:createSchema]` - Creates database tables, triggers, and indices via `db.exec`.
- `[index.js:runMigrations]` - Modifies table schemas, adds missing columns, and updates existing records.
- `[index.js:seedDefaultData]` - Inserts initial default settings, wholesale accounts, and SOKA-BAU contribution rates.

## Verification
- Run: `npm test`
