# Nellie today (mmorris35/Nellie, main @ 5ef45cf4733d4b46c3ae9a397d01f89e14478181, 2026-11-18, v0.5.3)

Read from a read-only mirror of the repository. All `file:line` cites are at that commit.
Planning document, 2026-12-16.

## 1. What it is

One Rust binary (`nellie`) that is a server, a CLI and a Claude Code hook client (Cargo.toml:1-12; `src/main.rs:65-430` lists the
subcommands: serve, index, search, status, sync, ingest, inject, hooks-install/uninstall/status, setup, reembed, bootstrap, tombstones,
scan-mentions, import). Licence is Apache 2.0 (LICENSE:1-3); README badge still says MIT (README.md:12) — cosmetic, note for the
enterprise fork. Stack: Tokio, axum 0.8, rusqlite with sqlite-vec, ONNX Runtime (`ort`), tokenizers, petgraph, tree-sitter
(Cargo.toml:15-95).

## 2. Storage

* **One SQLite file**, one connection behind a mutex, WAL mode (`src/storage/connection.rs:21-25`, `:95-98`). No pool, no network
  database, no second process can write safely except through the same file lock (reembed shares it, README "Upgrade note").
* Schema version 7 (`src/storage/schema.rs:11`). Tables:
  * `chunks` (code; absolute `file_path` on the server's disk, content, language, hash) `schema.rs:106-117`
  * `lessons` (id, title, content, tags JSON, severity, agent NULL, repo NULL, created_at, updated_at) `schema.rs:124-134`
  * `checkpoints` (id, agent NOT NULL, repo, session_id, working_on, state JSON, created_at) `schema.rs:141-149`
  * `file_state`, `agent_status`, `watch_dirs` `schema.rs:156-183`
  * `graph_nodes` (id, node_type, label, label_normalized, record_id, metadata, access counters) and `graph_edges` (from, to,
    relationship, confidence, provisional, counters) `schema.rs:201-227`
  * `symbols`, `structural_edges` (tree-sitter output, keyed by file path) `schema.rs:252-283`
  * `embedding_meta` (which model/spec built the active vector tables) `schema.rs:304-319`, `reembed_state` `schema.rs:340-343`
  * `lessons_fts` FTS5 with triggers (keyword search) `schema.rs:374-396`
  * `lesson_tombstones` (old id -> successor) `schema.rs:430-436`, `src/storage/tombstones.rs:1-15`
* Vectors live in sqlite-vec `vec0` virtual tables, one per record kind, named per embedding spec (`src/storage/vector.rs:90-101`,
  `src/storage/embedding_meta.rs:98`, `:207`).
* **No column anywhere says who owns a row, who may see it, or which tenant it belongs to.** `grep -rn 'scope_id|tenant|owner_id|created_by' src/`
  returns nothing but an unrelated structural variable (`src/structural/graph_builder.rs:96`). `lessons.agent` is nullable and
  REST-created lessons always store `agent: None` (`src/server/api.rs:709-727`). `checkpoints.agent` is a caller-typed string in the
  convention `user/project` (`docs/USAGE_GUIDE.md:7-15`), never verified.
* Mention guard: one server-side check at insert for `@path` text, shared by every writer (`src/guard.rs:1-13`).

## 3. Embeddings

* Local ONNX `sentence-transformers/all-MiniLM-L6-v2`, 384 dims, 256 tokens, L2-normalised, no prompts
  (`src/embeddings/spec.rs:14`, `:46-56`; model files under `<data_dir>/models/` `src/embeddings/service.rs:38-48`).
* One in-process worker pool; `intra_threads` is the parallelism knob (`service.rs:24-30`).
* `config.example.yaml:56-61` shows a `remote_url` embedding option in the example config; I did not find a code path that uses it
  (no `remote_url` in `src/embeddings/`), so treat remote embedding as not built.
* A vector index is tied to its spec; mixing is refused at start, and `nellie reembed` rebuilds (`spec.rs:1-6`, README "What's new in 0.5.3").

## 4. Search

* Lessons: vector (`vec0 MATCH ... ORDER BY distance LIMIT ?`, then fetch each lesson by id)
  `src/storage/lessons_search.rs:55-90`; keyword FTS5 `:191-205`; hybrid = Reciprocal Rank Fusion of both, k=60 `:92-100`, `:295-345`.
  Tag/severity/LIKE filters exist (`:368-640`) but **no filter by caller** exists on any path.
* Checkpoints: same vector pattern `src/storage/checkpoints_search.rs:59-90`; filters by agent/repo/session are *optional query
  parameters the caller chooses* (`:152-170`, `src/server/api.rs:268-270`, `:320-322`), not an access control.
* Code: `search_chunks` pulls 3x candidates then filters by language/path pattern (`src/storage/search.rs:87-125`).
* Result cap `NELLIE_MAX_RESULT_LIMIT` (`src/server/mcp.rs:1682-1686`).

## 5. Knowledge graph

* Whole graph loaded from SQLite into one in-memory petgraph at boot (`src/graph/persistence.rs:16-24`); traversal, fuzzy label
  matching, decay/GC in `src/graph/memory.rs:206-260`, `:300`. Entity types Agent/Tool/Problem/Solution/Concept/Person/Project/Chunk/
  Struct* and 14 relationship kinds (`src/graph/entities.rs:9-22`, `:120-134`).
* Entities are keyed by normalised label, with no owner (`entities.rs:95-118`); two users who mention "postgres" share one node, and
  `query_graph` neighbourhoods walk across everyone's records (`src/server/mcp.rs:614-660`).

## 6. APIs and transports

All on one axum router (`src/server/app.rs:397-441`):
* REST `/api/v1/*`: dashboard, files, search, lessons (list/create/search/get/delete/backfill), metrics, hybrid search, checkpoints
  (list/create/search/backfill), agents, graph, activity (`src/server/api.rs:436-466`); plus `/health`, `/metrics`, `/api/v1/status`
  (`src/server/rest.rs:20-26`).
* MCP: a custom HTTP shape `GET /mcp/tools`, `POST /mcp/invoke` (`src/server/mcp.rs`, `create_mcp_router`) and the legacy SSE transport
  `GET /sse` + `POST /message` (`src/server/sse.rs:89-90`). 20 tools (`src/server/mcp.rs:307-723`, dispatch `:823-842`). An rmcp
  streamable-HTTP service exists (`src/server/mcp_transport.rs:700-766`) but `start_mcp_server` is only exported
  (`src/server/mod.rs:38`), not called from `serve`.
* Web dashboard `/ui/*` with static HTML (`src/server/ui.rs:27-34`, `static/`).
* Prometheus metrics labelled by tool and `agent` (`src/server/metrics.rs:58-63`); the agent label is read from the request's own
  `agent` argument or "unknown" (`src/server/mcp.rs:794-798`).

## 7. Auth

* One static API key, optional. Set by `--api-key`/`NELLIE_API_KEY` (`src/main.rs:57-58`). Middleware: `/health` and everything under
  `/ui` bypass; if no key is configured, **everything is open**; else `Authorization: Bearer <key>` or `X-API-Key` must equal the key
  (`src/server/app.rs:503-547`, `:550-565`; `src/server/auth.rs:9-38`, plain string compare).
* No notion of a principal: a valid key is a valid key for every tool, including `delete_lesson` (`src/server/mcp.rs:1955-1965`,
  `src/server/api.rs:841-850`), `full_reindex` and `index_repo` (which index server-local paths).
* CORS allows any origin, method and header (`app.rs:397-400`).
* The dashboard JS calls `/api/v1` with no key header (`static/lessons.html:84`), so with a key set the UI pages load but their
  API calls fail; without a key the UI is a public delete button.
* The hook-side remote client sends no auth header at all (`src/claude_code/remote.rs`; no `header` in the file), so `--server`
  mode only works against an unauthenticated server.
* Deployment: a systemd unit, user `nellie`, bind 0.0.0.0:8080, 4 GB memory cap (`packaging/nellie.service:14-19`, `:45`).

## 8. Multi-agent / multi-user model

* "User" and "agent" are the same free-text string, `user/project` by convention (`docs/USAGE_GUIDE.md:7-15`). Checkpoints are
  per agent by convention only; **lessons are global by design** ("separate checkpoints but shared lessons", `USAGE_GUIDE.md:15`).
* Claude Code hooks (`src/claude_code/hooks.rs:7`, `:65-83`): SessionStart runs `nellie sync` (writes every critical/warning/info
  lesson in the DB into `~/.claude/projects/<cwd>/` memory files and `~/.claude/rules/`, `src/claude_code/sync.rs:10-22`, `:570-576`);
  Stop runs `nellie ingest` (mines the transcript, dedups, stores lessons, `src/claude_code/ingest.rs`); UserPromptSubmit runs
  `nellie inject` (searches, writes `~/.claude/rules/nellie-inject.md`, fails open, `src/claude_code/inject.rs:1-29`).
* So the client machine's user directory is part of the data path: Nellie writes to the developer's `~/.claude` and reads their
  transcripts (`src/claude_code/paths.rs:35-104`).

## 9. What blocks enterprise / multi-tenant use (from the code)

1. **No principal.** One shared secret; no user, group, tenant, or role on any request (§7). Every caller is root.
2. **No ownership or visibility on data.** No owner/scope columns (§2); vector and FTS queries return the top-k over the whole table,
   then hydrate by id (§4). There is no place today where a "can the caller see this" predicate could even be attached.
3. **Graph is global and label-keyed** (§5). Any per-user isolation must partition nodes and edges, or a neighbourhood leaks.
4. **Single SQLite file, single process, in-memory graph** (§2, §5). Fine for one team on one box; no HA, no horizontal scale, no
   row-level security engine to lean on. The embedded sqlite-vec index cannot pre-filter by a scope column (the query shape at
   `lessons_search.rs:66-68` is brute-force top-k).
5. **Code index stores server-local absolute paths** (§2) and `index_repo`/`full_reindex` take arbitrary paths from the caller.
6. **Hooks fan every lesson into every user's `~/.claude`** (§8): the client is a replica of the whole store. Isolation must be
   enforced server-side *and* the sync/inject clients must only receive what the user may see.
7. **Agent attribution is self-declared** (§6): metrics, checkpoints and graph "Agent" entities trust the string the caller sends.
8. **Auto-capture (`ingest`) stores lessons with no review step** (§8), which is exactly the oversharing risk the maintainer named on
   2026-07-24 (earlier design notes on scopes).
9. **Deletion is a tombstone pointer, not a compliance delete**: the row goes, but nothing tracks copies already synced to client
   `~/.claude` files, and there is no audit table at all (no `audit` in `src/`).
10. **Secrets in content**: nothing stops a lesson body from containing a token (a real credential leak has happened); the only
    content guard is the `@path` mention guard (§2).

## 10. A note on the prior design lessons

Earlier design notes (2026-07-24) describe a "Scopes" feature and say "schema v7 scope_id
exists, NOT built". In mmorris35/Nellie at this commit, schema v7 is the tombstone migration (`schema.rs:425-446`) and no `scope_id`
exists in any migration. Either those lessons describe a different codebase (the SaaS "golem"/golden-ticket work) or the field was
never merged. The design intent (default PERSONAL, a "What Nellie recorded" review surface, per-memory promotion to group or
institutional scope, org policy floor/ceiling, audited who-shared-what-where) is carried into PLAN.md as the sharing model.
