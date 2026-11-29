# Database Subsystem

## Overview
Central data layer subsystem encapsulating the SQLite schema definitions, DDL migrations, GoBD audit triggers, initial seed data, and modular data-access repository implementations powering the W-Link ERP platform.

## Subdirectories & Boundaries
- repositories: [repositories/README.md](./repositories/README.md) - Modular domain data access repositories and facade assembler for commercial documents, construction site management, banking, and GAEB tenders.
- schema: [schema/README.md](./schema/README.md) - Multi-tiered SQLite schema definitions, GoBD audit triggers, DDL migrations, and initial seed datasets.
