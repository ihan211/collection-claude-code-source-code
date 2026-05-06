# Agent loop

> Source: `nano-claude-code/agent.py`

## Purpose
The agentic core: a generator function `run(...)` that drives a multi-turn conversation against any provider, dispatches tool calls between turns, and emits a typed event stream (`TextChunk`, `ThinkingChunk`, `ToolStart`, `ToolEnd`, `PermissionRequest`, `TurnDone`) that the REPL consumes without ever decoding provider responses itself.

## Public surface

Inventory (from `grep -nE "^(class |def |async def )"`):

- `class AgentState` (line 23) — mutable session state: `messages`, `total_input_tokens`, `total_output_tokens`, `turn_count`.
- `class ToolStart` (line 32) — event: a tool is about to run; carries `name` + `inputs`.
- `class ToolEnd` (line 37) — event: tool finished; carries `name`, `result` string, `permitted` flag.
- `class TurnDone` (line 43) — event: one assistant turn completed; carries `input_tokens`, `output_tokens`.
- `class PermissionRequest` (line 47) — event with a mutable `granted` field; the REPL flips it before yielding control back.
- `def run(user_message, state, config, system_prompt, depth=0, cancel_check=None) -> Generator` (line 55) — the agent loop; all the above plus `TextChunk`/`ThinkingChunk` flow through it.
- `def _check_permission(tc, config) -> bool` (line 150) — private; resolves `permission_mode` (`auto` / `accept-all` / `manual`) per tool call.
- `def _permission_desc(tc) -> str` (line 168) — private; formats the human-readable string shown in a `PermissionRequest`.

`__all__` (line 15) re-exports `AgentState`, `run`, `TextChunk`, `ThinkingChunk`, `ToolStart`, `ToolEnd`, `TurnDone`, `PermissionRequest` — note `TextChunk` and `ThinkingChunk` are re-exported from `providers` so callers only need to import `agent`.

## Key data structures

**`AgentState`** (`nano-claude-code/agent.py:22-28`) — the conversation accumulator. `messages` is a list of dicts in a *neutral, provider-independent* shape: `{"role": "user"|"assistant"|"tool", "content": ..., "tool_calls"?: [...], "tool_call_id"?: ..., "name"?: ...}`. `providers.stream` translates this neutral shape into each SDK's wire format. Token counters and `turn_count` accumulate across the whole REPL session, not per call to `run`.

**Event dataclasses** (`nano-claude-code/agent.py:31-50`) — four event dataclasses (`ToolStart`, `ToolEnd`, `TurnDone`, `PermissionRequest`) defined here, plus `TextChunk` / `ThinkingChunk` re-exported from `providers.py` (see line 21 above), together form the six-event contract with the REPL. `PermissionRequest` is the only one that flows in *both* directions: `agent.run` yields it with `granted=False`, the UI sets `granted=True` synchronously, then `run` reads it back. All other events are read-only outputs.

**Neutral message dict** — not a class, but the load-bearing invariant. An `assistant` row always has `content` (text) and `tool_calls` (list, possibly empty). A `tool` row always has `tool_call_id`, `name`, and `content` (the result string). User rows carry only `content`. This is what lets one loop drive Anthropic, OpenAI, and Ollama with no provider-specific code in `agent.py`.

## How it works

The loop runs until the model produces a turn with no tool calls (or `cancel_check` fires). Each iteration: maybe-compact, stream one assistant turn, record it, dispatch any tool calls, repeat.

```python
# nano-claude-code/agent.py:78-101
    while True:
        if cancel_check and cancel_check():
            return
        state.turn_count += 1
        assistant_turn: AssistantTurn | None = None

        # Compact context if approaching window limit
        maybe_compact(state, config)

        # Stream from provider (auto-detected from model name)
        for event in stream(
            model=config["model"],
            system=system_prompt,
            messages=state.messages,
            tool_schemas=get_tool_schemas(),
            config=config,
        ):
            if isinstance(event, (TextChunk, ThinkingChunk)):
                yield event
            elif isinstance(event, AssistantTurn):
                assistant_turn = event

        if assistant_turn is None:
            break
```

Two kinds of events come back from `providers.stream`: streaming chunks (forwarded to the caller verbatim) and a single terminal `AssistantTurn` summary that aggregates the whole turn's text + tool_calls + token counts. After the inner `for` exits, the loop pivots to bookkeeping and tool dispatch.

```python
# nano-claude-code/agent.py:103-119
        # Record assistant turn in neutral format
        state.messages.append({
            "role":       "assistant",
            "content":    assistant_turn.text,
            "tool_calls": assistant_turn.tool_calls,
        })

        state.total_input_tokens  += assistant_turn.in_tokens
        state.total_output_tokens += assistant_turn.out_tokens
        yield TurnDone(assistant_turn.in_tokens, assistant_turn.out_tokens)

        if not assistant_turn.tool_calls:
            break   # No tools → conversation turn complete

        # ── Execute tools ────────────────────────────────────────────────
        for tc in assistant_turn.tool_calls:
            yield ToolStart(tc["name"], tc["input"])
```

`TurnDone` is yielded *before* the no-tools break so the UI always sees per-turn token accounting, even on the final turn. Tool dispatch is sequential (no parallelism) and gated by `_check_permission`. The mutable-event handshake is the clever bit:

```python
# nano-claude-code/agent.py:121-145
            # Permission gate
            permitted = _check_permission(tc, config)
            if not permitted:
                req = PermissionRequest(description=_permission_desc(tc))
                yield req
                permitted = req.granted

            if not permitted:
                result = "Denied: user rejected this operation"
            else:
                result = execute_tool(
                    tc["name"], tc["input"],
                    permission_mode="accept-all",  # already gate-checked above
                    config=config,
                )

            yield ToolEnd(tc["name"], result, permitted)

            # Append tool result in neutral format
            state.messages.append({
                "role":         "tool",
                "tool_call_id": tc["id"],
                "name":         tc["name"],
                "content":      result,
            })
```

The generator yields a `PermissionRequest`, the REPL mutates `req.granted` in place (see `01-execution-trace.md`'s "Per-turn loop" excerpt), control returns here, and the loop reads the now-mutated field. A denial appends a synthetic `"Denied: ..."` string as the tool result so the next turn sees it as normal context. After all tool results are appended, control flows back to the top of `while True` and the model gets another turn with the new tool messages.

## Connections
- Calls into: `tool_registry.get_tool_schemas`, `tools.execute_tool`, `tools` (imported as `_tools_init` purely for its registration side-effects, line 10), `providers.stream` / `AssistantTurn` / `TextChunk` / `ThinkingChunk` / `detect_provider`, `compaction.maybe_compact`.
- Called by: `nano-claude-code/nano_claude.py` (verified — line 572: `from agent import AgentState, run, TextChunk, ThinkingChunk, ToolStart, ToolEnd, TurnDone, PermissionRequest`). Also called recursively by `nano-claude-code/multi_agent/subagent.py:264-265` — the `Agent` tool registered via `nano-claude-code/tools.py:459`; the `_depth` and `_system_prompt` injected into `config` at `agent.py:76` are the breadcrumbs for sub-agent nesting.
- Cross-ref: trace step #4 in `01-execution-trace.md` ("Modules touched (in order)").

## Surprises / gotchas

- **`import tools as _tools_init`** (line 10) is a side-effect import — `tools.py` registers built-in tools into `tool_registry` at import time, and `agent.py` only ever uses `tools.execute_tool` (imported separately on line 9). Removing the underscore-aliased import would silently break tool dispatch even though linters would flag it as unused.
- **`detect_provider` is imported but never used** in this file (line 11). It's pulled in alongside the event types and harmless, but a lint pass would flag it.
- **Mutable event objects.** `PermissionRequest.granted` is the only field anywhere in the codebase that the REPL is *expected* to mutate while the generator is suspended. This is a clever way to keep `run` synchronous-looking without callbacks, but it means you can't safely buffer events — the REPL has to handle each `PermissionRequest` before resuming iteration.
- **`config` is shallow-copied per call** (line 76: `config = {**config, ...}`) so injecting `_depth` and `_system_prompt` doesn't pollute the caller's dict, but nested mutable values inside `config` would still be shared.
- **The deny path still yields `ToolEnd` with `permitted=False`** (line 137) and appends a tool message — the model always gets a result for every tool call it requested, even denied ones, so the conversation history stays well-formed.
- **`turn_count` is incremented before the cancel check returns** would have been a bug, but the cancel check runs *first* (line 79–80) so a cancelled iteration doesn't bump the counter. Worth noting because it's the kind of off-by-one that's easy to introduce when refactoring.
