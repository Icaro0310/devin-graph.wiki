# devin-graph

A knowledge graph over Devin sessions: sessions, projects, files and tools become nodes — queryable and exportable for visualization.

## Why it exists

Questions like "which sessions touched file X?" or "which tools does project Y depend on?" are graph questions. This builds the graph so you can ask them.

## Install

```bash
pipx install devin-graph
```

Requires Python 3.10+ unless noted. Linux, Personal Windows and Corporate Windows are supported; see the repo's platform READMEs for differences.

## Core commands

| Command | What it does |
|---|---|
| `devin-graph build` | build/refresh the graph |
| `devin-graph query` | query nodes and edges |
| `devin-graph projects-graph` | project-level relationship view |
| `devin-graph shared-files` | files touched across sessions |
| `devin-graph export` | export for visualization tools |

## What it touches

**Reads:** `sessions.db`.
**Writes:** graph store + export files.

## Limitations

- Graph freshness follows the last `build`.
- Relationship quality depends on recorded tool-call detail.

---
*Unofficial community project. Not affiliated with Cognition AI. Part of the [devin-* ecosystem](https://github.com/Icaro0310/awesome-devin).*
