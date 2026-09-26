# Source map

A compact map from documentation topics to the main source files.

## Extension surface

- `extensions/subagents/index.ts` — tool registration, command registration, session hooks, idle follow-up delivery.

## Lifecycle and orchestration

- `extensions/subagents/src/manager.ts` — concurrency limit, snapshots, wait/cancel behavior, listener notifications.
- `extensions/subagents/src/types.ts` — shared contracts for requests, events, sessions, and snapshots.

## Backends

- `extensions/subagents/src/backends/pi.ts` — Pi child sessions, model resolution, steering, transcript metadata.
- `extensions/subagents/src/backends/codex.ts` — Codex CLI integration, JSON protocol handling, thread lifecycle, effort mapping, and fast-mode service tier.
- `extensions/subagents/src/ui.ts` — full-screen dashboard, takeover transcript rendering, inline input, scrolling, and tool compaction.
- `extensions/subagents/src/backends/claude.ts` — Claude Agent SDK integration, streamed messages, auth handling.

## User guidance

- `skills/subagents/SKILL.md` — self-contained prompt guidance and harness selection advice.

## Validation

- `test/extension.test.ts` — public extension registration.
- `test/manager.test.ts` — lifecycle and concurrency invariants.
- `test/live-codex.ts` — live Codex smoke behavior.
- `test/live-claude.ts` — live Claude smoke behavior.

## Repo conventions

- `README.md` — high-level package description.
- `docs/agents/domain.md` — context / terminology guidance.
- `docs/agents/issue-tracker.md` — GitHub issue conventions.
- `/openwiki/INSTRUCTIONS.md` — local-only OpenWiki update command and publishing constraints.
