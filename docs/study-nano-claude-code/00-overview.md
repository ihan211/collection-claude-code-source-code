# Nano Claude Code — Overview

> Written last. Summarizes the system after every deep-dive is done.

## One-paragraph mental model

Nano Claude Code is a thin REPL wrapped around a provider-agnostic agent loop. `nano_claude.py` is a presentation layer (argparse, ANSI printing, slash commands, readline) that delegates all real work to `agent.run(...)`, a generator yielding a six-event stream (`TextChunk`, `ThinkingChunk`, `ToolStart`, `ToolEnd`, `PermissionRequest`, `TurnDone`). The agent loops "stream one turn → dispatch tool calls → repeat" until the model emits no tool calls. Tool calls go through `tool_registry.py` (a module-global dict of `ToolDef` records) and land in `tools.py` implementations. Provider dispatch is `providers.py`, which translates a neutral message dict into Anthropic or OpenAI-compatible wire formats. The system prompt is rebuilt every turn by `context.py` (env + cwd + git + `CLAUDE.md` + memory manifest), `config.py` owns `~/.nano_claude/`, and `memory/` is a markdown-on-disk store whose index appears in the system prompt.

## Headline insights

- **Event stream is the API boundary.** `nano_claude.py` never decodes provider responses or calls tool functions — it only pattern-matches on the six events `agent.run` yields. Swap the REPL for a web UI and the engine doesn't notice.
- **Two abstractions, one neutral dict.** `AgentState.messages` is a provider-agnostic shape; `providers.messages_to_anthropic` / `messages_to_openai` translate at the wire edge. Eight of ten providers share one OpenAI-compatible adapter — adding a backend is a `PROVIDERS` registry edit.
- **Tools register at import time.** Importing `tools.py` runs `_register_builtins()` and side-effect imports of `memory.tools`, `multi_agent.tools`, `skill.tools` — the central `_registry` dict in `tool_registry.py` is populated before `agent.run` is ever called.
- **Permission gating is a mutable event handshake.** `agent.run` yields a `PermissionRequest` with `granted=False`, the REPL flips the field synchronously, control returns, and the loop reads the now-mutated value — no callbacks, no async.
- **Memory is markdown-on-disk, not a database.** Two scopes (`~/.nano_claude/memory/` user, `<cwd>/.nano_claude/memory/` project), one `<slug>.md` per entry with YAML frontmatter, an auto-rebuilt `MEMORY.md` index per scope. The model sees only the index in the system prompt; bodies require a `MemorySearch` call.
- **System prompt is recomposed every turn.** `context.build_system_prompt()` re-reads cwd, git status, `CLAUDE.md`, and the memory manifest on every user input, so a `/cwd` change or a fresh commit is reflected on the next request without restarting.

## Module map

```mermaid
flowchart TD
    cli[nano_claude.py] --> config[config.py]
    cli --> providers[providers.py]
    cli --> context[context.py]
    cli --> agent[agent.py]
    cli --> memory[memory/]
    agent --> providers
    agent --> registry[tool_registry.py]
    agent --> tools[tools.py]
    registry --> tools
    tools --> registry
    tools -.imports.-> memory
    context --> memory
    config -.lazy.-> providers
    memory --> registry
```

## What to read first

1. `01-execution-trace.md` — entry-point trace; shows how `nano_claude.py` hands off to the engine and which modules are touched in what order.
2. `02-agent-loop.md` — the event-stream contract and the `while True` turn loop in `agent.run`; once you grok this, every other module is "what plugs into the loop".
3. `03-tools.md` — `tool_registry.py` + `tools.py`; the dispatch dict and the eight built-in tools the agent calls between turns.
4. `04-providers.md` — how the neutral message dict becomes Anthropic or OpenAI-compatible wire format; the `PROVIDERS` registry and the `stream(...)` adapter.
5. `05-context.md` — `context.py` (system-prompt composer) plus `config.py` (the `~/.nano_claude/` persistence layer the REPL and agent share).
6. `06-memory.md` — the markdown-on-disk memory store and the `MemorySave`/`MemorySearch` tools that surface it back into the agent loop.
