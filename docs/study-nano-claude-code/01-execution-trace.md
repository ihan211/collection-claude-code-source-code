# Execution trace: one prompt → one response

> Trace of `nano-claude-code/nano_claude.py` from REPL input to model output, citing every module touched.

`nano_claude.py` is the entry point. It is a presentation layer: argparse, ANSI/markdown printing, slash commands, readline, and the REPL loop. All real work — provider dispatch, tool execution, agentic looping — is delegated to in-house modules that are imported lazily (mostly inside functions) so cold start is fast and circular imports are avoided.

## In-house imports (Step 2 result)

The default grep in the plan only matches top-level imports; this file uses lazy `from X import Y` inside functions. The full list of in-house modules touched by the entry point is:

- `providers` — line 217 (`cmd_model`), line 580 (banner), line 716 (`main`)
- `config` — lines 242, 264, 285, 350, 372, 570, 715 (slash commands + REPL setup + `main`)
- `memory`, `memory.scan` — lines 404–405 (`cmd_memory`)
- `multi_agent.tools` — lines 434, 456 (`cmd_agents`, background notifications)
- `skill` — lines 483, 535, 667 (`cmd_skills`, `handle_slash`, REPL skill dispatch)
- `context` — line 571 (REPL setup, `build_system_prompt`)
- `agent` — line 572 (REPL setup, `run` + event types)

## Setup phase

What runs once when `python nano_claude.py [prompt]` is invoked. `main()` parses CLI args, then loads config and provider metadata, then hands off to `repl()`.

```python
# nano-claude-code/nano_claude.py:715-744
    from config import load_config, save_config, has_api_key
    from providers import detect_provider, PROVIDERS

    config = load_config()

    # Apply CLI overrides first (so key check uses the right provider)
    if args.model:
        config["model"] = args.model.replace(":", "/", 1)
    if args.accept_all:
        config["permission_mode"] = "accept-all"
    if args.verbose:
        config["verbose"] = True
    if args.thinking:
        config["thinking"] = True

    # Check API key for active provider (warn only, don't block local providers)
    if not has_api_key(config):
        pname = detect_provider(config["model"])
        prov  = PROVIDERS.get(pname, {})
        env   = prov.get("api_key_env", "")
        if env:   # local providers like ollama have no env key requirement
            warn(f"No API key found for provider '{pname}'. "
                 f"Set {env} or run: /config {pname}_api_key=YOUR_KEY")

    initial = " ".join(args.prompt) if args.prompt else None
    if args.print_mode and not initial:
        err("--print requires a prompt argument")
        sys.exit(1)

    repl(config, initial_prompt=initial)
```

`repl()` then performs one-time setup: load history file path from `config`, build the agent state, build the system prompt, and (in interactive mode) print the banner.

```python
# nano-claude-code/nano_claude.py:569-591
def repl(config: dict, initial_prompt: str = None):
    from config import HISTORY_FILE
    from context import build_system_prompt
    from agent import AgentState, run, TextChunk, ThinkingChunk, ToolStart, ToolEnd, TurnDone, PermissionRequest

    setup_readline(HISTORY_FILE)
    state = AgentState()
    verbose = config.get("verbose", False)

    # Banner
    if not initial_prompt:
        from providers import detect_provider
        model    = config["model"]
        pname    = detect_provider(model)
        model_clr = clr(model, "cyan", "bold")
        prov_clr  = clr(f"({pname})", "dim")
        pmode     = clr(config.get("permission_mode", "auto"), "yellow")
        print(clr("╭─ Nano Claude Code ──────────────────────────────╮", "dim"))
        print(clr("│  Model: ", "dim") + model_clr + " " + prov_clr)
        print(clr("│  Permissions: ", "dim") + pmode)
        print(clr("│  /model to switch provider · /help for commands │", "dim"))
        print(clr("╰──────────────────────────────────────────────────╯", "dim"))
        print()
```

`AgentState` (from `agent`) is the conversation accumulator — messages, turn count, token totals. `build_system_prompt` (from `context`) composes the system message that will be sent to the model on every turn.

## Per-turn loop

Each user submission goes through the `while True` loop in `repl()`. `_print_background_notifications` polls `multi_agent.tools` for completed background sub-agents, then `input()` reads the user line, then `handle_slash` either dispatches a `/command` (intercepted, no model call) or returns `False` so the line falls through to `run_query()`.

`run_query()` is the heart of the per-turn flow: rebuild the system prompt (so `/cwd` changes are reflected), then iterate `agent.run(...)` which is a generator yielding typed events.

```python
# nano-claude-code/nano_claude.py:605-633
        for event in run(user_input, state, config, system_prompt):
            if isinstance(event, TextChunk):
                stream_text(event.text)

            elif isinstance(event, ThinkingChunk):
                if verbose:
                    if not thinking_started:
                        print(clr("\n  [thinking]", "dim"))
                        thinking_started = True
                    stream_thinking(event.text, verbose)

            elif isinstance(event, ToolStart):
                flush_response()
                print_tool_start(event.name, event.inputs, verbose)

            elif isinstance(event, PermissionRequest):
                event.granted = ask_permission_interactive(event.description, config)

            elif isinstance(event, ToolEnd):
                print_tool_end(event.name, event.result, verbose)
                # Print prefix for next text
                print(clr("│ ", "dim"), end="", flush=True)

            elif isinstance(event, TurnDone):
                if verbose:
                    print(clr(
                        f"\n  [tokens: +{event.input_tokens} in / "
                        f"+{event.output_tokens} out]", "dim"
                    ))
```

The event stream is the contract between `nano_claude.py` (UI) and `agent.py` (engine). Five event types: `TextChunk` (model token text), `ThinkingChunk` (extended-thinking trace), `ToolStart`/`ToolEnd` (tool invocation lifecycle), `PermissionRequest` (synchronous gate — the UI mutates `event.granted` before returning control), and `TurnDone` (per-turn token accounting). `nano_claude.py` never decodes provider responses, never calls tool functions, and never builds the message list itself; it just pattern-matches events.

Slash-command path (also per-turn, but skips the model): `handle_slash` either runs a `cmd_*` handler from the `COMMANDS` dict or, on miss, calls `skill.find_skill()` and returns `(skill, args)` so the REPL can run the skill prompt as if the user had typed it.

## Modules touched (in order)

Walking startup → first turn → tool-and-skill paths, in execution order:

1. step 1 — `config.py` — load JSON config (model, keys, permission mode), provide `HISTORY_FILE` and `SESSIONS_DIR` paths, `calc_cost`, `has_api_key`.
2. step 2 — `providers.py` — `PROVIDERS` registry and `detect_provider` map a model string to an SDK adapter; used at startup for the API-key warning and banner.
3. step 3 — `context.py` — `build_system_prompt` composes the system message (env, cwd, memory manifest, skill list) sent on every turn.
4. step 4 — `agent.py` — `AgentState` holds messages/tokens; `run(...)` is the generator that drives the agentic loop and yields the event types `nano_claude.py` switches on.
5. step 5 — `tool_registry.py` — looked up inside `agent.run` to map a `tool_use` block to a Python callable (no direct import from the entry point, but the registry is the next hop after `agent.py`).
6. step 6 — `tools.py` — built-in tool implementations (`Read`, `Write`, `Edit`, `Bash`, `Glob`, `Grep`, etc.); invoked by `tool_registry` during a `ToolStart`/`ToolEnd` cycle.
7. step 7 — `memory/` (package: `memory/__init__.py`, `memory/scan.py`) — `search_memory`, `load_index`, `scan_all_memories`, `format_memory_manifest`, `memory_freshness_text`; touched by `/memory` and (transitively) by `context.build_system_prompt`.
8. step 8 — `skill.py` — `load_skills`, `find_skill`, `substitute_arguments`; touched by `/skills`, by slash-fallback skill matching in `handle_slash`, and by skill dispatch in the REPL.
9. step 9 — `multi_agent/tools.py` — `get_agent_manager` for `/agents` listing and the pre-prompt background-notification poll.

This order — config → providers → context → agent → tool_registry → tools → memory → skill → multi_agent — matches the default deep-dive sequence in the plan with one re-ordering: `config.py`/`providers.py` are touched before `agent.py` at startup, but the plan's deep-dive order (`agent.py → tool_registry.py → tools.py → providers.py → context.py → config.py → memory/`) is intentionally agent-first because the agent loop is the conceptual core. The trace confirms the default reading order is correct: skim `agent.py` first to understand the event contract, then unpack the modules it calls into.
