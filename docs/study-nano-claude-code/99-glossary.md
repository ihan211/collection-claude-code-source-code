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
- **Tool descriptor** — A `ToolDef` dataclass record (`tool_registry.py:12-27`) registered into the central `_registry` dict; carries `name`, JSON `schema`, the `func` callable, and the `read_only` / `concurrent_safe` flags.
- **Tool call ID** — The `id` field on a `tool_use` block from the model; the agent loop echoes it back as `tool_call_id` on the matching `tool` message so the provider can pair the result with the request.
- **Tool registry** — The single module-global dict (`_registry`) in `tool_registry.py` that maps every tool name to its `ToolDef`; populated at import time by `tools.py` plus side-effect imports (`memory.tools`, `multi_agent.tools`, `skill.tools`).
- **Safe-bash prefix** — A command prefix in `_SAFE_PREFIXES` (`tools.py:132-142`) that bypasses the permission gate (e.g. `ls`, `cat`, `git status`); checked by `_is_safe_bash`.
- **Output truncation marker** — The `[... N chars truncated ...]` string the registry inserts when a tool result exceeds `max_output` (default 32k chars); keeps the first half and last quarter and drops the middle.
- **Provider registry** — The `PROVIDERS` dict at `providers.py:28` mapping a provider name (`anthropic`, `openai`, `gemini`, `kimi`, `qwen`, `zhipu`, `deepseek`, `ollama`, `lmstudio`, `custom`) to its `type` (`"anthropic"` or `"openai"`), `api_key_env`, optional `base_url`, `context_limit`, and known `models` list; adding a new OpenAI-compatible backend is a one-entry registry edit.
- **OpenAI-compatible endpoint** — Any HTTP API that speaks the OpenAI chat-completions wire format; `providers.stream_openai_compat` drives all eight non-Anthropic backends (Gemini, Kimi, Qwen, Zhipu, DeepSeek, Ollama, LM Studio, custom) through the same `openai` SDK against different `base_url`s.
- **Tool-call delta reassembly** — The buffer-by-`index` loop at `providers.py:437-469` that stitches OpenAI's fragmented `tool_calls` chunks into whole calls and `json.loads` the assembled `function.arguments` (falling back to `{"_raw": ...}` on parse failure).
- **Tool-result coalescing** — `messages_to_anthropic` merges consecutive neutral `tool` rows into one `user` message containing multiple `tool_result` blocks (`providers.py:258-269`), required because Anthropic rejects consecutive same-role messages; the OpenAI-compat path does not coalesce.

## File → purpose lookup

| File | Purpose |
|------|---------|
| `nano_claude.py` | Entry point and REPL: argparse, slash commands, ANSI/markdown rendering, permission prompt, and the per-turn event-stream consumer that drives `agent.run`. |
| `agent.py` | The agentic core: `AgentState` plus `run(...)`, a generator that streams provider chunks, dispatches tool calls between turns, gates side-effecting tools through `PermissionRequest`, and emits the typed event protocol the REPL consumes. |
| `tool_registry.py` | The dispatch table: a module-global `Dict[str, ToolDef]` plus `register_tool` / `get_tool` / `get_tool_schemas` / `execute_tool` (which looks up the tool, runs it inside a try/except, and head-and-tail-truncates oversized output). |
| `tools.py` | Built-in tool implementations (`Read`, `Write`, `Edit`, `Bash`, `Glob`, `Grep`, `WebFetch`, `WebSearch`) plus their JSON schemas, a permission-gating `execute_tool` wrapper that delegates to the registry, and import-time side-effect registration of every built-in and the optional plug-ins (`memory.tools`, `multi_agent.tools`, `skill.tools`). |
| `providers.py` | Multi-model dispatch: a `PROVIDERS` registry (10 backends), neutral-message↔wire-format translators (`messages_to_anthropic`, `messages_to_openai`, `tools_to_openai`), two streaming adapters (`stream_anthropic` for the `anthropic` SDK, `stream_openai_compat` for everything else via the `openai` SDK), and a single `stream(...)` entry point that auto-detects provider from the model string and yields the `TextChunk` / `ThinkingChunk` / `AssistantTurn` events `agent.run` consumes. |
| `context.py` | System-prompt composer: a hand-maintained `SYSTEM_PROMPT_TEMPLATE` (persona, tool catalog, guidelines) interpolated with date/cwd/platform plus `get_git_info()` (branch + status + last 5 commits) and `get_claude_md()` (global `~/.claude/CLAUDE.md` plus the nearest project `CLAUDE.md` walking up from cwd), with `memory.get_memory_context()` appended; `build_system_prompt()` is the only public entry point and is called once per turn so cwd/git changes are reflected. |
| `config.py` | User settings persistence: owns `~/.nano_claude/` (config JSON, readline `HISTORY_FILE`, `SESSIONS_DIR`); `load_config()` overlays `config.json` on `DEFAULTS` with legacy `api_key` migration and `ANTHROPIC_API_KEY` env fallback; `save_config()`, `current_provider()`, `has_api_key()`, and `calc_cost()` are thin helpers that lazy-import `providers.py` to avoid an import cycle. |
| `memory/` | TODO |
