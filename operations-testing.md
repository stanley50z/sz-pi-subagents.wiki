# Testing and operations

This repository is small, but the tests are meaningful because they pin down the public extension surface and the manager behavior that is easy to regress.

## Test commands

From `package.json`:

- `npm test` — unit tests via `node --test --experimental-strip-types test/*.test.ts`
- `npm run check` — TypeScript typecheck with `tsc --noEmit`
- `npm run test:live:codex` — live Codex smoke test
- `npm run test:live:claude` — live Claude smoke test

For ordinary changes, run `npm test` and `npm run check`. Run the live commands only when changing the matching backend or validating installed CLI/auth behavior; they require external credentials and can take up to 60 seconds.

## Validation flow

```mermaid
flowchart TD
    A["Change implementation"] --> B["Run focused unit tests"]
    B --> C["Run npm run check"]
    C --> D{"Backend or CLI integration changed?"}
    D -- No --> E["Stop after narrow checks"]
    D -- Yes --> F["Run authenticated live smoke test"]
```

This keeps ordinary validation local and quiet while reserving external live checks for backend integration changes.

## What the tests cover

### Extension registration

`test/extension.test.ts` checks that the extension registers:

- the five lifecycle tools
- the `/subagents` command and its live dashboard/takeover flow
- the expected harness enum on `subagent_spawn`

`test/takeover-ui.test.ts` exercises the full-screen dashboard and takeover rendering, fixed-width layout, compact transcript output, transcript refresh, inline follow-up submission, and overlay configuration. `test/codex-effort.test.ts` covers effort mapping and the `PI_OPENAI_FAST_MODE` to Codex `priority` mapping.

This protects the public Pi surface from accidental renaming or omission.

### Manager invariants

`test/manager.test.ts` validates the behavior that matters most operationally:

- the four-child concurrency cap
- capacity returns after settlement
- concurrent spawns cannot race past the limit
- failed follow-up sends settle the child as an error
- cancellation interrupts the native session
- `wait()` marks a settlement as consumed

These tests are the best place to look before changing queueing, cancellation, or lifecycle logic.

### Live smoke tests

`test/live-codex.ts` and `test/live-claude.ts` exercise the real CLIs.

Important details:

- Codex requires an authenticated `codex` CLI and should return a native thread id.
- Claude may either complete successfully or report an authentication problem; the test accepts either outcome and prints a diagnostic.
- Both tests time out after 60 seconds.

## Operational cautions

- Codex children run with `approvalPolicy: never` and `danger-full-access`, so use isolated working directories or worktrees when trying risky prompts. When `PI_OPENAI_FAST_MODE=1`, `CodexSession` sends `serviceTier: priority` at thread creation and before every turn; `test/codex-effort.test.ts` covers the environment mapping.
- Claude runs in bypass-permissions mode and disallows `Agent` and `Task` tools.
- Refresh generated documentation locally with `OPENWIKI_PROVIDER=openai-chatgpt OPENWIKI_MODEL_ID=gpt-5.6-luna openwiki code --update --print` using the saved ChatGPT subscription login. The initialized, ignored `openwiki/` directory is the separate native GitHub Wiki clone; publish Wiki pages from it, while `INSTRUCTIONS.md` and OpenWiki metadata remain local. Keep generation local-only: do not add CI or hooks.
- If a live backend is unavailable, prefer a clear error over silent fallback.

## When editing the code

Before changing the extension, manager, or backends:

1. Run the unit tests.
2. Run the typecheck.
3. If you touched Codex or Claude integration logic, run the matching live smoke test in an authenticated environment.
4. Update `skills/subagents/SKILL.md` if the user-facing delegation guidance changed.

## Relevant source files

- `package.json`
- `test/extension.test.ts`
- `test/manager.test.ts`
- `test/live-codex.ts`
- `test/live-claude.ts`
- `README.md`
