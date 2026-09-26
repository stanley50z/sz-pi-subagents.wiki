# OpenWiki quickstart

This repository is a TypeScript package that extends the Pi coding agent with first-class native child sessions for three harnesses: Pi, OpenAI Codex, and Claude Code.

The core idea is simple: spawn a background child session, track it through one manager, and expose the same lifecycle tools to the parent agent regardless of backend. The repo also ships a Pi skill and tests that lock down the public interface, the four-child concurrency cap, and the cancellation / wait semantics. OpenWiki updates for this repository are local-only and run manually with `OPENWIKI_PROVIDER=openai-chatgpt OPENWIKI_MODEL_ID=gpt-5.6-luna openwiki code --update --print` using the saved ChatGPT subscription login. The initialized, ignored `openwiki/` directory is the separate native GitHub Wiki clone: generated pages are published from that clone, while `INSTRUCTIONS.md` and OpenWiki metadata remain local and are not published as Wiki pages.

## Start here

- [Architecture overview](architecture-overview) — how the extension, manager, and backends fit together.
- [Workflow and user experience](workflows-usage) — how spawning, checking, waiting, cancelling, and `/subagents` behave.
- [Testing and operations](operations-testing) — the test suite, live smoke tests, and integration caveats.
- [Source map](source-map) — where the important implementation files live.

## What this repo provides

- `subagent_spawn` starts a persistent native `pi`, `codex`, or `claude` child session.
- `subagent_check`, `subagent_wait`, `subagent_cancel`, and `subagent_list` provide one lifecycle API across all harnesses.
- `/subagents` opens a full-screen live dashboard and takeover view so you can inspect native-style transcripts, send inline follow-up messages, scroll through output, expand tool calls with Ctrl+O, and abort running children with Ctrl+X.
- Dashboard rows and the takeover header show known reasoning effort beside the resolved model; unknown levels are omitted.
- Up to four children may run concurrently, and the manager rejects the fifth spawn before it can start.
- Unawaited child results are queued back to the parent as follow-up messages when the parent session is idle.

## Why it exists

The package is intended to give Pi a consistent delegation surface across multiple coding assistants instead of a one-off backend per provider. The design keeps the parent in control while allowing each harness to retain its native session semantics and transcript handling.

## Repository shape

- `extensions/subagents/` — the Pi extension and backend implementations.
- `skills/subagents/` — the Pi skill that describes how to use the tools.
- `test/` — unit tests for the manager and extension registration, plus live smoke tests for Codex and Claude.
- `docs/` — lightweight human-facing notes that guide repo conventions and issue tracking.
- OpenWiki runs are local-only and manual; see `/openwiki/INSTRUCTIONS.md` for the update command and native GitHub Wiki publishing constraint.

## Important cautions

- Codex children run with `approvalPolicy: never` and `danger-full-access`; Claude children run in bypass-permissions mode. Treat child prompts as trusted code-execution requests.
- Do not silently switch harnesses when one backend is unavailable. The live tests and backends are explicit about missing CLI/auth setup.
- Pi children inherit the parent model and thinking level unless overridden.

## Task routing

| Change area or user intent | Wiki page | Exact source entry points | Important symbols or types | Focused tests | Minimal validation |
|---|---|---|---|---|---|
| Add or change a public tool, command, or lifecycle hook | [Architecture overview](architecture-overview) | `extensions/subagents/index.ts` | `installSubagentsExtension`, tool registrations | `test/extension.test.ts` | `npm test` |
| Change shared state, concurrency, waiting, cancellation, or result delivery | [Architecture overview](architecture-overview) | `extensions/subagents/src/manager.ts`, `extensions/subagents/src/types.ts` | `SubagentManager`, `Snapshot`, `SessionEvent` | `test/manager.test.ts` | `npm test` |
| Change Pi/Codex backend metadata, reasoning, or fast mode | [Architecture overview](architecture-overview) | `extensions/subagents/src/backends/pi.ts`, `extensions/subagents/src/backends/codex.ts` | `PiSession`, `CodexSession`, `getCodexServiceTier`, `mapCodexEffort` | `test/manager.test.ts`, `test/codex-effort.test.ts` | `npm test` |
| Change `/subagents` layout, transcript rendering, steering, or keybindings | [Workflow and user experience](workflows-usage) | `extensions/subagents/src/ui.ts` | `openSubagentDashboard`, `openSubagentTakeover`, `TakeoverComponent` | `test/takeover-ui.test.ts` | `npm test` |
| Change package wiring, types, or shipped skill guidance | [Testing and operations](operations-testing) | `package.json`, `skills/subagents/SKILL.md` | Pi package manifest and user workflow guidance | `test/extension.test.ts` | `npm test && npm run check` |

## If you are changing code

1. Read [Architecture overview](architecture-overview) first.
2. Check [Workflow and user experience](workflows-usage) for expected behavior.
3. Use [Testing and operations](operations-testing) to choose the right validation command.
4. Update the Pi skill in `skills/subagents/SKILL.md` if the user-facing usage changes.

## Primary source references

- `README.md`
- `package.json`
- `extensions/subagents/index.ts`
- `extensions/subagents/src/manager.ts`
- `extensions/subagents/src/backends/pi.ts`
- `extensions/subagents/src/backends/codex.ts`
- `extensions/subagents/src/backends/claude.ts`
- `skills/subagents/SKILL.md`
- `test/manager.test.ts`
- `test/extension.test.ts`
