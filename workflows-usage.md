# Workflow and user experience

This repo exposes a single delegation workflow for Pi: spawn a native child session, inspect it non-blockingly, wait for completion when needed, and cancel it if the work is no longer useful.

## Typical flow

1. Call `subagent_spawn` with a self-contained prompt.
2. Keep working in the parent while the child runs.
3. Use `subagent_check` for a snapshot if you only need status.
4. Use `subagent_wait` when the result is required.
5. Use `subagent_cancel` if the child should stop immediately.
6. Use `subagent_list` or `/subagents` to inspect all active children.

## Prompt hygiene

The skill and extension both assume the child cannot see the parent conversation. The prompt should therefore include:

- the work objective
- the working directory
- constraints and acceptance criteria
- the expected output format
- any verification steps the child should perform

The Pi skill explicitly warns that `subagent_spawn` must receive a self-contained prompt.

## Harness selection

Choose the backend intentionally:

- `pi` for native Pi behavior with parent model inheritance and live steering
- `codex` when you want the Codex CLI thread model
- `claude` when you want the Claude Agent SDK query stream

The repo does not silently fall back from one backend to another. If a backend is unavailable, the child spawn should fail clearly.

## `/subagents` command

The command provides a live in-UI management surface:

- browse active children in the dashboard
- open the takeover view for the selected child; Enter now transitions directly rather than returning a separate message action
- view the streaming transcript and tool activity in a full-screen native-style layout
- send a trimmed follow-up from the takeover input with Enter while the child is running
- scroll through the child transcript with arrows or page keys
- use Ctrl+O to expand or compact consecutive tool calls; this is a display-only transformation
- use Ctrl+X to cancel the selected child, or Escape/Ctrl+C to close the view
- close the picker or return to the list

This is the human-friendly path for inspection and steering when a terminal command is easier than tool calls.

## Result delivery

Completed child work is normalized into a result string and, when the parent session is idle, sent back as a follow-up message. The extension keeps these results pending until they can be safely delivered.

If a child result has already been consumed by `subagent_wait`, it is not echoed again through the idle follow-up mechanism.

## Operational constraints visible to users

- Only four children may run concurrently.
- Child sessions are autonomous and have file-system access available to the user account, so prompts should be trusted.
- Follow-up messages can be queued for Codex while a turn is active; Pi can also be steered while streaming.
- The dashboard and takeover display the model with known reasoning effort; unknown effort is omitted rather than inferred.
- Cancellation is best-effort but explicit: the manager interrupts the native session and clears queued follow-ups.

## Relevant source files

- `extensions/subagents/index.ts`
- `extensions/subagents/src/manager.ts`
- `skills/subagents/SKILL.md`
- `test/manager.test.ts`
- `test/extension.test.ts`
