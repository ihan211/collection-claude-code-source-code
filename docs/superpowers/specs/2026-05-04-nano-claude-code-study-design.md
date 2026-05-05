# Nano Claude Code Study Notes — Design

**Date:** 2026-05-04
**Status:** Approved (brainstorming phase)
**Owner:** Iven Han

## Goal

Produce personal markdown notes that allow the author to re-learn nano-claude-code in roughly 30 minutes by re-reading them. The notes are a study artifact, not documentation for others.

## Why

nano-claude-code is a ~3,000-line Python reimplementation of Claude Code's core ideas (agent loop, tools, context, memory). It is small enough to read in full, which makes it a useful concrete reference for understanding how an agent CLI is built. Studying it produces transferable knowledge for working on the real Claude Code source (`original-source-code/`) and for any future agent-system work.

## Scope

### In scope

The "core" of nano-claude-code plus the memory subsystem:

- `nano_claude.py` — CLI / REPL entry point
- `agent.py` — agent loop
- `tool_registry.py` — tool dispatch
- `tools.py` — built-in tool implementations
- `providers.py` — multi-model provider layer
- `context.py` — conversation context
- `config.py` — configuration loading
- `memory/` — persistent memory subsystem

### Out of scope

Deferred to future study sessions:

- `compaction.py` — context compression
- `multi_agent/` — sub-agent dispatch
- `skill/` — skill system
- `demo.py`, `make_demo.py` — demo scripts
- `tests/` — test suite

## Method

**Top-down execution-flow first, then per-module drill-down.** The author traces a single user prompt through the system end-to-end (`01-execution-trace.md`), then writes a deep-dive note for each module in the order the trace touches it. The overview is written *last*, once every module has been read.

This was selected over bottom-up file reading and concept-organized notes. Bottom-up was rejected because module connections only become clear at the end. Concept-organized was rejected because the goal is to understand *this codebase specifically*, not extract general agent-system concepts.

## Output structure

Notes live at `docs/study-nano-claude-code/` in this repository:

```
docs/study-nano-claude-code/
├── 00-overview.md          1-page mental model + mermaid diagram
├── 01-execution-trace.md   Annotated trace of one prompt → response
├── 02-agent-loop.md        Deep-dive: agent.py
├── 03-tools.md             Deep-dive: tool_registry.py + tools.py
├── 04-providers.md         Deep-dive: providers.py
├── 05-context.md           Deep-dive: context.py + config.py
├── 06-memory.md            Deep-dive: memory/
└── 99-glossary.md          Terms + file→purpose lookup table
```

### Constraints

- Each deep-dive file is at most ~300 lines.
- Code excerpts are at most ~30 lines each, and every excerpt cites `file:line`.
- Diagrams use mermaid so they render on GitHub.

### Deep-dive template

Every `0X-*.md` deep-dive follows this structure:

```
# <Module>

## Purpose
1–2 sentences. Why does this file exist?

## Public surface
What the rest of the system calls into. Function/class signatures.

## Key data structures
The 1–3 types that matter. What fields, what invariants.

## How it works
Walkthrough of the main code path, with excerpts.

## Connections
- Calls into: <other modules>
- Called by: <other modules>
- Cross-ref: trace step #N

## Surprises / gotchas
Anything non-obvious worth flagging on re-read.
```

## Order of work

The order is fixed because each step depends on output from the previous one:

1. Read `nano_claude.py` end-to-end. Write `01-execution-trace.md` as the read progresses, identifying every module the trace touches.
2. Write deep-dive notes for each touched module in the order the trace touches them. Expected order (subject to revision after step 1): `agent.py` → `tool_registry.py` → `tools.py` → `providers.py` → `context.py` → `config.py` → `memory/`.
3. Write `00-overview.md` last. The overview can only summarize what has already been read.
4. Build `99-glossary.md` incrementally throughout, appending terms as they appear.

## Done criteria

The study is complete when all of the following are true:

- All 8 markdown files exist in `docs/study-nano-claude-code/`.
- Every deep-dive section in the template is filled in (no `TODO` placeholders, no empty headings).
- The diagram in `00-overview.md` includes every module in the in-scope list.
- The author can answer these four questions from memory after re-reading the notes once:
  1. What happens inside the agent loop?
  2. How does a tool call get dispatched from model output to Python execution?
  3. Where does memory get loaded into a conversation, and where does it get written?
  4. How does the provider abstraction handle multiple model APIs?

## Non-goals

- Not a tutorial for others. The audience is the author.
- Not a cleanup or refactor of nano-claude-code itself. Read-only study.
- Not a comparison with `original-source-code/`. That is a separate future study.
- Not exhaustive. Out-of-scope modules are deliberately excluded.

## Risks

- **Scope creep into compaction/multi-agent/skill.** Mitigation: hard rule that out-of-scope modules are referenced only when the in-scope code calls them, and only at "what does this do" depth, not internal structure.
- **Notes drift from code.** Mitigation: every claim cites `file:line`. If the code changes later, the citation surfaces the staleness.
- **Author writes more than they read.** Mitigation: the 300-line cap per file and the 30-line cap per excerpt force compression.

## Next step

Hand off to the writing-plans skill to produce a step-by-step implementation plan for executing the study according to the order above.
