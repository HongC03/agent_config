---
inclusion: always
---

# Codebase Memory

- Use Codebase Memory MCP before repository-wide search or manual exploration.
- Before querying, use `list_projects` and `index_status` to confirm the current workspace graph is `ready`. If a query is empty, verify the index before falling back to grep or file reads.
- Reuse an existing graph; do not reindex every turn. Index only when missing, stale, or explicitly requested. Prefer `moderate` for large repositories, `fast` for a quick pass, and `full` for exhaustive coverage.
- Query in order: `get_architecture` for orientation, `search_graph` for symbols, `trace_path` for calls/data flow, `detect_changes` for impact, then `get_code_snippet` for implementation. Read files only when the graph is insufficient.

## Workspace layout (multi-repo, no root .git)

- This workspace directory is a **shared parent container**, NOT a git repository itself. Do **not** expect to find a `.git` folder at this directory's root, and do not treat its absence as an error.
- Two **independent** projects live directly under this directory, each with **its own separate `.git` repository**:
  - a **frontend** project (React)
  - a **backend** project (Java Spring Boot)
- Because the git repos are per-project (not at the parent), do not run root-level git commands here; scope any git operations to the individual frontend or backend subdirectory.
- Index the **shared parent** so both projects land in ONE knowledge graph — this is required for cross-service HTTP linking (frontend call sites ↔ backend routes). Indexing either subdirectory alone cannot produce cross-service edges.
