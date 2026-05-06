# Context

> Source: `nano-claude-code/context.py + nano-claude-code/config.py`

## Purpose

`context.py` builds the **system prompt** that gets sent to the model on every turn. It is a small composer: a hard-coded `SYSTEM_PROMPT_TEMPLATE` (the persona, tool catalog, and authoring guidelines) interpolated with environmental context — current date, working directory, platform, git branch/status/log, and any `CLAUDE.md` files found by walking up from cwd plus `~/.claude/CLAUDE.md`. It then appends the persistent memory manifest from `memory.get_memory_context()`. The output is one string; nothing per-conversation.

`config.py` is the persistence layer for user settings. It owns the `~/.nano_claude/` directory (config JSON, REPL history, sessions), seeds a `DEFAULTS` dict (model name, token limits, permission mode, agent depth caps), merges `~/.nano_claude/config.json` over those defaults on `load_config()`, and exposes a couple of provider-aware helpers (`current_provider`, `has_api_key`, `calc_cost`) that re-export through `providers.py`. The two files are documented together because they are the small support modules used by the agent loop: `context.py` produces the `system_prompt` argument and `config.py` produces the `config` dict that `agent.run(...)` takes alongside `state` (see `02-agent-loop.md`, "How it works").

## Public surface

Inventory (from `grep -nE "^(class |def |async def )"`):

```
nano-claude-code/context.py:68:def get_git_info() -> str:
nano-claude-code/context.py:91:def get_claude_md() -> str:
nano-claude-code/context.py:123:def build_system_prompt() -> str:
nano-claude-code/config.py:33:def load_config() -> dict:
nano-claude-code/config.py:51:def save_config(cfg: dict):
nano-claude-code/config.py:57:def current_provider(cfg: dict) -> str:
nano-claude-code/config.py:62:def has_api_key(cfg: dict) -> bool:
nano-claude-code/config.py:70:def calc_cost(model: str, in_tokens: int, out_tokens: int) -> float:
```

### context.py

- `SYSTEM_PROMPT_TEMPLATE` (line 9) — module-level f-string template with five `{date}`, `{cwd}`, `{platform}`, `{git_info}`, `{claude_md}` slots; the bulk of the file (lines 9-65) is the static persona + tool catalog + guidelines text.
- `get_git_info()` (line 68) — shells out to `git rev-parse`/`git status --short`/`git log --oneline -5`; returns `""` on any error so non-git directories degrade silently.
- `get_claude_md()` (line 91) — reads `~/.claude/CLAUDE.md` (global) and the nearest `CLAUDE.md` walking up from cwd (project, max 10 parents); concatenates with `[Global …]` / `[Project …]` headers.
- `build_system_prompt()` (line 123) — the only function the rest of the codebase calls; composes the template and appends `memory.get_memory_context()` if non-empty.

### config.py

- Path constants (lines 6-9): `CONFIG_DIR` = `~/.nano_claude`, `CONFIG_FILE` = `config.json`, `HISTORY_FILE` = `input_history.txt`, `SESSIONS_DIR` = `sessions/`. Imported directly by `nano_claude.py` for readline setup (`HISTORY_FILE`, line 570) and `/save`/`/load` (`SESSIONS_DIR`, lines 264, 285).
- `DEFAULTS` (line 11) — the seed config dict; nine keys plus seven commented-out per-provider API key slots.
- `load_config()` (line 33) — creates `CONFIG_DIR` and `SESSIONS_DIR`, copies `DEFAULTS`, overlays `config.json`, normalizes legacy `api_key` → `anthropic_api_key`, and falls back to `ANTHROPIC_API_KEY` env var.
- `save_config(cfg)` (line 51) — writes the dict back to `config.json` with `indent=2`.
- `current_provider(cfg)` (line 57) — thin wrapper that lazy-imports `providers.detect_provider` against `cfg["model"]`.
- `has_api_key(cfg)` (line 62) — returns True iff `providers.get_api_key(provider, cfg)` finds a non-empty key for the active provider.
- `calc_cost(model, in_tokens, out_tokens)` (line 70) — re-exports `providers.calc_cost` so the REPL doesn't need to import `providers` for `/cost`.

## Key data structures

**System prompt template** (`nano-claude-code/context.py:9-65`) — a triple-quoted string with five interpolation slots. Static content: the agent persona ("Nano Claude Code… UC Berkeley"), a tool catalog grouped into File & Shell / Multi-Agent / Memory / Skills (the catalog text is hand-maintained — it does not introspect `tool_registry.py`), and seven hard-coded behavior guidelines ("Be concise", "Prefer editing existing files", "absolute paths"). The rendered prompt is *one* string passed as the `system` argument to `providers.stream(...)`; there is no per-message system role.

**Config dict shape** (`nano-claude-code/config.py:11-30`) — flat `dict[str, Any]`. Defaults: `model="claude-opus-4-6"`, `max_tokens=8192`, `permission_mode="auto"` (one of `auto` / `accept-all` / `manual`), `verbose=False`, `thinking=False`, `thinking_budget=10000`, `custom_base_url=""`, `max_tool_output=32000`, `max_agent_depth=3`, `max_concurrent_agents=3`. Per-provider API keys (`anthropic_api_key`, `openai_api_key`, `gemini_api_key`, `kimi_api_key`, `qwen_api_key`, `zhipu_api_key`, `deepseek_api_key`) are documented in commented-out lines and only appear in the dict if the user wrote them via `/config` or hand-edited `config.json`. CLI flags (`--model`, `--accept-all`, `--verbose`, `--thinking`) overlay this dict in `main()` *after* `load_config()` but before `repl()` (see `01-execution-trace.md`, lines 24-55). The agent loop also injects two underscore-prefixed runtime keys — `_depth` and `_system_prompt` — via shallow copy at `agent.py:76`.

## How it works

### Conversation context (context.py)

`build_system_prompt()` is called twice per session: once at REPL setup (line 598 of `nano_claude.py`, before the first turn) and once at the top of `run_query()` for every subsequent user input, so a `/cwd` change or a new `git commit` between turns is reflected on the next request without restarting.

```python
# nano-claude-code/context.py:123-135
def build_system_prompt() -> str:
    import platform
    prompt = SYSTEM_PROMPT_TEMPLATE.format(
        date=datetime.now().strftime("%Y-%m-%d %A"),
        cwd=str(Path.cwd()),
        platform=platform.system(),
        git_info=get_git_info(),
        claude_md=get_claude_md(),
    )
    memory_ctx = get_memory_context()
    if memory_ctx:
        prompt += f"\n\n# Memory\nYour persistent memories:\n{memory_ctx}\n"
    return prompt
```

There is no conversation context to "accumulate or read back" inside this module — that role belongs to `AgentState.messages` in `agent.py` (see `02-agent-loop.md`, "Key data structures"). `context.py` is stateless: every call re-reads cwd, re-shells out to git, re-walks for `CLAUDE.md`, and re-loads the memory manifest. The CLAUDE.md walker is the most subtle part:

```python
# nano-claude-code/context.py:103-120
    # Project CLAUDE.md (walk up from cwd)
    p = Path.cwd()
    for _ in range(10):
        candidate = p / "CLAUDE.md"
        if candidate.exists():
            try:
                content_parts.append(f"[Project CLAUDE.md: {candidate}]\n{candidate.read_text()}")
            except Exception:
                pass
            break
        parent = p.parent
        if parent == p:
            break
        p = parent

    if not content_parts:
        return ""
    return "\n# Memory / CLAUDE.md\n" + "\n\n".join(content_parts) + "\n"
```

Note the early `break` after the *first* hit — only the nearest `CLAUDE.md` is included, not the chain. The 10-iteration cap is also a guard against pathological symlink loops; on a normal filesystem the `parent == p` root check terminates first.

### Configuration (config.py)

`load_config()` defines a deterministic precedence: `DEFAULTS` → `config.json` overlay → legacy-key normalization → `ANTHROPIC_API_KEY` env fallback (only if the dict still lacks an Anthropic key). CLI flags applied later in `main()` overlay the result.

```python
# nano-claude-code/config.py:33-48
def load_config() -> dict:
    CONFIG_DIR.mkdir(exist_ok=True)
    SESSIONS_DIR.mkdir(exist_ok=True)
    cfg = dict(DEFAULTS)
    if CONFIG_FILE.exists():
        try:
            cfg.update(json.loads(CONFIG_FILE.read_text()))
        except Exception:
            pass
    # Backward-compat: legacy single api_key → anthropic_api_key
    if cfg.get("api_key") and not cfg.get("anthropic_api_key"):
        cfg["anthropic_api_key"] = cfg.pop("api_key")
    # Also accept ANTHROPIC_API_KEY env for backward-compat
    if not cfg.get("anthropic_api_key"):
        cfg["anthropic_api_key"] = os.environ.get("ANTHROPIC_API_KEY", "")
    return cfg
```

The full effective precedence (highest wins) is therefore: **CLI flag → `config.json` → `DEFAULTS`**, with one wrinkle: the Anthropic key is also pulled from `ANTHROPIC_API_KEY` env when the file/defaults are empty (other providers' env vars are resolved later inside `providers.get_api_key`, called via `has_api_key`). A malformed `config.json` is silently swallowed by the bare `except Exception` and the user keeps the defaults — quiet but recoverable.

## Connections

- Calls into:
  - `context.py` → `memory.get_memory_context` (line 7); shells out to `git` via `subprocess`; reads `~/.claude/CLAUDE.md` and the nearest project `CLAUDE.md`.
  - `config.py` → `providers.detect_provider` (line 58, lazy), `providers.get_api_key` (line 64, lazy), `providers.calc_cost` (line 71, lazy). All three are imported inside the function body to avoid a top-level `providers` ↔ `config` cycle.
- Called by:
  - `context.build_system_prompt` — `nano-claude-code/nano_claude.py:571,598` (REPL setup + `run_query`); `nano-claude-code/demo.py:16,28`; recursively via `multi_agent/subagent.py` when a sub-agent inherits a fresh prompt.
  - `config.load_config` — `nano-claude-code/nano_claude.py:715-718`; `nano-claude-code/demo.py:15,20`.
  - `config.save_config` — `nano-claude-code/nano_claude.py:237-238, 242-255, 372-383` (slash commands `/model`, `/config`, `/permission-mode`).
  - `config.HISTORY_FILE` — `nano_claude.py:570,574` (readline).
  - `config.SESSIONS_DIR` — `nano_claude.py:264,266,285,288,297` (`/save`, `/load`).
  - `config.has_api_key` — `nano_claude.py:715,731` (startup warning).
  - `config.calc_cost` — `nano_claude.py:350-351` (`/cost`).
- Cross-ref: trace step #1 (`config.py`) and trace step #3 (`context.py`) in `01-execution-trace.md` ("Modules touched (in order)").

## Surprises / gotchas

- **Tool catalog is hand-maintained text, not introspected.** Lines 14-44 of `context.py` list the tools and their flags as prose. If you add a new tool to `tool_registry.py` and forget to update `SYSTEM_PROMPT_TEMPLATE`, the model still gets the JSON schema (via `get_tool_schemas()`) but loses the human-readable hint — the call site in `agent.py:91` is the actual source of tool availability.
- **`get_git_info` swallows every exception.** A repo in a weird state (detached HEAD, corrupt index, no commits yet) just returns `""`; the system prompt simply omits the git block. Useful when running outside a repo, but it can mask broken setups.
- **Only the nearest `CLAUDE.md` is loaded.** The walker breaks on first hit (`context.py:112`), so a project `CLAUDE.md` shadows any ancestor — there is no merging. Global `~/.claude/CLAUDE.md` is always included separately when present.
- **Config write is non-atomic.** `save_config` does a plain `write_text` (`config.py:54`) — no temp-file-and-rename, no fsync. A crash mid-write leaves a truncated `config.json` and the next `load_config` falls back to defaults via the bare `except Exception`.
- **Legacy key migration only triggers in-memory.** `load_config` rewrites `api_key` → `anthropic_api_key` in the returned dict, but does not call `save_config`. The on-disk file keeps the legacy field forever unless something else writes (e.g. the user running `/config anthropic_api_key=...`).
- **Env var fallback is Anthropic-only here.** `ANTHROPIC_API_KEY` is read directly in `load_config`, but `OPENAI_API_KEY`/`GEMINI_API_KEY`/etc. are looked up later inside `providers.get_api_key` — meaning `cfg["openai_api_key"]` may be empty in the dict yet `has_api_key` still returns True. Don't read provider keys from `cfg` directly; go through `providers.get_api_key`.
- **`current_provider` and `calc_cost` are pass-throughs.** They exist purely to give the REPL a single import surface (`from config import …`) and to keep `providers` lazy. Reading them as "config logic" is misleading.
