# Memory

> Source: `nano-claude-code/memory/`

## Purpose

`memory/` is the **cross-session, file-based memory** subsystem. Where `AgentState.messages` (in `agent.py`) holds the running list of one conversation and `context.build_system_prompt` (in `context.py`) regenerates the per-turn system message, `memory/` persists notes that should outlive the process — user preferences, feedback corrections, project decisions, external-system pointers — as plain markdown files with YAML frontmatter under `~/.nano_claude/memory/` (user scope) or `.nano_claude/memory/` (project scope). The auto-maintained `MEMORY.md` index in each directory is appended to the system prompt so the model sees a manifest of available memories every turn, and four model-callable tools (`MemorySave`, `MemoryDelete`, `MemorySearch`, `MemoryList`) let it grow and consult that store inside the agent loop. The taxonomy is deliberately narrow: only context that is **not derivable from the codebase, git history, or CLAUDE.md** is meant to be saved (`memory/types.py:30-40`).

## Public surface

`memory/__init__.py` re-exports the package's public API; the rest of the codebase imports from `memory` (not `memory.store` etc.). Inventory across the six files (from `grep -nE "^(class |def |async def )"`):

```
memory/types.py:    (no defs/classes — module constants only)
memory/store.py:48:class MemoryEntry
memory/store.py:28:def get_project_memory_dir / 33:get_memory_dir / 71:_slugify / 78:parse_frontmatter
memory/store.py:97:_format_entry_md / 112:save_memory / 131:delete_memory / 144:load_entries
memory/store.py:174:load_index / 188:search_memory / 203:_rewrite_index / 217:get_index_content
memory/scan.py:24:class MemoryHeader
memory/scan.py:45:scan_memory_dir / 79:scan_all_memories
memory/scan.py:94:memory_age_days / 99:memory_age_str / 109:memory_freshness_text / 128:format_memory_manifest
memory/context.py:28:truncate_index_content / 71:get_memory_context / 107:find_relevant_memories / 154:_ai_select_memories
memory/tools.py:17:_memory_save / 33:_memory_delete / 41:_memory_search / 66:_memory_list
                  + four register_tool(...) calls at module top level (lines 84, 136, 159, 194)
```

External callers and what they import:

- `nano-claude-code/context.py:7,123` — `from memory import get_memory_context` (appended to the system prompt every turn).
- `nano-claude-code/nano_claude.py:404-405` — `from memory import search_memory, load_index` and `from memory.scan import scan_all_memories, format_memory_manifest, memory_freshness_text` (the `/memory` slash command).
- `nano-claude-code/tools.py` — imports `memory.tools` for its side-effect tool registrations (see trace step #6 / #7 in `01-execution-trace.md`).

## Key data structures

**`MemoryEntry`** (`nano-claude-code/memory/store.py:47-66`) — the in-memory dataclass for a single memory: `name`, `description`, `type` (`"user"|"feedback"|"project"|"reference"`), `content`, `file_path`, `created` (ISO date string), `scope` (`"user"|"project"`). Frontmatter writes (`_format_entry_md`, line 97) emit `name`/`description`/`type`/`created` keys; reads (`load_entries`, line 144) accept the same plus tolerate missing fields. `scope` is **not** serialized — it is always derived from which directory the file was loaded from.

**`MemoryHeader`** (`nano-claude-code/memory/scan.py:23-40`) — the lightweight scan-time descriptor: `filename`, `file_path`, `mtime_s`, `description`, `type`, `scope`. Used by manifest formatting and freshness checks; deliberately does **not** carry `content` so a directory of 200 memories costs ~200 stat+30-line reads, not 200 full-file reads.

**Storage layout** (`nano-claude-code/memory/store.py:18-25`) — `USER_MEMORY_DIR = ~/.nano_claude/memory/`, `INDEX_FILENAME = "MEMORY.md"`, hard caps `MAX_INDEX_LINES = 200`, `MAX_INDEX_BYTES = 25_000`. Project scope is `Path.cwd() / ".nano_claude" / "memory"` (line 30). Each memory is one `<slug>.md` file; the slug is `_slugify(name)` (line 71): lowercase, spaces → underscores, non-alphanumerics stripped, truncated to 60 chars.

**Memory injection** — `get_memory_context()` returns a single string, optionally with two sections joined by `\n\n`: the user-scope `MEMORY.md` body, then `[Project memories]\n<project body>` if a project index exists. `context.build_system_prompt` wraps that under a `# Memory\nYour persistent memories:\n…` header (`nano-claude-code/context.py:131-133`).

## How it works

### Persistence (store.py)

Each memory is a self-contained markdown file with YAML frontmatter. `save_memory` writes the file, then **always** rebuilds `MEMORY.md` for that scope so the index never drifts from the file contents:

```python
# nano-claude-code/memory/store.py:112-128
def save_memory(entry: MemoryEntry, scope: str = "user") -> None:
    """Write/update a memory file and rebuild the index for that scope.

    If a memory with the same name (slug) already exists, it is overwritten.
    """
    mem_dir = get_memory_dir(scope)
    mem_dir.mkdir(parents=True, exist_ok=True)
    slug = _slugify(entry.name)
    fp = mem_dir / f"{slug}.md"
    fp.write_text(_format_entry_md(entry))
    entry.file_path = str(fp)
    entry.scope = scope
    _rewrite_index(scope)
```

`_rewrite_index` (line 203) globs `*.md`, skips `MEMORY.md` itself, and emits one `- [<name>](<filename>) — <description>` line per entry. There is no SQLite, no embeddings, no lock file — the source of truth is the directory listing.

### Loading (scan.py)

Memories are read in two regimes. **Lazy, full read**: `store.load_index` (called on every `MemorySearch` and from `/memory <query>`) reads each `.md` file completely so it can keyword-match the body. **Eager, header-only scan**: `scan_all_memories` is the cheap path used for manifest formatting, freshness checks, and the `/memory` overview — it slurps only the first 30 lines of each file:

```python
# nano-claude-code/memory/scan.py:79-89
def scan_all_memories() -> list[MemoryHeader]:
    """Scan both user and project memory directories, merged newest-first."""
    user_dir = get_memory_dir("user")
    proj_dir = get_memory_dir("project")

    user_headers = scan_memory_dir(user_dir, "user")
    proj_headers = scan_memory_dir(proj_dir, "project")

    combined = user_headers + proj_headers
    combined.sort(key=lambda h: h.mtime_s, reverse=True)
    return combined[:MAX_MEMORY_FILES]
```

`MAX_MEMORY_FILES = 200` (line 18) is the hard cap. `memory_freshness_text` (line 109) emits a per-memory staleness caveat when `mtime` is more than one day old — this is the safety rail for the "memory of `foo.py:42`" → file moved problem.

### Injection (context.py)

`get_memory_context` is what the system prompt actually consumes. It reads the **pre-built `MEMORY.md`** index from each scope (not the individual files), truncates each block to fit `MAX_INDEX_LINES`/`MAX_INDEX_BYTES`, and returns the joined string:

```python
# nano-claude-code/memory/context.py:71-102
def get_memory_context(include_guidance: bool = False) -> str:
    """Return memory context for injection into the system prompt.

    Combines user-level and project-level MEMORY.md content (if present).
    Returns empty string when no memories exist.
    """
    parts: list[str] = []

    user_content = get_index_content("user")
    if user_content:
        truncated = truncate_index_content(user_content)
        parts.append(truncated)

    proj_content = get_index_content("project")
    if proj_content:
        truncated = truncate_index_content(proj_content)
        parts.append(f"[Project memories]\n{truncated}")

    if not parts:
        return ""

    body = "\n\n".join(parts)
    if include_guidance:
        return f"{MEMORY_SYSTEM_PROMPT}\n\n## MEMORY.md\n{body}"
    return body
```

The model sees only the index (name + one-line description per memory). Reading the *body* of a memory is a deliberate act: it has to call `MemorySearch` (or the user runs `/memory <query>`), which loads full content. `find_relevant_memories` (line 107) is the keyword-first ranker; an opt-in `_ai_select_memories` (line 154) uses a small `claude-haiku` call to re-rank when `use_ai=true`.

### Model-callable ops (tools.py)

Importing `memory.tools` registers four tools into the central registry at module load:

```python
# nano-claude-code/memory/tools.py:84-100
register_tool(ToolDef(
    name="MemorySave",
    schema={
        "name": "MemorySave",
        "description": (
            "Save a persistent memory entry as a markdown file with frontmatter. "
            "Use for information that should persist across conversations: "
            "user preferences, feedback/corrections, project context, or external references. "
            "Do NOT save: code patterns, architecture, git history, or task state.\n\n"
            "For feedback/project memories, structure content as: "
            "rule/fact, then **Why:** and **How to apply:** lines."
        ),
        "input_schema": {
            "type": "object",
            "properties": {
                "name": {
                    "type": "string",
                    "description": "Human-readable name (becomes the filename slug)",
                },
```

The four tools and their flags: `MemorySave` (line 84, `read_only=False`, `concurrent_safe=False`), `MemoryDelete` (line 136, same flags), `MemorySearch` (line 159, `read_only=True`, `concurrent_safe=True`), `MemoryList` (line 194, same as Search). Save/Delete trip the permission gate; Search/List run silently. The handlers are thin wrappers over `store.save_memory` / `store.delete_memory` / `context.find_relevant_memories` / `scan.scan_all_memories`.

## Connections

- Calls into:
  - `memory/store.py` → filesystem (`Path.write_text` / `Path.unlink` / `Path.glob`); no external libs.
  - `memory/scan.py` → `time.time` and `os.stat` (via `Path.stat`) for `mtime`-based age.
  - `memory/context.py` → optional lazy import of `providers.stream` and `AssistantTurn` (line 165) for AI-powered relevance ranking.
  - `memory/tools.py` → `tool_registry.register_tool` at import time.
- Called by:
  - `nano-claude-code/context.py:7,131` — `from memory import get_memory_context`; appended into the system prompt every turn.
  - `nano-claude-code/nano_claude.py:404-405` — `cmd_memory` (`/memory [query]`) imports `search_memory`, `load_index`, `scan_all_memories`, `format_memory_manifest`, `memory_freshness_text`.
  - `nano-claude-code/tools.py` — side-effect import of `memory.tools` at registry initialization.
- External: filesystem only (`~/.nano_claude/memory/`, `<cwd>/.nano_claude/memory/`); no embeddings, no DB, no network. The optional AI-ranking path is the one network exception, but it's off by default (`use_ai=False`).
- Cross-ref: trace step #7 in `01-execution-trace.md` ("Modules touched (in order)").

## Surprises / gotchas

- **Two different `context.py` files in this codebase.** `nano-claude-code/context.py` is the **system-prompt composer** (per-turn, stateless, see `05-context.md`). `nano-claude-code/memory/context.py` is the **memory-injection layer** that builds the `MEMORY.md` block the composer appends. They never call each other directly except for one edge: the composer imports `memory.get_memory_context`, which lives in the latter. Pinning down which "context" is meant by a stack frame requires checking the dotted path.
- **The model only sees the index, never bodies, by default.** `get_memory_context` injects `MEMORY.md` (one line per memory). To read the actual content the model has to call `MemorySearch`. This is intentional: 200 memories × full body would blow the context window; the index is the routing table.
- **No conflict resolution and no concurrency control.** `save_memory` is `_slugify(name)` → `write_text` → `_rewrite_index`. Two processes saving the same name race: last writer wins on the file, and `MEMORY.md` is rebuilt twice (no lock, no atomic rename). For the single-process REPL this is fine; for the multi-agent path (sub-agents calling `MemorySave` concurrently) it's a latent issue.
- **Staleness is advisory, not enforced.** `memory_freshness_text` (`scan.py:109-123`) returns a warning string for memories older than 1 day, surfaced in `MemorySearch` results. Nothing prevents the model from acting on stale `file:line` claims; the warning is just text.
- **Frontmatter parser is minimal.** `parse_frontmatter` (`store.py:78-94`) splits on `---`, then on the first `:` per line. No YAML library, no list/nested support, no escaping. A `description: foo: bar` is parsed as `description = "foo: bar"` (works) but a multi-line value is silently truncated.
- **Project-scope discovery uses `Path.cwd()`, not git root.** `get_project_memory_dir` (`store.py:28-30`) anchors at the current working directory. Running `nano_claude` from a subdirectory of a project creates a *different* `.nano_claude/memory/` than running from the project root. Compare to `context.get_claude_md` which walks up 10 parents — `memory/` does not.
- **Index truncation is line-and-byte, not entry-aware, and entries are alphabetical.** `truncate_index_content` (`memory/context.py:28-66`) cuts at the line/byte cap regardless of where it falls in the index, and `_rewrite_index` iterates `load_entries`, which `sorted(...)`s by filename slug (`store.py:154`). So truncation drops alphabetically-late memories first, not the oldest — `scan.py`'s newest-first ordering applies to manifest formatting (`/memory`), not to the system-prompt index.
