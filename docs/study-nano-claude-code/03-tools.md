# Tools

> Source: `nano-claude-code/tool_registry.py + nano-claude-code/tools.py`

## Purpose
These two files form the tool plugin layer. `tool_registry.py` is a tiny dispatch mechanism: a module-global dict of `ToolDef` records keyed by name, plus `execute_tool` which looks up the callable, runs it, and truncates oversized output. `tools.py` is the implementation pile: it owns the JSON schemas the model sees, the eight built-in tool functions (`Read`, `Write`, `Edit`, `Bash`, `Glob`, `Grep`, `WebFetch`, `WebSearch`), a permission-gating wrapper named `execute_tool` that the agent loop actually calls, and import-time side-effect registration of every built-in plus the optional plug-ins (`memory.tools`, `multi_agent.tools`, `skill.tools`).

## Public surface

Inventory (from `grep -nE "^(class |def |async def )"`):

`tool_registry.py` (98 lines):
- `class ToolDef` (line 13) — frozen-shape dataclass: `name`, `schema`, `func`, `read_only`, `concurrent_safe`.
- `def register_tool(tool_def)` (line 37) / `def get_tool(name)` (line 42) / `def get_all_tools()` (line 47) / `def get_tool_schemas()` (line 52) — registry CRUD.
- `def execute_tool(name, params, config, max_output=32000)` (line 57) — dispatch + output-size cap.
- `def clear_registry()` (line 96) — test helper.

`tools.py` (467 lines):
- `def _is_safe_bash(cmd)` (line 144) — allow-list for never-prompt bash prefixes.
- `def generate_unified_diff(...)` / `def maybe_truncate_diff(...)` (lines 151, 158) — diff helpers used by `_write`/`_edit` results.
- Underscore-prefixed implementations: `_read` (169), `_write` (186), `_edit` (206), `_bash` (229), `_glob` (245), `_has_rg` (256), `_grep` (264), `_webfetch` (291), `_websearch` (314).
- `def execute_tool(name, inputs, permission_mode="auto", ask_permission=None, config=None)` (line 338) — permission-gating wrapper that delegates to `tool_registry.execute_tool`.
- `def _register_builtins()` (line 379) — invoked once at import time (line 448).

### Registry API

The registry exports five functions (`register_tool`, `get_tool`, `get_all_tools`, `get_tool_schemas`, `execute_tool`) plus the `ToolDef` dataclass and a test-only `clear_registry`. Everything else is private to the module.

### Tool contract

Every registered tool is a `ToolDef` whose `func` has the shape `Callable[[Dict[str, Any], Dict[str, Any]], str]` — the first dict is the model-supplied `input` for the tool call, the second is the runtime `config` (so tools can read e.g. `_depth` or `_system_prompt` injected by `agent.py`). Return must be a single string; errors are returned as strings (`"Error: ..."`) rather than raised. The `schema` field is the JSON-schema dict shipped to the API verbatim, and `read_only` / `concurrent_safe` are advisory flags.

```python
# nano-claude-code/tool_registry.py:12-27
@dataclass
class ToolDef:
    """Definition of a single tool plugin."""
    name: str
    schema: Dict[str, Any]
    func: Callable[[Dict[str, Any], Dict[str, Any]], str]
    read_only: bool = False
    concurrent_safe: bool = False
```

## Key data structures

- **`ToolDef`** (`nano-claude-code/tool_registry.py:12-27`) — the descriptor every tool implements; fields above.
- **`_registry: Dict[str, ToolDef]`** (`nano-claude-code/tool_registry.py:32`) — module-global, insertion-ordered, name-keyed. There is one and only one of these per Python process; `tools.py`, `memory/tools.py`, `multi_agent/tools.py`, and `skill/tools.py` all populate it via `register_tool` at import time.
- **Tool result type** — plain `str`. Both error and success share the channel; the agent loop appends the string directly into a `tool` message (`agent.py:139-145`). Truncation marker for oversized output is also a string: `"\n[... N chars truncated ...]\n"` (`tool_registry.py:89`).
- **`TOOL_SCHEMAS`** (`nano-claude-code/tools.py:15-128`) — list of eight JSON-schema dicts in the same order as `_register_builtins`'s `_tool_defs`; positional indexing (`TOOL_SCHEMAS[0]`, …) couples the two lists.
- **`_SAFE_PREFIXES`** (`nano-claude-code/tools.py:132-142`) — tuple of bash command prefixes that bypass the permission gate.

## How it works

### Dispatch (tool_registry.py)

`execute_tool` is the single entry point. Lookup is a dict get; missing names return an error string (no exception). The tool's `func` is called inside a `try/except` so any Python exception becomes `"Error executing {name}: {e}"`. After a successful return, oversized output is folded with a head-and-tail truncation strategy (first half + a marker + last quarter), capped at `max_output` characters (default 32000):

```python
# nano-claude-code/tool_registry.py:74-93
    tool = get_tool(name)
    if tool is None:
        return f"Error: tool '{name}' not found."

    try:
        result = tool.func(params, config)
    except Exception as e:
        return f"Error executing {name}: {e}"

    if len(result) > max_output:
        first_half = max_output // 2
        last_quarter = max_output // 4
        truncated = len(result) - first_half - last_quarter
        result = (
            result[:first_half]
            + f"\n[... {truncated} chars truncated ...]\n"
            + result[-last_quarter:]
        )

    return result
```

The truncation is asymmetric on purpose: typical CLI output is most informative at the start (banner, headers, first matches) and at the very end (exit/error summary), so 50% head + 25% tail keeps both ends and drops the middle. Note `first_half + last_quarter = ¾ * max_output`, so a fully truncated payload is shorter than `max_output`.

### Implementations (tools.py)

The eight built-in tools fall into three categories:

1. **Filesystem ops** — `Read` / `Write` / `Edit` (`_read`, `_write`, `_edit` at lines 169, 186, 206). All operate on absolute paths, return string previews; `_write` and `_edit` build a unified diff via `generate_unified_diff` so the model sees what changed.
2. **Shell / search** — `Bash` / `Glob` / `Grep` (`_bash`, `_glob`, `_grep` at lines 229, 245, 264). `_bash` shells out via `subprocess.run` with a 30s default timeout; `_grep` prefers ripgrep and falls back to system `grep` (`_has_rg`, line 256).
3. **Network** — `WebFetch` / `WebSearch` (`_webfetch`, `_websearch` at lines 291, 314). Both lazy-import `httpx` and degrade gracefully if it isn't installed; `_webfetch` strips `<script>`/`<style>` and tags via regex; `_websearch` scrapes DuckDuckGo's HTML endpoint.

A representative implementation — `_edit` — shows the shape: validate, read current content, count occurrences, refuse ambiguous matches unless `replace_all=True`, write new content, return a unified diff:

```python
# nano-claude-code/tools.py:206-226
def _edit(file_path: str, old_string: str, new_string: str, replace_all: bool = False) -> str:
    p = Path(file_path)
    if not p.exists():
        return f"Error: file not found: {file_path}"
    try:
        content = p.read_text()
        count = content.count(old_string)
        if count == 0:
            return "Error: old_string not found in file"
        if count > 1 and not replace_all:
            return (f"Error: old_string appears {count} times. "
                    "Provide more context to make it unique, or use replace_all=true.")
        old_content = content
        new_content = content.replace(old_string, new_string) if replace_all else \
                      content.replace(old_string, new_string, 1)
        p.write_text(new_content)
        filename = p.name
        diff = generate_unified_diff(old_content, new_content, filename)
        return f"Changes applied to {filename}:\n\n{diff}"
    except Exception as e:
        return f"Error: {e}"
```

`tools.execute_tool` (line 338) is the wrapper `agent.py` actually imports. It runs the permission gate (skipping it for `Read`/`Glob`/`Grep`, prompting for `Write`/`Edit`, and prompting for `Bash` only when the command isn't in `_SAFE_PREFIXES`), then delegates to `_registry_execute` (i.e. `tool_registry.execute_tool`):

```python
# nano-claude-code/tools.py:361-374
    # --- permission gate ---
    if name == "Write":
        if not _check(f"Write to {inputs['file_path']}"):
            return "Denied: user rejected write operation"
    elif name == "Edit":
        if not _check(f"Edit {inputs['file_path']}"):
            return "Denied: user rejected edit operation"
    elif name == "Bash":
        cmd = inputs["command"]
        if permission_mode != "accept-all" and not _is_safe_bash(cmd):
            if not _check(f"Bash: {cmd}"):
                return "Denied: user rejected bash command"

    return _registry_execute(name, inputs, cfg)
```

In nano-claude's actual flow this gate is dead code in production: `agent.py` resolves permissions itself (see `02-agent-loop.md`) and then calls `tools.execute_tool` with `permission_mode="accept-all"`, so `_check` short-circuits. The gate exists as a safety net for callers (tests, embedders) that bypass `agent.py`.

Built-in registration runs at import time (line 448 calls `_register_builtins()`), then three side-effect imports register the optional packages: `memory.tools`, `multi_agent.tools`, `skill.tools` (lines 453, 459, 467). After `import tools`, the registry contains every tool the agent will ever see.

## Connections
- Calls into: stdlib only — `os`, `re`, `glob`, `difflib`, `subprocess`, `pathlib`, `typing`, `dataclasses`. `httpx` is lazy-imported inside `_webfetch` / `_websearch` so it's an optional runtime dep, not an import-time one. In-house imports: `tool_registry` (the dispatch table), and the three side-effect packages `memory.tools` / `multi_agent.tools` / `skill.tools`.
- Called by: `nano-claude-code/agent.py` — verified at `agent.py:9-10` (`from tools import execute_tool` and the side-effect `import tools as _tools_init`) and `agent.py:92` (`tool_schemas=get_tool_schemas()`).
- Cross-ref: trace steps #5 and #6 in `01-execution-trace.md` ("Modules touched (in order)"). Step #5 is `tool_registry.py` (the lookup hop reached from inside `agent.run`); step #6 is `tools.py` (the implementations invoked during a `ToolStart`/`ToolEnd` cycle). They appear as adjacent steps because every dispatch goes registry → implementation in the same call frame.

## Surprises / gotchas

- **Two `execute_tool` functions with the same name.** `tool_registry.execute_tool` is the dispatcher; `tools.execute_tool` is a permission-gating wrapper around it (`tools.py:338`). `tools.py` aliases the inner one as `_registry_execute` on line 11 to keep them straight. `agent.py` imports the wrapper version.
- **Import-time side effects do all the work.** Importing `tools` runs `_register_builtins()` (line 448) plus three more `import` statements (lines 453, 459, 467) whose only purpose is to register their tools. There is no explicit init function — if you `import tool_registry` without ever importing `tools`, the registry is empty.
- **`TOOL_SCHEMAS` and `_tool_defs` are coupled by list index.** `_register_builtins` references `TOOL_SCHEMAS[0]`…`TOOL_SCHEMAS[7]` positionally (lines 384, 391, 398, …). Reordering or inserting in either list silently misaligns names and schemas.
- **Truncation can exceed `max_output` by up to one marker length.** The truncated payload is `first_half + marker + last_quarter`; `first_half + last_quarter = ¾ * max_output`, but the marker string ("\n[... N chars truncated ...]\n") is added on top, so the cap isn't strictly enforced. Tiny in practice, but worth knowing.
- **`_websearch` scrapes HTML.** It depends on DuckDuckGo's `result__title` / `result__snippet` CSS classes (`tools.py:321-323`) — if the site changes its markup, `_websearch` silently returns "No results found".
- **The permission gate in `tools.execute_tool` is bypassed in normal use.** `agent.py` calls it with `permission_mode="accept-all"` because the agent has already enforced permissions via `PermissionRequest` events. The gate is only live for callers that go through `tools.execute_tool` directly.
