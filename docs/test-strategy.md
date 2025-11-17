# Test Strategy – taxman-crew (Offline Codex Cloud)

## Framework
Uses Node's built-in **node:test** module.

No Jest, no Vitest, no testing libraries.

## Test Layers

### 1. Unit Tests
- Validate pure logic (calculations, aggregations).
- Located in ./tests/unit/

### 2. Integration Tests
- Exercise modules with real JSON file reads/writes.
- Use temporary directories under ./tmp-test/
- Located in ./tests/integration/

## Test Data
- JSON snapshots used for known scenarios.
- No network, no databases, no npm modules.

## Running Tests
Codex Cloud must NOT execute external commands.
Instead:
- Tests should be runnable manually by the user locally.
- Codex MUST generate test files but not run them.
