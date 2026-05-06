# Glossary

> Append terms as they appear during deep-dives. Keep entries to one line.

## Terms

- **REPL** — Read-Eval-Print Loop; the interactive prompt cycle in `nano_claude.repl()` that reads a user line, evaluates (slash command or model turn), prints output.
- **Turn** — One pass of `agent.run(...)` from a single user input until `TurnDone` is yielded; may include multiple tool calls inside one turn.
- **Tool call** — A `tool_use` content block emitted by the model that names a tool plus its inputs; the agent loop dispatches it to a Python callable via `tool_registry`.
- **Slash command** — A line beginning with `/` intercepted by `handle_slash` in the REPL and handled locally without invoking the model (e.g. `/help`, `/cost`, `/memory`).
- **Event stream** — The typed-event protocol (`TextChunk`, `ThinkingChunk`, `ToolStart`, `ToolEnd`, `PermissionRequest`, `TurnDone`) that `agent.run` yields and the REPL pattern-matches on.
- **Permission gate** — A `PermissionRequest` event the agent emits before a side-effecting tool runs; the UI mutates `event.granted` synchronously to allow or deny.
- **Permission mode** — Config value (`auto`, `accept-all`, `manual`) that controls whether the gate prompts the user, auto-allows, or always asks.
- **System prompt** — The non-user message built each turn by `context.build_system_prompt` (env, cwd, memory manifest, skill list) and sent to the provider.
- **Provider** — An adapter in `providers.py` that maps a model string (`anthropic/...`, `openai/...`, `ollama/...`) to the right SDK client and request shape.
- **Skill** — A named prompt template loaded from disk by `skill.py`; matched by `find_skill` when a slash command isn't a built-in, then substituted with arguments and run as a normal turn.
- **Memory** — Persistent notes stored under `memory/` (manifest scanned by `memory.scan`) and surfaced into the system prompt; users browse via `/memory`.
- **Background agent** — A sub-agent task tracked by `multi_agent.tools.get_agent_manager()`; the REPL polls completion notifications between user prompts.
- **Neutral message format** — The provider-independent dict shape used in `AgentState.messages` (`role`, `content`, optional `tool_calls` / `tool_call_id` / `name`); `providers.stream` translates it to each SDK's wire format so `agent.run` stays provider-agnostic.
- **AssistantTurn** — Terminal summary object yielded by `providers.stream` once per turn; aggregates the full assistant text, tool_calls list, and `in_tokens` / `out_tokens` so `agent.run` can record the turn and bill tokens in one place.
- **Compaction** — `compaction.maybe_compact(state, config)` called at the top of each loop iteration; rewrites `state.messages` when the context is approaching the model's window limit so the loop can keep running indefinitely.

## File → purpose lookup

| File | Purpose |
|------|---------|
| `nano_claude.py` | Entry point and REPL: argparse, slash commands, ANSI/markdown rendering, permission prompt, and the per-turn event-stream consumer that drives `agent.run`. |
| `agent.py` | The agentic core: `AgentState` plus `run(...)`, a generator that streams provider chunks, dispatches tool calls between turns, gates side-effecting tools through `PermissionRequest`, and emits the typed event protocol the REPL consumes. |
| `tool_registry.py` | TODO |
| `tools.py` | TODO |
| `providers.py` | TODO |
| `context.py` | TODO |
| `config.py` | TODO |
| `memory/` | TODO |
