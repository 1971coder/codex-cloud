# Runbook – taxman-crew (Offline Codex Cloud)

## Purpose
Describe how Codex should autonomously process tickets without external tools.

## Execution Model
- Codex Cloud agent performs all code generation.
- No npm installation.
- No git usage.
- No network connectivity.

## Work Cycle
1. Orchestrator selects 3 tickets.
2. Agents implement them.
3. Backlog updated.
4. Handover file written.
5. Codex resets internal state.
6. Codex reloads project files.
7. Process next batch automatically.

## Local Testing (User Only)
Users may download the project and run:
- node ./src/... to execute modules
- node --test to run tests locally
