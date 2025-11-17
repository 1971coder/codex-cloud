# Architecture – taxman-crew (Offline Codex Cloud)

## Overview
taxman-crew is a fully offline Node.js application built using **only built-in modules**.
No external libraries, frameworks, or package managers are allowed.

The application uses:

- **Data Layer**: JSON files stored in ./data/
- **Domain Logic**: modular pure JS/TS files under ./src/modules/
- **Reporting Layer**: functions producing summarised JSON or markdown files
- **Tests**: node:test for unit and integration-level file-based testing

## Directory Structure

taxman-crew/
  docs/
  handover/
  src/
    modules/
      companies/
      clients/
      invoices/
      expenses/
      reports/
    lib/
      file-db.js
      validation.js
  data/
    companies.json
    clients.json
    invoices.json
    expenses.json
  tests/
    unit/
    integration/

## Data Layer
All persistent data is stored in JSON files under ./data/
Each module has load/save helpers built on Node's `fs` module.

Example:
- `companies.json`
- `invoices.json`

## Modules
Each module follows this structure:

modules/<module>/
  model.js       (data shape & validation)
  service.js     (logic for create/update/query)
  persistence.js (read/write JSON operations)
  index.js       (public API for the module)

## Reporting
Reports are file-driven and offline.

Examples:
- `generateBASReport(companyId, period)` → writes ./reports/bas-<company>-<period>.json
- `generatePnLReport(companyId, fy)` → writes ./reports/pnl-<company>-<fy>.json

## Testing
Uses Node's built-in `node:test`:

tests/
  unit/
  integration/

Test data is created/teardown using local temp files only.

No external runners or frameworks.

## No External Dependencies
- No Express
- No npm packages
- No CLI tools other than Node itself
