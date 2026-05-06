# Nano Claude Code — Overview

> Written last. Summarizes the system after every deep-dive is done.

## One-paragraph mental model

Nano Claude Code is a thin REPL wrapped around a provider-agnostic agent loop. `nano_claude.py` is a presentation layer (argparse, ANSI printing, slash commands, readline) that delegates all real work to `agent.run(...)`, a generator yielding a six-event stream (`TextChunk`, `ThinkingChunk`, `ToolStart`, `ToolEnd`, `PermissionRequest`, `TurnDone`). The agent loops "stream one turn → dispatch tool calls → repeat" until the model emits no tool calls. Tool calls go through `tool_registry.py` (a module-global dict of `ToolDef` records) and land in `tools.py` implementations. Provider dispatch is `providers.py`, which translates a neutral message dict into Anthropic or OpenAI-compatible wire formats. The system prompt is rebuilt every turn by `context.py` (env + cwd + git + `CLAUDE.md` + memory manifest), `config.py` owns `~/.nano_claude/`, and `memory/` is a markdown-on-disk store whose index appears in the system prompt.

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
    context --> config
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
