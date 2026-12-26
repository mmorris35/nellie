# Nellie

**Hook-based out-of-process context engineering middleware for Claude Code.**
Persistent memory is how it implements the long-term-memory primitive — but memory is an ingredient, not the thing.

Nellie sits between the developer and the model: on every prompt, its hooks retrieve the relevant lessons, checkpoints, and structural code context and inject them into the session *before* the model sees the prompt. The model reasons; Nellie curates. Separation of duty by design.

Semantic + structural + hybrid search, self-improving knowledge graph, automatic Claude Code integration via Deep Hooks, and a web dashboard — all in one local Rust server.

[![CI](https://github.com/mmorris35/nellie/actions/workflows/ci.yml/badge.svg)](https://github.com/mmorris35/nellie/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

## What's new in 0.5.3: full-length embeddings

**Fix:** Nellie was embedding only the first 128 tokens of each lesson, checkpoint and code chunk, because the bundled `tokenizer.json` for all-MiniLM-L6-v2 truncates at 128 and Nellie inherited that setting. Nellie now sets truncation itself and embeds up to 256 tokens, with the end-of-sequence (`[SEP]`) token kept intact.

Measured on a retrieval eval of 40 known-answer queries over ~2,400 real lessons (same model; only the truncation changed):

| | before | after |
|---|---|---|
| recall@1 | 0.38 | 0.47 |
| recall@5 | 0.62 | 0.70 |
| recall@10 | 0.70 | 0.80 |

Nellie now also records which embedding settings built its vector index, and will not mix vectors built with different settings.

**Upgrade note:** existing installs must rebuild their vector index once. Until the new index is active, the new version refuses to start, so old and new vectors are never mixed. Most of the work can happen while the previous version keeps serving:

1. With the previous version still running, run the new version's `nellie reembed --no-switch`. It builds the new index beside the old one, in short write transactions, and does not change what the running server uses. This is the slow part: about 18 items/s with `--embedding-threads 3` on a 4-core x86 machine (8/s with one thread), so roughly 1.5 hours per 100,000 lessons, checkpoints and code chunks. It is safe to interrupt and rerun. It shares the database lock with running servers of any version, and only one `nellie reembed` runs at a time.
2. Stop Nellie and install the new version.
3. Run `nellie reembed`. It catches up with what changed since step 1 (removes vectors of deleted items, re-embeds edited lessons, embeds new items), checks that the new index matches the stored items exactly, and switches in one transaction. Measured: 3 seconds for 50 changed lessons, including startup.
4. Start Nellie. On every start it checks that each stored item has a vector in the active index (well under a second for ~100,000 items). Items written by an old server that was still running during the switch are embedded in the background, and vectors of deleted items are removed.

`nellie reembed` without step 1 also works (Nellie stopped for the whole rebuild). `--embedding-threads` (default 4) sets how many cores it uses; leave one free on a busy machine. If your install sets `ORT_DYLIB_PATH` for `nellie serve`, set it for `nellie reembed` too. The old index is kept for rollback (reinstall the previous version to use it). Once you're happy, `nellie reembed --drop-old` removes it.

## Why "middleware," not "memory store"?

Context engineering — the practice of designing what information a model sees on each prompt — is usually done *inside* the agent: subagent spawning, model-initiated tool calls, in-loop context-window management. Every framework reimplements its own version.

Nellie does it **outside** the agent, at the harness layer, via Claude Code's hook API. The model doesn't know it's been augmented. The hook runs; the context gets curated; the augmented prompt reaches the model; the model responds.

|   | In-process CE | Out-of-process CE (Nellie) |
|---|---|---|
| Where it runs | Inside the agent loop | In Claude Code hooks, before/after the model call |
| Who triggers memory access | The model (tool call) | The harness (automatic) |
| Scope | Per-agent, per-framework | Every Claude Code session, every model, every skill |
| Separation of duty | Coupled | Clean — reasoning vs relevance |
| Compliance auditability | Tied to model internals | Deterministic, loggable at the hook |
| Authorable by non-programmers | Usually no | Yes — hooks are shell scripts |

**Practical implication for compliance-adjacent workloads** (e.g. CUI-handling codebases, CMMC/ISO/FedRAMP contexts): the hook is the natural place to strip sensitive content from prompts before the model sees them, to redact outputs after, and to log every context-injection decision. That's a boundary-of-trust property the model layer cannot give you.

### Academic validation

Lee et al., *"Meta-Harness: End-to-End Optimization of Model Harnesses"* (Stanford, MIT, KRAFTON — March 2026, [arXiv:2603.28052](https://arxiv.org/abs/2603.28052)), formalize the **harness** — *"the code that determines what information to store, retrieve, and present to the model"* — as a first-class optimization target distinct from the model weights. They demonstrate harness-only wins of **+7.7 points on text classification (with 4× fewer context tokens)**, +4.7 points average on retrieval-augmented math reasoning across five held-out models, and discovered harnesses that surpass the best hand-engineered baselines on TerminalBench-2 — all on **fixed** base models. Claude Code is among the hand-engineered baselines evaluated.

Nellie is a production hook-based harness that's been running this class of context engineering since before the abstraction was named.

## What is Nellie?

Nellie is a local semantic code search server that gives AI agents persistent memory:

- **Structural Code Search** — Tree-sitter AST parsing for blast-radius analysis, call graphs, and code review context (Python, TypeScript, JavaScript, Rust, Go)
- **Deep Hooks** — Automatic Claude Code integration: lessons and checkpoints sync to native memory files at session start, transcripts are mined for new knowledge at session end
- **Semantic Code Search** — Find code by meaning, not just keywords
- **Lessons Learned** — Teach Nellie patterns, mistakes, and preferences (or let it learn passively from transcripts)
- **Checkpoints** — Save/restore agent working context for quick recovery
- **Knowledge Graph** — Tracks relationships between tools, problems, solutions, and structural code edges (calls, imports, inherits, tests, contains)
- **Hybrid Search** — Vector similarity + graph expansion + structural context for the richest results
- **Passive Learning** — Automatically extracts corrections, failures, decisions, and tool preferences from session transcripts
- **File Watching** — Auto-indexes code changes in real-time
- **Cross-Machine** — Remote `--server` flag for syncing from any machine on the network
- **Fast** — SQLite + sqlite-vec for local vector search, ONNX embeddings, Tree-sitter parsing at ~280µs/file

## Web Dashboard

Nellie includes a built-in web dashboard at `/ui` with real-time metrics, semantic search, checkpoint browsing, and an interactive knowledge graph explorer.

### Dashboard Overview
![Dashboard](docs/screenshots/dashboard.png)
Live stats, tool metrics, and activity feed with 10-second auto-refresh.

### Semantic & Hybrid Search
![Search](docs/screenshots/search.png)
Toggle between pure semantic search and hybrid search (vector + knowledge graph expansion).

### Checkpoint Browser
![Checkpoints](docs/screenshots/checkpoints.png)
Browse agent checkpoints with per-agent filtering, text search, and expandable state JSON.

### Knowledge Graph Explorer
![Graph](docs/screenshots/graph.png)
Interactive force-directed graph visualization with color-coded entity types. Click nodes to explore neighborhoods.

### Tool Metrics
![Metrics](docs/screenshots/metrics.png)
Per-tool and per-agent metrics: invocation counts, latency histograms, token savings estimates.

### Lessons Learned
![Lessons](docs/screenshots/lessons.png)

### Indexed Files
![Files](docs/screenshots/files.png)

## Get Started in 5 Minutes

### Quick Install (recommended)

```bash
git clone https://github.com/mmorris35/nellie.git && cd nellie
bash packaging/install-universal.sh
```

This handles everything: Rust toolchain, build tools, ONNX Runtime, embedding model, build, service setup, and bootstrap lessons. When it finishes, Nellie is running with all features enabled.

### Manual Build

**Prerequisites:** Rust 1.75+, C compiler, pkg-config, OpenSSL headers, libclang

```bash
# Ubuntu/Debian
sudo apt install -y build-essential pkg-config libssl-dev libclang-dev
```

```bash
git clone https://github.com/mmorris35/nellie.git && cd nellie
cargo build --release
./target/release/nellie setup          # downloads ONNX Runtime + embedding model
./target/release/nellie bootstrap      # imports starter lessons
```

### Connect to Claude Code

```bash
# Start the server (all features enabled)
./target/release/nellie serve \
  --host 0.0.0.0 --port 8765 \
  --data-dir ~/.local/share/nellie \
  --watch ~/projects \
  --enable-graph --enable-structural --enable-deep-hooks \
  --sync-interval 30

# In another terminal:
claude mcp add nellie --transport sse http://localhost:8765/sse --scope user
nellie hooks-install --server http://localhost:8765

# Verify
curl http://localhost:8765/health
nellie list-lessons    # should show bootstrap lessons
```

## Architecture

```
┌───────────────────────────────────────────────────────────────────────────┐
│                               Nellie                                       │
├───────────────────────────────────────────────────────────────────────────┤
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐   │
│  │  MCP API │ │ Embedding│ │   File   │ │Knowledge │ │  Tree-sitter │   │
│  │(SSE/HTTP)│ │  (ONNX)  │ │  Watcher │ │  Graph   │ │  Structural  │   │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ └──────┬───────┘   │
│       │            │            │             │               │           │
│  ┌────┴─────┐      │            │             │               │           │
│  │Deep Hooks│      │            │             │               │           │
│  │sync/inge │      │            │             │               │           │
│  └────┬─────┘      │            │             │               │           │
│       └────────────┼────────────┼─────────────┼───────────────┘           │
│                    ▼            ▼             ▼                            │
│  ┌────────────────────────────────────────────────────────────────────┐   │
│  │                  SQLite + sqlite-vec (embedded)                     │   │
│  │  vectors · chunks · lessons · checkpoints · graph · symbols · edges │   │
│  └────────────────────────────────────────────────────────────────────┘   │
└───────────────────────────────────────────────────────────────────────────┘
         │                                                    ▲
         ▼                                                    │
┌─────────────────────┐                              ┌────────────────┐
│  ~/.claude/memory/   │  ◄── nellie sync ──────────  │  Session       │
│  ~/.claude/rules/    │                              │  Transcripts   │
│  (native CC files)   │  ──── nellie ingest ──────► │  (.jsonl)      │
└─────────────────────┘                              └────────────────┘
```

## Knowledge Graph

Nellie's in-memory knowledge graph tracks relationships between entities and learns from outcomes over time. Enable it with `--enable-graph`.

### How It Works

When agents save lessons and checkpoints with structured metadata (tools used, problems encountered, solutions found), Nellie builds a graph of relationships. When you search, `search_hybrid` uses vector similarity *plus* graph traversal to surface related tools, solutions, and concepts you wouldn't find with vector search alone.

### Entity Types

| Type | Examples |
|------|----------|
| **Agent** | `claude`, `user/my-project` |
| **Tool** | `cargo`, `reqwest`, `git` |
| **Problem** | `OAuth timeout`, `WAL lock contention` |
| **Solution** | `use async/await`, `enable WAL2 mode` |
| **Concept** | `MCP`, `HTTP routing`, `embeddings` |
| **Person** | `Alice` |
| **Project** | `nellie`, `whag` |
| **Chunk** | Links to indexed code snippets |

### Relationship Types

| Relationship | Meaning |
|-------------|---------|
| `used` | Agent/Problem used a Tool |
| `solved` | Solution solved a Problem |
| `failed_for` | Solution failed for a Problem |
| `related_to` | Generic relationship |
| `derived_from` | Learned from a source |
| `depends_on` | Tool/Project depends on another |
| `knows` | Person knows a Concept/Tool |
| `prefers` | Agent/Person prefers a Tool/Approach |

### Confidence & Reinforcement

Every edge has a confidence score (0.0–1.0) that evolves based on outcomes:

- **New edges** start at 0.3 (provisional)
- **Success outcome** reinforces edges: confidence += 0.2
- **Failure outcome** weakens edges: confidence -= 0.15
- **2+ successes** confirms a provisional edge as permanent
- **Decay** applies over time (30-day half-life by default)
- **Garbage collection** removes edges below 0.05 confidence

This means the graph gets smarter the more you use it — useful relationships strengthen, bad ones fade away.

### Graph-Aware Checkpoints & Lessons

When saving checkpoints and lessons, include graph fields to feed the knowledge graph:

**Checkpoint graph fields:**
```json
{
  "agent": "user/my-project",
  "working_on": "Fix OAuth timeout",
  "state": { "..." },
  "tools_used": ["reqwest", "cargo"],
  "problems_encountered": ["OAuth timeout on production"],
  "solutions_found": ["increase connection pool size"],
  "graph_suggestions_used": ["edge_abc"],
  "outcome": "success"
}
```

**Lesson graph fields:**
```json
{
  "title": "Fix OAuth timeout",
  "content": "...",
  "tags": ["oauth", "timeout"],
  "severity": "critical",
  "solved_problem": "OAuth timeouts on production",
  "used_tools": ["reqwest"],
  "related_concepts": ["async/await", "HTTP client"]
}
```

### Bootstrapping

Seed the graph from existing lessons and checkpoints:

```bash
curl -X POST http://localhost:8765/mcp/invoke \
  -H "Content-Type: application/json" \
  -d '{"name": "bootstrap_graph", "arguments": {"mode": "dry_run"}}'

# Preview looks good? Apply it:
curl -X POST http://localhost:8765/mcp/invoke \
  -H "Content-Type: application/json" \
  -d '{"name": "bootstrap_graph", "arguments": {"mode": "execute"}}'
```

## Structural Code Search

Nellie v0.5.0 adds Tree-sitter AST parsing for structural code intelligence. Enable it with `--enable-structural`.

### What It Does

When structural analysis is enabled, Nellie parses every indexed file into an AST and extracts:
- **Functions, classes, methods** — with line numbers, signatures, and scope (which class a method belongs to)
- **Imports** — what each file depends on
- **Call sites** — which functions call which
- **Test functions** — identified by naming conventions (`test_*`, `Test*`, `it()`, `describe()`)

These become edges in the knowledge graph: `Calls`, `Contains`, `ImportedBy`, `Inherits`, `Tests`.

### Supported Languages

| Language | Extensions | Symbols Extracted |
|----------|-----------|-------------------|
| Python | `.py` | functions, classes, methods, imports, calls, test functions |
| TypeScript | `.ts`, `.tsx` | functions, arrow functions, classes, interfaces, imports, Jest tests |
| JavaScript | `.js`, `.jsx` | functions, arrow functions, classes, imports, calls |
| Rust | `.rs` | functions, structs, enums, traits, impl methods, use declarations, `#[test]` |
| Go | `.go` | functions, methods, type declarations, imports, `Test*` functions |

### New MCP Tools

| Tool | Use Case |
|------|----------|
| `get_blast_radius` | **"What breaks if I change this?"** — Given changed files, returns affected symbols, callers, and test files |
| `query_structure` | **"Who calls this function?"** — Query callers, callees, importers, inheritors, tests, contains |
| `get_review_context` | **"Summarize this PR"** — Token-optimized structural summary (<200 tokens) |

### Example: Blast Radius Before a PR

```bash
curl -X POST http://localhost:8765/mcp/invoke \
  -H "Content-Type: application/json" \
  -d '{"name": "get_blast_radius", "arguments": {"changed_files": ["src/server/mcp.rs"], "depth": 2}}'
```

Returns: affected symbols with file paths and line numbers, deduplicated list of affected files, and test files that should be run.

### Performance

- **~280µs per file** for AST parsing + symbol extraction
- **<2 seconds** incremental re-index for 2000-file projects (only changed files re-parsed)
- **<500ms** blast radius queries
- Grammars compiled into the binary — no runtime download

## MCP Integration

Nellie implements the [Model Context Protocol](https://modelcontextprotocol.io/) for AI assistant integration.

### OpenClaw / Claude Code

Add to your MCP configuration:
```yaml
mcp:
  servers:
    nellie:
      transport: sse
      url: http://localhost:8765/sse
```

### Available Tools

**Search:**

| Tool | Description |
|------|-------------|
| `search_code` | Semantic search across indexed code |
| `search_hybrid` | Vector search + graph expansion for richer context |
| `search_lessons` | Find lessons by natural language or exact terms (keyword + vector fusion, see below) |
| `search_checkpoints` | Search checkpoints by content |

**Memory:**

| Tool | Description |
|------|-------------|
| `add_lesson` | Record a lesson learned (with optional graph fields) |
| `list_lessons` | List all lessons |
| `delete_lesson` | Remove a lesson by ID |
| `add_checkpoint` | Save agent working context (with optional graph fields) |
| `get_recent_checkpoints` | Get recent checkpoints, optionally filtered by agent |

**Knowledge Graph:**

| Tool | Description |
|------|-------------|
| `query_graph` | Query the graph directly — find entities, traverse relationships |
| `bootstrap_graph` | Seed the graph from existing lessons and checkpoints |

**Status & Indexing:**

| Tool | Description |
|------|-------------|
| `get_status` | Server stats (chunks, files, lessons) |
| `get_agent_status` | Agent-specific status (idle/in_progress, checkpoint count) |
| `index_repo` | Index a specific directory |
| `trigger_reindex` | Re-index a specific path |
| `diff_index` | Incremental index comparing mtimes |
| `full_reindex` | Clear and rebuild entire index |

**Structural Search** (requires `--enable-structural`):

| Tool | Description |
|------|-------------|
| `get_blast_radius` | Calculate code change impact — which symbols are affected |
| `query_structure` | Query function/class relationships — callers, callees, definitions |
| `get_review_context` | Get semantic context for code review of changed files |

### How lesson search ranks results

`search_lessons` (MCP) and `GET /api/v1/lessons/search` combine two rankings:

- **Keyword**: BM25 over each lesson's title, content and tags (SQLite FTS5,
  Porter stemming). This finds exact identifiers an embedding model blurs:
  error codes, message ids, commit hashes, file names, hostnames.
- **Vector**: similarity between the query and lesson embeddings.

Each ranking contributes its top `max(limit, 10)` lessons, and the union is
ordered by Reciprocal Rank Fusion: a lesson scores the sum of `1 / (60 + rank)`
over the rankings it appears in. Every query word is quoted before it reaches
FTS5, so operators (`AND`, `NEAR`, `*`, `col:`, `-`, quotes, parentheses) are
searched as text and cannot change or break the query. A query of only common
words (or no words) is ranked by vectors alone; without an embedding service
the REST endpoint ranks by keywords alone (`search_type: "text"`).

What the result fields mean:

| Field | Meaning |
|-------|---------|
| `score` | Fused relevance in `[0, 1]`: the lesson's RRF sum divided by the largest possible sum, `2 / 61` (first in both rankings). Results are ordered by it and, because the denominator is fixed, it is comparable across queries. `1.0` = first in both rankings; first in one ranking and absent from the other ≈ `0.5`; when only one ranking runs (no embedding service, or a query of only common words) the top hit scores `0.5`. It is not a cosine similarity. |
| `similarity` | Cosine similarity between the query and lesson vectors, or `null` if the lesson was found by keyword search only. |
| `keyword_rank` | 1-based position in the keyword (BM25) ranking, or `null` if the lesson was found by vector search only. |
| `distance` (MCP) | L2 distance between the query and lesson vectors (`0..2`), or `null` if the lesson was found by keyword search only. |
| `search_type` (REST) | `hybrid` (both rankings), `text` (no embedding service: keywords, then a substring match whose results have no `score`), `none` (empty query). |

## REST API

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check with version |
| `/sse` | GET | MCP SSE transport |
| `/mcp/tools` | GET | List available tools |
| `/mcp/invoke` | POST | Invoke MCP tool |
| `/api/v1/dashboard` | GET | Dashboard stats |
| `/api/v1/search` | GET | Semantic code search |
| `/api/v1/search/hybrid` | GET | Hybrid search (vector + graph) |
| `/api/v1/lessons` | GET/POST | List or add lessons |
| `/api/v1/lessons/search` | GET | Search lessons (`q`, `limit`; keyword + vector fusion) |
| `/api/v1/lessons/{id}` | GET | Fetch a lesson; old ids point to their successor (see below) |
| `/api/v1/lessons/{id}` | DELETE | Delete a lesson (`successor`, `reason` optional; leaves a tombstone) |
| `/api/v1/checkpoints` | GET | List checkpoints |
| `/api/v1/agents` | GET | List agents |
| `/api/v1/graph` | GET | Knowledge graph query |
| `/api/v1/metrics` | GET | Tool metrics |
| `/api/v1/files` | GET | Indexed files |
| `/api/v1/activity` | GET | Activity stream |

### Mention guard (lessons and checkpoints)

Lesson and checkpoint text is quoted into prompts, and Claude Code expands an
at-sign file mention in a prompt into a file read. So every lesson and
checkpoint write runs through one server-side guard (`nellie::guard`, called
from the storage layer, below REST and both MCP transports):

| Text | Result |
|---|---|
| an at-sign introduces a path: `~`, `/`, `.`, a token with `\`, a slash-token that is not a scoped package name (`scripts/run.sh`, `a/b/c`, `a/../b`, `Types/node`), or a file name (`name.ext`, the extension starting with a letter) | refused: `422` (MCP: an error result) with `{"error":"mention_refused","field":"content","offset":12,"fix":"write 'at-sign /path' in words"}`; nothing stored, no embedding |
| an at-sign introduces a bare name (`skippy`, no dot or slash) | stored; the success body gains `"warnings":[{"field":"content","offset":4,"kind":"bare_at_name"}]` |
| an at-sign introduces a scoped package name (`scope/name`: one slash, lowercase `[a-z0-9_-]` segments, no dot except one that ends the token, as in `types/node.` at a sentence end) | stored; the success body gains a warning with `"kind":"scoped_at_name"` |
| an at-sign preceded by a word char or dot (`liam@example.com`, `user@host:/path`) | not a mention; stored as usual |

`field` names the request field (`title`, `content`, `tags[1]`, `working_on`,
`state.done[1]`: every string inside a checkpoint's `state` is walked), and
`offset` is the byte offset of the at-sign in it. The matched text is not
echoed. Every string field is scanned, including the MCP graph fields
(`solved_problem`, `used_tools`, ...). Clients must check the HTTP status: a
`422` means the write did not land. `nellie scan-mentions` prints read-only
counts of stored rows the guard would refuse or flag.

### Lesson ids and tombstones

Lessons cannot be edited in place, so retitling one means deleting it and
adding a new lesson, which gets a new id. Deleting a lesson leaves a
*tombstone*: its old id, optionally the id of the lesson that replaced it,
and a reason. Notes and docs that cite an old id keep working:

| `GET /api/v1/lessons/{id}` | Response |
|----------------------------|----------|
| Live lesson | `200`, the lesson (same fields as list items) |
| Deleted, replaced by a live lesson | `301`, `Location: /api/v1/lessons/<successor>`, body `{"id", "status": "moved", "successor_id", "chain", "reason"}` |
| Deleted, no live successor | `410`, body `{"id", "status": "deleted", "reason", "chain", "broken"}` |
| Prefix matches more than one lesson or tombstone | `409`, body `{"id", "status": "ambiguous", "live_candidates", "candidates"}` |
| Unknown | `404`, body `{"id", "status": "not_found"}` |

Successors can themselves be replaced; the lookup follows the chain (up to 10
hops, stopping on a cycle) and `chain` lists the ids it passed through, ending
at the live lesson. `broken` says why a chain stopped: `no_successor`,
`dead_end`, `cycle` or `too_deep`. Clients that do not follow redirects still
get the successor in the body. Ids of 8 or more characters also match as
prefixes, in both directions: a short id such as `7811fa8b` finds the live
lesson or tombstone whose id starts with it, and a tombstone recorded under a
short id matches any longer id that starts with it. An exact match always
wins; if a prefix matches more than one, the response is `409` and nothing is
guessed. Each tombstone carries `created_at` and `updated_at`, which changes
when its successor or reason is re-pointed. Search never returns deleted
lessons.

`DELETE /api/v1/lessons/{id}?successor=<id>&reason=<text>` records the
successor, which must resolve to another live lesson (a unique id prefix of
8+ characters is accepted), otherwise the request fails with `400` and
nothing is deleted. Without `successor` the tombstone records a plain
deletion. Deleting an unknown id returns `404`. The MCP `delete_lesson` tool
takes the same optional `successor` and `reason` arguments.

To record lessons deleted before tombstones existed, import a map:

```bash
nellie tombstones import map.tsv
```

The file is TSV with the header `old_id<TAB>new_id<TAB>why`; leave `new_id`
empty for a deletion with no successor. Rows whose `old_id` is still a live
lesson are skipped, an 8+ character `new_id` prefix is expanded to the full
id when it matches one live lesson, and rerunning the import updates rows in
place. It prints counts (`imported`, `updated`, `unchanged`, `skipped_live`,
`unresolved_successor`, `invalid`) and lists the skipped and unresolved ids.

## Configuration

### CLI Options

```bash
# Server
nellie serve [OPTIONS]
  --host <HOST>          Bind address [default: 127.0.0.1]
  --port <PORT>          Port [default: 8765]
  --data-dir <DIR>       Data directory [default: ~/.local/share/nellie]
  --watch <DIRS>         Directories to watch (comma-separated)
  --enable-graph         Enable the knowledge graph (Nellie-V)
  --enable-deep-hooks    Enable background transcript watcher
  --enable-structural    Enable structural code search (Python, Rust, TypeScript/JavaScript)
  --sync-interval <MIN>  Periodic sync interval in minutes [default: 30]
  --max-result-limit <N> Max limit for REST result lists, 1-100000 [default: built-in caps]
  --log-level <LEVEL>    Log level: trace/debug/info/warn/error [default: info]

# Setup — download ONNX Runtime and embedding model (for manual builds)
nellie setup [--skip-runtime] [--skip-model] [--data-dir DIR]

# Indexing — index a directory of code
nellie index <path> [--local]  # --local forces local embeddings (no server needed)

# Re-embed — rebuild the vector index with the current embedding settings (Nellie stopped)
nellie reembed [--drop-old] [--embedding-threads N] [--batch-size N]
nellie reembed --no-switch     # build only; safe while the previous version still serves

# Tombstones — record old lesson ids and their successors from a TSV map
nellie tombstones import <file.tsv>

# Deep Hooks — Claude Code native memory integration
nellie sync [--rules] [--dry-run] [--budget N] [--server URL]
nellie ingest <file|--project DIR> [--since 1h] [--dry-run] [--server URL]
nellie inject --query <QUERY> [--limit N] [--threshold F] [--timeout MS] [--server URL] [--dry-run]
nellie hooks-install       # Wire up SessionStart + Stop hooks (includes UserPromptSubmit)
nellie hooks-uninstall     # Remove Nellie hooks (preserves others)
nellie hooks-status [--json]  # Check hook health
```

### Environment Variables

| Variable | Description |
|----------|-------------|
| `NELLIE_DATA_DIR` | Data directory path [default: ~/.local/share/nellie] |
| `NELLIE_HOST` | Bind address |
| `NELLIE_PORT` | Server port |
| `NELLIE_ENABLE_GRAPH` | Enable knowledge graph (`true`/`false`) |
| `NELLIE_MAX_RESULT_LIMIT` | Maximum `limit` accepted by REST endpoints that return result lists (1-100000). Unset keeps the built-in caps: 100 for search endpoints, 200 for file/lesson/checkpoint listings, 500 for `/api/v1/graph`. When set, it replaces all of those caps. Same as `--max-result-limit`. |
| `RUST_LOG` | Log level |

## Service Setup

### macOS (launchd)

```bash
# The installer creates this automatically, or manually:
cat > ~/Library/LaunchAgents/com.nellie-rs.plist << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key><string>com.nellie-rs</string>
    <key>ProgramArguments</key>
    <array>
        <string>~/.nellie-rs/nellie</string>
        <string>serve</string>
        <string>--enable-graph</string>
        <string>--watch</string>
        <string>~/code</string>
    </array>
    <key>RunAtLoad</key><true/>
    <key>KeepAlive</key><true/>
</dict>
</plist>
EOF
launchctl load ~/Library/LaunchAgents/com.nellie-rs.plist
```

### Linux (systemd)

```bash
systemctl --user enable nellie
systemctl --user start nellie
sudo loginctl enable-linger $USER  # Start on boot without login
```

## Multi-Machine Sync with Syncthing

For teams or multi-machine setups, use [Syncthing](https://syncthing.net/) to keep code synchronized:

```
BigDev (source) <-> server <-> workstation <-> laptop
                         |
                    Nellie indexes
                    local copy
```

Nellie watches local directories — Syncthing handles the sync. This avoids slow network filesystem issues (NFS/SMB).

## Indexing Best Practices

### Manual Indexing Tools

When file watching is unreliable (network mounts, large repos), use manual indexing:

| Tool | Use Case |
|------|----------|
| `index_repo` | Index a directory on demand — best for agent startup |
| `diff_index` | Incremental sync comparing mtimes — fast for routine updates |
| `full_reindex` | Nuclear option — clears and rebuilds entire index |

**Tip**: Call `index_repo` when starting work on a repo to ensure Nellie has fresh context.

### Network Filesystem Limitation

**macOS fsevents do not work on NFS/SMB mounts**. The file watcher will start but receive zero events.

**Solutions:**
1. **Syncthing** (recommended) — Sync to local disk, Nellie watches local copy
2. **Polling** — Use `diff_index` via cron/heartbeat for periodic updates
3. **Manual** — Call `index_repo` when you know files changed

## Performance

- **Query latency**: <100ms for 100k+ chunks
- **Indexing**: ~1000 files/minute
- **Memory**: ~500MB for 100k chunks
- **Embedding model**: all-MiniLM-L6-v2 (90MB ONNX)

## Building from Source

**Prerequisites**: Rust 1.75+, C compiler, pkg-config, OpenSSL dev headers, libclang-dev

```bash
# Ubuntu/Debian prerequisites
sudo apt install -y build-essential pkg-config libssl-dev libclang-dev

# macOS prerequisites — Xcode Command Line Tools
xcode-select --install  # skip if already installed
```

```bash
# Clone
git clone https://github.com/mmorris35/nellie.git
cd nellie

# Build
cargo build --release

# Download ONNX Runtime + embedding model
./target/release/nellie setup

# Run tests
cargo test

# Run with debug logging and graph enabled
RUST_LOG=debug cargo run -- serve --enable-graph --watch .
```

## Roadmap

- [x] [Web Dashboard UI](https://github.com/mmorris35/nellie-rs/issues/21) — shipped in v0.3.0
- [x] Deep Hooks — Claude Code native memory integration — shipped in v0.4.0
- [x] Cross-machine sync (`--server` flag) — shipped in v0.4.0
- [x] [Structural Code Search](https://github.com/mmorris35/nellie-rs/issues/40) — Tree-sitter AST parsing, blast-radius, call graphs — shipped in v0.5.0
- [x] MCP `_meta` maxResultSizeChars — no more truncated results — shipped in v0.5.0
- [ ] [PDF Text Extraction](https://github.com/mmorris35/nellie-rs/issues/22)
- [ ] Multi-tenant support
- [ ] Cross-repo structural edges
- [ ] Dead code detection

## How To: Set Up Claude Code with Nellie

There are two ways to use Nellie with Claude Code. **Deep Hooks** (recommended) makes everything automatic. **MCP Tools** give you explicit control for search and manual saves.

### Option A: Deep Hooks (Recommended)

Deep Hooks integrates Nellie directly into Claude Code's native file system. Lessons and checkpoints become memory files that load automatically at session start. Transcripts are mined for new knowledge at session end.

**On the Nellie server (local):**
```bash
nellie hooks-install
```

**On remote machines (most common):**
```bash
ln -sf /path/to/nellie ~/.local/bin/nellie
nellie hooks-install --server http://<NELLIE_HOST>:8765
```

The install bakes the server URL into hook commands, runs an initial sync, creates the memory directory, and warns if `nellie` isn't on PATH.

**Verify:**
```bash
nellie hooks-status
```

You should see checkmarks for all components and a populated `last_sync_time`.

### Option B: MCP Tools (Explicit Control)

MCP tools are still available for direct search, manual lesson/checkpoint saves, and knowledge graph queries. You can use both Deep Hooks and MCP tools together.

```bash
claude mcp add nellie --transport sse http://<NELLIE_HOST>:8765/sse --scope user
```

This gives Claude Code access to `search_hybrid`, `add_lesson`, `add_checkpoint`, `query_graph`, and all other MCP tools listed below.

### What This Gets You

- **Zero-effort context recovery** — Every session starts with Nellie knowledge pre-loaded as memory files and rules
- **Passive learning** — Session transcripts are automatically mined for lessons (corrections, failures, decisions)
- **Critical lessons become rules** — Important knowledge loads into every relevant session as `~/.claude/rules/` files
- **Memory deduplication & decay** — Duplicates are merged, stale entries fade, budget enforcement prevents bloat
- **Semantic code search** — Claude searches your codebase before asking you questions (via MCP)
- **Knowledge graph** — Relationships between tools, problems, and solutions get smarter over time
- **Cross-machine** — `--server` flag lets any machine sync from a central Nellie instance

See [Claude Code + Nellie Setup Guide](docs/CLAUDE_NELLIE_SETUP.md) for the full CLAUDE.md template.

## Prompt-Aware Context Injection

Nellie v0.5.1 adds **context injection** — automatically surfacing relevant lessons before Claude processes each prompt.

### What It Does

When you install Nellie hooks, the `UserPromptSubmit` hook runs just before Claude sees your prompt. It:
1. Extracts your prompt text
2. Searches Nellie for relevant lessons, code, and past solutions
3. Writes matching results to a temporary rules file (`~/.claude/rules/nellie-inject.md`)
4. Claude loads these rules automatically before processing your prompt

This means relevant knowledge is always **in context for every prompt**, without you having to remember to search.

### Configuration

Injection happens automatically via `hooks-install`, but you can customize it:

```bash
# Install with default settings (3 results, 0.6 threshold, 500ms timeout)
nellie hooks-install

# Or customize via the UserPromptSubmit hook in ~/.claude/settings.json
# The hook runs: nellie inject --query "$CC_USER_PROMPT" --limit 3 --threshold 0.6 --timeout 1000
```

### Manual Injection

You can also run injection manually for testing:

```bash
# Test injection without writing files (dry-run)
nellie inject --query "how do I use Nellie?" --dry-run

# Run against a remote Nellie instance
nellie inject --query "authentication" --server http://localhost:8765

# Control relevance threshold (0.0–1.0, default 0.6)
nellie inject --query "test" --threshold 0.8

# Control timeout in milliseconds (default 500ms)
nellie inject --query "test" --timeout 1000
```

### How Injection Deduplicates

Nellie is smart about not re-injecting knowledge you already have in your session memory. Before writing the injection file, it:
1. Reads your existing memory files from `~/.claude/projects/<project>/memory/`
2. Extracts lesson names from their frontmatter
3. Filters out any search results that match existing names
4. Only injects novel knowledge

This prevents the same lesson from being loaded twice.

## Bootstrapping a New Nellie Instance

When you spin up a fresh Nellie, it has no lessons, no checkpoints, and no self-knowledge. Feed it [`NELLIE.md`](NELLIE.md) to seed it with Nellie's own philosophy, usage patterns, and hook configurations.

**In a Claude Code session connected to the new instance:**

```
Read NELLIE.md from this repo and use it to teach this Nellie about itself.
Save the key sections as lessons:
1. The Flywheel — what Nellie is and why it matters
2. Search Before Acting — the most important usage rule
3. Environmental Nellie — the vision for passive learning
4. Hooks — how to wire Nellie into the agent lifecycle automatically
```

This gives the new instance foundational self-knowledge so agents using it understand not just the API, but the purpose behind it. The mechanical usage docs (connection info, curl examples, tool reference) are also in `NELLIE.md` — one file bootstraps the whole thing.

## Documentation

- [How Nellie Works](docs/HOW_NELLIE_WORKS.md) — Plain-language guide for non-technical readers
- [Knowledge Graph Details](docs/NELLIE_V_GRAPH.md) — Deep dive into graph architecture
- [Agent Integration Guide](docs/AGENT_GUIDE.md) — For AI agents installing and using Nellie
- [Claude Code Setup](docs/CLAUDE_NELLIE_SETUP.md) — Nellie integration for Claude Code
- [Operator Guide](docs/OPERATOR_GUIDE.md) — For sysadmins deploying Nellie

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

## Links

- [GitHub Releases](https://github.com/mmorris35/nellie-rs/releases)
- [Issues](https://github.com/mmorris35/nellie-rs/issues)
