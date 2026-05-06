# Providers

> Source: `nano-claude-code/providers.py`

## Purpose

Multi-model dispatch. `agent.run` calls `providers.stream(model, system, messages, tool_schemas, config)` and gets back a single typed event stream regardless of which SDK is talking to which API. The module owns three things: a registry of provider metadata (`PROVIDERS`), translation functions between a neutral message dict and each wire format (`messages_to_anthropic`, `messages_to_openai`, `tools_to_openai`), and two streaming adapters (`stream_anthropic`, `stream_openai_compat`) that both yield the same `TextChunk | ThinkingChunk | AssistantTurn` sequence. Everything else — model-string auto-detection, API-key resolution, cost calculation — falls out of the registry.

## Public surface

Inventory (from `grep -nE "^(class |def |async def )" nano-claude-code/providers.py`):

- `def detect_provider(model: str) -> str` (line 169) — `"claude-..." → "anthropic"`, `"ollama/foo" → "ollama"`; falls back to `"openai"`.
- `def bare_model(model: str) -> str` (line 180) — strips the `provider/` prefix.
- `def get_api_key(provider_name: str, config: dict) -> str` (line 185) — config dict → env var → hardcoded fallback (for local providers).
- `def calc_cost(model: str, in_tok: int, out_tok: int) -> float` (line 200) — looks up `(input_$/M, output_$/M)` in `COSTS`, returns dollars.
- `def tools_to_openai(tool_schemas: list) -> list` (line 207) — Anthropic-style `{name, description, input_schema}` → OpenAI `{type: "function", function: {...}}`.
- `def messages_to_anthropic(messages: list) -> list` (line 231) — neutral → Anthropic content-blocks; coalesces consecutive `tool` rows into one `user` message.
- `def messages_to_openai(messages: list) -> list` (line 277) — neutral → OpenAI/`tool_calls` shape; arguments JSON-encoded.
- `class TextChunk` (line 318), `class ThinkingChunk` (line 321), `class AssistantTurn` (line 324) — the three event types every adapter yields. `TextChunk` and `ThinkingChunk` are re-exported by `agent.py`.
- `def stream_anthropic(...)` (line 333) — streams via the `anthropic` SDK, parses `content_block_delta` events.
- `def stream_openai_compat(...)` (line 389) — streams via the `openai` SDK against any OpenAI-compatible endpoint; assembles fragmented `tool_calls` deltas by index.
- `def stream(model, system, messages, tool_schemas, config) -> Generator` (line 474) — the unified entry point `agent.run` calls; auto-routes on `prov["type"]`.

The module-level `PROVIDERS` dict (line 28) and `COSTS` dict (line 129) are also part of the surface — `nano_claude.py` imports `PROVIDERS` for the banner and the API-key warning.

## Key data structures

**`PROVIDERS` registry** (`nano-claude-code/providers.py:28-126`) — one entry per supported provider. Each entry has a `type` field that is either `"anthropic"` or `"openai"`; `stream` branches on this. OpenAI-typed entries also carry a `base_url` so DashScope, Moonshot, Zhipu, DeepSeek, Ollama, and LM Studio all reuse `stream_openai_compat` with a different host. Local providers (`ollama`, `lmstudio`) set `api_key_env: None` and a hardcoded `api_key` placeholder; `custom` leaves `base_url: None` so it can be filled from config or `CUSTOM_BASE_URL` env at call time.

**Neutral message shape** — declared in the comment at `nano-claude-code/providers.py:222-229`: `{"role": "user"|"assistant"|"tool", "content": ..., "tool_calls"?, "tool_call_id"?, "name"?}`. This is the format `agent.py` writes into `state.messages`; the two `messages_to_*` functions are the only code that knows the wire formats.

**Tool-call representation across providers.** Internally a tool call is always `{"id": str, "name": str, "input": dict}`. On the way out: Anthropic gets a `tool_use` content block with `id`/`name`/`input` (line 248-254); OpenAI gets `tool_calls[]` with `function.arguments` JSON-encoded (line 290-303). On the way back: Anthropic delivers `tool_use` blocks whole (line 374-380); OpenAI delivers them as fragmented deltas keyed by `index` that have to be reassembled and `json.loads`'d (line 437-469). A malformed JSON arguments payload becomes `{"_raw": v["args"]}` rather than crashing — see line 463-465.

**Event types.** `TextChunk(text)` (line 318) and `ThinkingChunk(text)` (line 321) are streamed mid-turn. `AssistantTurn(text, tool_calls, in_tokens, out_tokens)` (line 324-330) is the terminal summary `agent.py` consumes to record the turn.

## How it works

### The abstraction

There is no base class or `Protocol`. The "interface" is a duck-typed generator contract: anything that yields zero or more `TextChunk`/`ThinkingChunk` objects followed by exactly one `AssistantTurn` is a valid provider. `stream(...)` is the single dispatch point that picks an adapter by registry lookup and delegates with `yield from`.

```python
# nano-claude-code/providers.py:474-507 (abridged)
def stream(model, system, messages, tool_schemas, config) -> Generator:
    """
    Unified streaming entry point.
    Auto-detects provider from model string.
    Yields: TextChunk | ThinkingChunk | AssistantTurn
    """
    provider_name = detect_provider(model)
    model_name    = bare_model(model)
    prov          = PROVIDERS.get(provider_name, PROVIDERS["openai"])
    api_key       = get_api_key(provider_name, config)

    if prov["type"] == "anthropic":
        yield from stream_anthropic(api_key, model_name, system, messages, tool_schemas, config)
    else:
        import os as _os
        if provider_name == "custom":
            base_url = (config.get("custom_base_url")
                        or _os.environ.get("CUSTOM_BASE_URL", ""))
            if not base_url:
                raise ValueError("custom provider requires a base_url. ...")
        else:
            base_url = prov.get("base_url", "https://api.openai.com/v1")
        yield from stream_openai_compat(
            api_key, base_url, model_name, system, messages, tool_schemas, config
        )
```

The branching is binary because every non-Anthropic entry in `PROVIDERS` has `type: "openai"` — OpenAI's chat-completions wire format is the lingua franca for the eight other backends, including local Ollama and LM Studio. Adding a new OpenAI-compatible provider is a registry edit, not a code change.

### One concrete provider

The Anthropic adapter is the simpler of the two because the SDK already gives well-typed events. Translation is done at the edges (`messages_to_anthropic` going in, `final.content` blocks coming out), and the streaming loop just demuxes `text_delta` vs `thinking_delta`.

```python
# nano-claude-code/providers.py:333-386 (abridged)
def stream_anthropic(api_key, model, system, messages, tool_schemas, config):
    import anthropic as _ant
    client = _ant.Anthropic(api_key=api_key)
    kwargs = {"model": model, "max_tokens": config.get("max_tokens", 8192),
              "system": system, "messages": messages_to_anthropic(messages),
              "tools": tool_schemas}
    if config.get("thinking"):
        kwargs["thinking"] = {"type": "enabled",
                              "budget_tokens": config.get("thinking_budget", 10000)}
    tool_calls, text = [], ""
    with client.messages.stream(**kwargs) as stream:
        for event in stream:
            etype = getattr(event, "type", None)
            if etype == "content_block_delta":
                delta = event.delta
                dtype = getattr(delta, "type", None)
                if dtype == "text_delta":
                    text += delta.text
                    yield TextChunk(delta.text)
                elif dtype == "thinking_delta":
                    yield ThinkingChunk(delta.thinking)
        final = stream.get_final_message()
        for block in final.content:
            if block.type == "tool_use":
                tool_calls.append({"id": block.id, "name": block.name, "input": block.input})
        yield AssistantTurn(text, tool_calls,
                            final.usage.input_tokens, final.usage.output_tokens)
```

Tool schemas are passed through unchanged because the agent already authors them in Anthropic shape (`name`/`description`/`input_schema`). `tools_to_openai` only runs in the other branch. The `thinking` block is wired in here because only Anthropic exposes extended thinking through its API; the OpenAI path silently ignores `config["thinking"]`.

### Cross-provider differences

- **Auth.** Anthropic uses the `anthropic` SDK with `ANTHROPIC_API_KEY`. Everyone else uses the `openai` SDK with the provider-specific env var listed in `PROVIDERS[name]["api_key_env"]`. Ollama and LM Studio hardcode placeholder strings (`"ollama"`, `"lm-studio"`) because their local servers don't validate keys.
- **Base URL.** Anthropic has no `base_url` (the SDK knows it). OpenAI-compat providers set one in the registry; `custom` reads it at call time from `config["custom_base_url"]` or `CUSTOM_BASE_URL`.
- **Message format.** Anthropic puts assistant text and `tool_use` together as a list of content blocks under one `assistant` message, and tool *results* go under a `user` message as `tool_result` blocks. OpenAI uses separate `assistant` / `tool` rows, with `tool_calls[]` carrying JSON-stringified `function.arguments`.
- **Tool-result coalescing.** `messages_to_anthropic` merges consecutive neutral `tool` rows into one `user` message (loop at line 258-269). `messages_to_openai` keeps them as separate `tool` rows.
- **Tool-call delivery during streaming.** Anthropic ships `tool_use` blocks whole in `stream.get_final_message()`. OpenAI streams `tool_calls` as fragmented deltas keyed by `index`; the adapter buffers them in `tool_buf` and `json.loads` the assembled args at the end.
- **Tool-choice / `tools` opt-out.** OpenAI path sends `tool_choice: "auto"` and supports `config["disable_tool_choice"]` (for vLLM without `--enable-auto-tool-choice`) and `config["no_tools"]` (line 409-413). Anthropic path always sends tools.
- **Extended thinking.** Anthropic-only (line 352-356). The OpenAI path passes through Gemini's `thought_signature` via an `extra_content` field on tool calls (line 449-452, 467-468), but doesn't surface thinking deltas.
- **Usage accounting.** Anthropic returns `final.usage.{input,output}_tokens` in one place. OpenAI-compat adapters have to scan every chunk because some providers send a usage-only chunk last with `chunk.choices == []` (line 423-428).

## Connections

- Calls into: `anthropic` SDK (lazy import at line 342) and `openai` SDK (lazy import at line 399). Both imports are inside the streaming functions so a user with only an Anthropic key never imports `openai` and vice versa. No HTTP client of its own — both SDKs handle TLS, retries, SSE parsing.
- Called by: `nano-claude-code/agent.py` (verified — `from providers import stream, AssistantTurn, TextChunk, ThinkingChunk, detect_provider` near the top of `agent.py`; `agent.run` invokes `stream(...)` once per turn — see the excerpt at `02-agent-loop.md` "How it works"). `nano-claude-code/nano_claude.py` also imports `PROVIDERS` and `detect_provider` for the banner and the API-key warning (see `01-execution-trace.md` excerpt at lines 23-55). `config.calc_cost` is a thin wrapper around `providers.calc_cost`.
- Cross-ref: trace step #2 in `01-execution-trace.md` ("Modules touched (in order)").

## Surprises / gotchas

- **No base class, no `Protocol`.** The adapter contract is implicit: yield `TextChunk`/`ThinkingChunk`, then exactly one `AssistantTurn`. A new provider that forgets the terminal `AssistantTurn` will silently break `agent.run` — it'll exit the inner `for` with `assistant_turn = None` and break out of the outer loop with no error.
- **Eight of ten providers share one adapter.** The "abstraction" is mostly the OpenAI wire format winning. Adding Mistral/Cohere/whoever-next is a `PROVIDERS` registry edit; only Anthropic is special because of `tool_use` content blocks and extended thinking.
- **Tool-result coalescing is required by Anthropic, not optional.** `messages_to_anthropic` (line 258-269) merges adjacent `tool` rows into a single `user` message with multiple `tool_result` blocks because Anthropic rejects consecutive `user` messages. The OpenAI-compat path does not coalesce. If you swap the two without realizing, you will get a 400 from Anthropic.
- **Streaming tool-call args can be invalid JSON.** OpenAI-compat path catches `JSONDecodeError` and stores `{"_raw": v["args"]}` (line 463-465) so the agent loop doesn't crash; the tool will then likely fail on schema validation, which is a recoverable error the model can self-correct from.
- **`detect_provider` falls through to `"openai"`** (line 177). A typo'd model name silently routes to OpenAI rather than erroring. The auth check in `nano_claude.py` may then warn about a missing `OPENAI_API_KEY` even though the user meant Claude.
- **`get_api_key` returns `""` on miss, not `None`** (line 185-197). `stream_openai_compat` then passes `api_key or "dummy"` (line 400) so local providers without a key still work — an intentional choice that doubles as a footgun if you mistype `OPENAI_API_KEY`: you get cryptic 401s rather than "no key set".
- **Lazy SDK imports.** Both `import anthropic` (line 342) and `from openai import OpenAI` (line 399) are inside the streaming functions. This keeps cold-start fast and lets the package import even if only one SDK is installed — but a missing SDK won't be caught until the first turn.
- **Cost table is incomplete.** `COSTS` (line 129-147) lists fewer models than `PROVIDERS` enumerates; `calc_cost` defaults to `(0.0, 0.0)` for unknowns (line 201) so unrecognized models report $0, not an error.
