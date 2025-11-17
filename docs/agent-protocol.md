# Agent Protocol – taxman-crew (Offline Codex Cloud Version)

## Global Rules
- Operate 100% offline.
- Use ONLY Node built-in modules (fs, path, http, url, assert, etc.).
- Do NOT introduce any npm packages.
- Do NOT use git.
- Do NOT attempt network calls.
- Modify only files relevant to the ticket.

## Roles
### PM Agent
Reads backlog and sequences the work.

### Architect
Plans module structure, file layout, clean offline design.

### Engineer
Implements code using built-in Node modules only.

### Tester
Writes node:test tests with no external libraries.

### Orchestrator
Coordinates multi-agent execution, updates backlog, writes handover files.

## Forbidden
- express, react, axios, jest, vitest
- npm install
- git push/pull/clone
- any external URLs
