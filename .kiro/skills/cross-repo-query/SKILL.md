---
name: cross-repo-query
description: >-
  Query a React frontend + Java Spring Boot backend indexed by
  codebase-memory-mcp WITHOUT wasting agent tokens/credits. Use for any
  cross-service question ("which backend endpoint does this React call hit",
  "trace this HTTP route", "why is CROSS_HTTP_CALLS / HTTP_CALLS empty",
  "cross-repo linking", "frontend backend linkage"). Runs fixed CLI graph
  queries instead of grep/read exploration.
allowed-tools: Bash, Read
---

# Cross-Repo Query (React + Spring Boot)

Answer cross-service questions by querying the **existing** codebase-memory-mcp
knowledge graph with deterministic CLI commands. Do **NOT** re-index, do **NOT**
grep/read files, and do **NOT** reason about linkage from source — every answer
comes from a graph query below.

## Hard rules (these prevent token/credit waste)

1. NEVER run a full `index_repository` to "fix" missing links. A full re-index is
   the #1 cause of wasted credits. Indexing is local; the credits are burned by
   the agent re-driving the pipeline.
2. Only ever run the **cross-repo-intelligence** pass (Step 4) — and only after
   confirming Steps 1–3.
3. Answer strictly from `query_graph` output. If the graph lacks the edge, report
   that fact and point to the literal-URL fix. Do not "search harder."
4. Assume both repos are already indexed under ONE shared parent project. If they
   are not, stop and say so — cross edges are impossible across separate graphs.

## Config (edit once)

- PARENT_PATH: /abs/path/to/merchant-portal
- FRONTEND_PROJECT: merchant-portal-frontend
- BACKEND_PROJECT: merchant-portal-backend

---

## Step 0 — Preflight: does an index even exist? (ALWAYS run first)

A new developer may call this skill on a fresh machine with NO graph yet. Detect
that before doing anything else:

```bash
codebase-memory-mcp cli list_projects
```

Branch on the result:

- **Neither FRONTEND_PROJECT nor BACKEND_PROJECT present → first-time bootstrap.**
  Run the initial index ONCE, on the shared parent, so both stacks land in one
  graph (required for cross-service edges). Tell the user this first pass is the
  expensive one and is expected — it will not repeat.

  ```bash
  codebase-memory-mcp cli index_repository '{"repo_path": "PARENT_PATH"}'
  ```

  This is the ONLY situation in which this skill runs a full index. After it
  completes, continue to Step 1.

- **Both projects present → already indexed.** Skip bootstrap, go to Step 1. Do
  NOT re-index.

- **Only one project present (e.g. someone indexed a single repo path) → wrong
  layout.** Cross edges are impossible. Stop and tell the user to re-index the
  SHARED PARENT once, then rerun. Do not silently full-index on top.

- **CLI not found / server not running → not installed.** Stop and point the
  developer to install first (do NOT try to reason around it):
  ```bash
  curl -fsSL https://raw.githubusercontent.com/DeusData/codebase-memory-mcp/main/install.sh | bash
  export PATH="$HOME/.local/bin:$PATH"
  ```

Guardrail: run a full `index_repository` at most ONCE per invocation, and only
from this Step 0 bootstrap branch. Never loop it, never run it to "fix" missing
edges (that is Step 4's job).

---

## Step 1 — Confirm the graph is healthy (0 credits, CLI only)

Backend routes must exist:

```bash
codebase-memory-mcp cli query_graph '{"query": "MATCH (r:Route) RETURN r.qualified_name, r.method, r.path"}'
```

Existing frontend→backend edges:

```bash
codebase-memory-mcp cli query_graph '{"query": "MATCH (a)-[e:HTTP_CALLS]->(b) RETURN e.url_path, e.via, e.confidence ORDER BY e.confidence DESC"}'
```

- If Routes exist but HTTP_CALLS is empty/low → this is the constant-URL false
  negative (issue #706). Go to Step 2.
- If HTTP_CALLS already has good edges → skip to "Answering questions" below.

## Step 2 — Diagnose WHY links are missing

The extractor only attaches `url_path` when the URL is a **string literal at the
call site**. Module-level constants, `Name`s, string concatenation, or env-derived
URLs get downgraded to a plain `CALLS` edge with empty `url_path`.

```bash
# Look for downgraded calls (edges with no url_path)
codebase-memory-mcp cli query_graph '{"query": "MATCH (a)-[e:HTTP_CALLS]->(b) WHERE e.url_path IS NULL RETURN a.name, b.name"}'
```

## Step 3 — Make URLs literal (the real fix, no re-index needed for backend)

In the React repo, inline the path template at the call site. Dynamic `${id}`
segments are fine — the PATH TEMPLATE must be a literal:

```js
// BAD  – breaks linking
const TXN_URL = `${API_BASE}/api/merchants/${id}/transactions`;
axios.get(TXN_URL);

// GOOD – url_path captured, matches Spring @GetMapping template
axios.get(`/api/merchants/${id}/transactions`);
```

Alternatively expose endpoints in a JSON config (indexer scans config JSON):

```json
{ "transactions": "/api/merchants/{id}/transactions" }
```

## Step 4 — Run ONLY the cross-repo pass (never a full re-index)

```bash
codebase-memory-mcp cli index_repository '{"repo_path": "PARENT_PATH", "mode": "cross-repo-intelligence", "target_projects": ["FRONTEND_PROJECT", "BACKEND_PROJECT"]}'
```

Confirm edges landed:

```bash
codebase-memory-mcp cli query_graph '{"query": "MATCH (a)-[r:HTTP_CALLS]->(b) WHERE r.confidence > 0.5 RETURN a.name, b.name, r.url_path, r.confidence ORDER BY r.confidence DESC"}'
```

---

## Answering questions (map intent → one fixed query)

**"Which backend endpoint does this React call hit?"**

```bash
codebase-memory-mcp cli query_graph '{"query": "MATCH (a)-[r:HTTP_CALLS]->(b:Route) WHERE a.name CONTAINS \"<callerName>\" RETURN a.name, b.qualified_name, b.method, r.url_path, r.confidence"}'
```

**"Trace this endpoint down through service + repository layers."**

```bash
codebase-memory-mcp cli trace_call_path '{"from": "<Route.qualified_name>", "risk_labels": true}'
```

**"What is the blast radius of my uncommitted changes?"**

```bash
codebase-memory-mcp cli detect_changes '{"repo_path": "PARENT_PATH"}'
```

**"Give me an architecture overview."**

```bash
codebase-memory-mcp cli get_architecture '{"repo_path": "PARENT_PATH"}'
```

## Output format

Return a short table: caller → route → method → url_path → confidence. If nothing
matches, state the graph has no such edge and name the likely cause (constant/env
URL from Step 2), then stop — do not fall back to file exploration.
