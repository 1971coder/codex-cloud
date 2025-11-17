# Vision – taxman-crew (Offline Codex Cloud Version)

## Product Summary
taxman-crew is an offline, self-contained financial workflow and reporting tool
designed to be built entirely inside a Codex Cloud Place with no external
dependencies. It models a simple accounting environment for a small consulting
company: companies, clients, invoices, expenses, and tax reports.

The goal is to produce a functioning, clean, testable codebase using only:
- Local file system
- Node.js built-in modules
- Pure TypeScript/JavaScript code
- Pure offline tests using node:test

## Constraints
- No external network.
- No package managers (npm, yarn, pnpm).
- No Express, React, or any third-party libraries.
- No GitHub or remote repositories.
- All functionality must run using built-in Node modules only.

## Design Principles
- **Local First**: everything runs via local files only.
- **Zero Dependencies**: 100% native Node.
- **Transparent Code**: easy to read, modular, testable.
- **Agent-friendly**: structured so Codex agents can autonomously expand and modify modules.

## Core Features
- Manage companies, clients, invoices, expenses.
- Generate offline tax reports (BAS-style summaries, P&L-style summaries).
- Simple CLI-like or file-output-driven interfaces.
- Fully offline tests using `node:test`.

## Non-Goals
- No external frameworks (Express, React, etc.)
- No dynamic UI.
- No external data sources.
- No network calls of any kind.
