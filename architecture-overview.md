# Architecture overview

This package is a Pi extension that exposes a single subagent manager across three native backends:

- Pi sessions, created through the Pi coding-agent SDK.
- Codex sessions, created by talking to `codex app-server --stdio` over JSON-RPC-like messages.
- Claude sessions, created through the Anthropic Claude Agent SDK.

The architecture is intentionally centered on one abstraction: a `NativeSession` that can start, receive follow-ups, be interrupted, and be closed. The manager folds each backend into a shared `Snapshot` so the parent sees the same lifecycle regardless of provider.

## Main pieces

### Extension entrypoint

`extensions/subagents/index.ts` registers the public Pi surface:

- tools: `subagent_spawn`, `subagent_check`, `subagent_wait`, `subagent_cancel`, `subagent_list`
- command: `/subagents`
- session hooks: flush pending child results on idle and close everything on shutdown

The extension also queues completed child output and delivers it back to the parent when the parent session becomes idle.

### Subagent manager

`extensions/subagents/src/manager.ts` owns the state machine and concurrency control.

Key responsibilities:

- enforce the four-child concurrency limit
- create and store child snapshots
- route session events into snapshot state
- support follow-up messages, cancellation, waiting, and close-out
- notify listeners when a child settles

The manager tracks whether a child result has already been consumed by `wait()`, which prevents duplicate parent follow-up delivery.

```mermaid
sequenceDiagram
    participant Parent as Parent session
    participant Extension as Extension API
    participant Manager as Subagent manager
    participant Backend as Native backend
    Parent->>Extension: subagent_spawn
    Extension->>Manager: spawn request
    Manager->>Backend: create and start session
    Backend-->>Manager: SessionEvent metadata and updates
    Manager-->>Extension: Snapshot
    Extension-->>Parent: check, wait, or idle result
```

This sequence shows how one manager normalizes provider-specific session events before they reach the parent.

### Shared types

`extensions/subagents/src/types.ts` defines the cross-backend contract:

- `Harness`: `pi`, `codex`, `claude`
- `ReasoningEffort`: normalized reasoning / thinking levels; it is retained in the shared snapshot and displayed beside the model when known
- `SpawnRequest`: the request the manager gives to a backend
- `SessionEvent`: the event stream from native sessions back into the manager
- `Snapshot`: the canonical child state surfaced to the parent

## Backend behavior

### Pi backend

`extensions/subagents/src/backends/pi.ts` uses the Pi SDK and Pi coding-agent APIs to create a child session in the current working directory.

Notable behavior:

- inherits the parent model when no explicit model is passed
- resolves model hints by provider/name or by unique model id
- uses the parent thinking level unless overridden
- excludes the subagent tools from the child toolset to avoid recursion
- records the native transcript path when available
- supports live steering while the child is streaming
- emits the resolved Pi thinking level as reasoning metadata at start and agent restart

### Codex backend

`extensions/subagents/src/backends/codex.ts` wraps the Codex app server.

Notable behavior:

- requires `codex` on `PATH`
- starts `codex app-server --stdio`
- initializes the protocol and starts a persistent thread per child
- sets `approvalPolicy: never` and `sandbox: danger-full-access`
- maps turn lifecycle and streamed deltas into the shared snapshot model
- tracks queued follow-up messages if a new prompt arrives while a turn is active
- maps normalized reasoning effort into Codex values and reports native effort metadata back to the manager
- sets `serviceTier: priority` when `PI_OPENAI_FAST_MODE=1`, both when creating the thread and before each turn
- terminates the process tree on close

### Claude backend

`extensions/subagents/src/backends/claude.ts` wraps the Claude Agent SDK streaming query interface.

Notable behavior:

- requires `claude` on `PATH` for a native executable path when available
- runs with `permissionMode: bypassPermissions`
- disallows the `Agent` and `Task` tools to keep the child focused
- maps streamed text, tool use, and result events into the shared event stream
- detects auth failures and reports them as child settlement errors
- derives a native transcript path under `~/.claude/projects/...`

## UI lifecycle

`extensions/subagents/src/ui.ts` owns the full-screen dashboard and takeover components. The dashboard preserves selection by child id while children settle or list membership changes; Enter transitions directly into takeover. Takeover implements `Focusable` with an inline `Input`, sends trimmed follow-ups through `SubagentView.send`, and cleans up its subscription and timer exactly once on Escape/Ctrl+C or disposal. Ctrl+O changes only rendering: it expands or compacts consecutive stored tool rows, while Ctrl+X requests cancellation through the view.

The display is deliberately derived from `Snapshot.transcript`; compact tool grouping does not mutate the transcript or parent-session settings. Model and known reasoning effort are shown together in dashboard rows and the takeover header.

## Important design choices

- The parent does not care which backend is in use; all harnesses converge on the same snapshot shape.
- Backends emit partial updates as they happen, so the parent can surface live status and transcript content.
- Child sessions are autonomous, so the package treats them as trusted execution contexts and relies on the caller to provide good prompts and isolated working directories.
- Availability checks are strict: missing CLI/auth setup should fail clearly instead of silently switching providers.

## Source references

- `extensions/subagents/index.ts`
- `extensions/subagents/src/manager.ts`
- `extensions/subagents/src/types.ts`
- `extensions/subagents/src/backends/pi.ts`
- `extensions/subagents/src/backends/codex.ts`
- `extensions/subagents/src/backends/claude.ts`
- `test/manager.test.ts`
- `test/extension.test.ts`
