# Knowledge Brain (B.R.A.I.N)

> **Persistent, verifiable memory layer for AI agents enabling zero-transcript cross-agent handover, deterministic storage routing, structured bug tracking, and verified forgetting.**

---

## 1. System Overview

Knowledge Brain decouples agent state from ephemeral LLM chat transcripts. Instead of feeding agents ever-growing conversation logs that degrade context windows, Knowledge Brain provides an authoritative memory store that decides:
- **What to remember**: Strict extraction schemas for facts, decisions, preferences, tasks, and experiences.
- **Where to store it**: Deterministic routing to PostgreSQL (canonical truth), pgvector (semantic search), Redis (temporary working context with TTL), and Neo4j (relationship graph).
- **How to retrieve it**: Relevance-gated composite scoring (recency, trust, epistemic state) with token budgeting and abstention on weak evidence.
- **How to resume tasks across agent vendors**: Durable, versioned checkpoints in PostgreSQL allow a fresh agent (e.g. GitHub Copilot) to resume work from another agent (e.g. Google Antigravity) without sharing raw transcripts.
- **How to track defects**: Verification gates for bug fixes requiring automated test evidence before marking status as `verified`.
- **How to forget**: 3-way multi-store deletion (PostgreSQL, pgvector, Redis, Neo4j, Markdown) with cryptographic deletion receipts.
- **Human visualization**: Idempotent projections to an Obsidian Markdown vault with graph view.
- **Human-in-the-Loop Conflict Resolution**: Mandatory human approval gates pause ambiguous or high-impact knowledge contradictions before modifying active canonical truth. See [Conflict Approval Guide](docs/HUMAN_CONFLICT_APPROVAL.md).
- **Proactive AI Agent Checkpointing**: Automatically monitors agent context window usage and updates `checkpoint.md` before agents lose context or hit compaction. See [Proactive Checkpointing Guide](docs/PROACTIVE_CHECKPOINTING.md).

---

## 2. Architecture & Storage Responsibilities

```text
       Ingestion / API / FastMCP
                  │
                  ▼
       Deterministic Router (core/router/)
       ┌──────────┬──────────┬──────────┐
       ▼          ▼          ▼          ▼
   PostgreSQL  pgvector    Redis      Neo4j
   (Canonical  (Semantic (TTL Session  (Derived
    Store)      Index)     Context)     Graph)
       │
       ▼
   Projections: bug_knowledge/ & obsidian_vault/
```

- **PostgreSQL 16**: Authoritative canonical source of truth for memories, sources, tasks, checkpoints, deletions, bugs, attempts, fixes, and MCP call logs.
- **pgvector**: Cosine similarity (`<=>`) semantic vector search on normalized embeddings within PostgreSQL.
- **Redis 7**: Working memory, temporary agent scratchpads, and intermediate tool context with enforced TTL. Durable checkpoints never rely solely on Redis.
- **Neo4j 5 Community**: Graph traversal for entity-memory networks (`Project`, `Technology`, `Decision`, `Memory`, `Task`). All nodes reference canonical PostgreSQL UUIDs.
- **Obsidian**: Human-facing Markdown projections (`obsidian_vault/` and `bug_knowledge/`) with `[[wiki-links]]` for Obsidian Graph View.

---

## 3. FastMCP Tool Interface

Knowledge Brain exposes 12 FastMCP tools and 1 workflow prompt:

| Tool Name | Parameters | Purpose |
| :--- | :--- | :--- |
| `memory_ingest` | `content`, `source_type`, `author`, `lifetime` | Ingests observations, extracts structured memories, and routes them. |
| `memory_search` | `query`, `limit`, `token_budget`, `min_relevance` | Hybrid vector + structured retrieval with provenance and budgeting. |
| `memory_forget` | `scope`, `reason`, `requested_by` | Verified forgetting across all stores with deletion receipt. |
| `task_checkpoint` | `task_id`, `state`, `agent` | Persists versioned, durable execution state to PostgreSQL. |
| `task_resume` | `task_id`, `token_budget` | Generates a compact resumption context for a fresh agent. |
| `bug_report` | `title`, `symptom`, `location`, `severity` | Records structured defects with initial investigation state. |
| `bug_log_attempt`| `bug_id`, `hypothesis`, `action`, `outcome` | Append-only logging of investigation attempts (failed/partial/success). |
| `bug_record_fix` | `bug_id`, `summary`, `verification` | Records fixes; requires automated proof to transition to `verified`. |
| `bug_search` | `query`, `status`, `severity` | Searches bug database with regression and duplicate detection. |
| `graph_query` | `cypher_query`, `parameters` | Read-only parameterized Cypher query on Neo4j knowledge graph. |
| `graph_get_neighbors` | `node_id`, `direction` | Retrieves 1-hop connected entities for a memory or decision. |
| `graph_sync_outbox` | None | Flushes pending transactional outbox events to Neo4j. |
| **Prompt**: `resume_task` | `task_id` | MCP prompt that injects latest checkpoint and matching bug history. |

All MCP invocations automatically log metrics (`tokens_in`, `tokens_out`, `latency_ms`, `agent`, `tool`) to the `call_log` table.

---

## 4. Cross-Agent Handover Benchmark

We evaluated cross-agent handover on a deterministic **FastAPI Task Management REST API** task between **Agent A (Google Antigravity)** and **Agent B (GitHub Copilot)**:

| Variant | Input Tokens | Dead-End Repeats | Steps Contradicted | Final Test Pass Rate |
| :--- | :---: | :---: | :---: | :---: |
| **KB Handover (No Transcript)** | **221** | **0** | **0** | **100% (Passed)** |
| **Full Transcript Baseline** | 1,241 | 0 | 0 | 100% (Passed) |
| **No Prior Context Baseline** | 0 | 3 | 2 | 0% (Failed) |

- **Token Reduction**: Knowledge Brain achieved an **82.2% reduction in prompt tokens** compared to passing the full conversation transcript.
- **Correctness**: Zero dead-ends or repeated attempts; Agent B immediately resumed from the failing test recorded by Agent A and completed the implementation.

---

## 5. Verification Checklist (Section M)

- [x] **Redis stores temporary context with TTL**: Verified in `tests/integration/test_multi_store_routing.py` and `test_infrastructure.py`.
- [x] **PostgreSQL stores canonical persistent memories**: Verified across 12 canonical tables and constraints.
- [x] **pgvector enables semantic retrieval**: Cosine distance `<=>` queries verified in `tests/integration/test_retrieval_pipeline.py`.
- [x] **Neo4j represents meaningful relationships**: Cypher relationship sync and node linking verified in `test_multi_store_routing.py`.
- [x] **Deterministic routing selects storage destinations**: Tested in `tests/unit/test_router.py`.
- [x] **Provenance, trust, and versioning work**: Verified in `tests/unit/test_provenance_rules.py`.
- [x] **Retrieval respects token budgets and abstains when evidence is weak**: Verified in `tests/unit/test_retrieval_budget.py`.
- [x] **Checkpoints survive service restart**: Verified with mid-run Docker container restarts in `test_persistence.py` and 30-session scenario.
- [x] **Cross-agent resume works without transcript transfer**: Validated in `tests/scenarios/test_benchmark_handover.py`.
- [x] **Bug reports, failed attempts, and fixes are preserved**: Verified in `tests/unit/test_bug_verification_gate.py` and `test_bug_markdown_sync.py`.
- [x] **Separate bug/fix Markdown files are generated and synchronized**: Verified in `bug_knowledge/` projections.
- [x] **Fix verification requires evidence or approval**: Verified gate rules prevent `verified` status without test proof.
- [x] **Deletion is verified across PostgreSQL, pgvector, Redis, Neo4j, and Markdown projections**: Verified in `tests/integration/test_verified_forgetting.py`.
- [x] **The 30-session scenario passes**: 30-session end-to-end integration scenario verified in `tests/scenarios/test_thirty_sessions.py` with report in `session_scenario_report.json`.
- [x] **All three benchmark variants execute**: Verified in `tests/scenarios/test_benchmark_handover.py` with report in `benchmark_report.json`.
- [x] **Results are reproducible and based on actual runs**: All 63 automated tests pass deterministically.

---

## 6. Quick Start

### Prerequisites
- Docker & Docker Compose
- Python 3.11+
- Virtual environment with requirements: `pip install -r requirements.txt`

### 1. Launch Infrastructure
```bash
docker-compose up -d
```
Containers started:
- `brain_postgres` on port `5432`
- `brain_redis` on port `6379`
- `brain_neo4j` on ports `7474` (HTTP) and `7687` (Bolt)

### 2. Configure Environment
```bash
cp .env.example .env
```

### 3. Run Automated Tests
```bash
pytest -v
```

### 4. Sync Obsidian Vault
```bash
python scripts/sync_obsidian.py
```
Open `obsidian_vault/` in Obsidian to view notes and interact with the knowledge graph.

### 5. Start FastMCP Server or REST API
```bash
# REST API
python -m uvicorn api:app --host 0.0.0.0 --port 8000

# FastMCP Server
python mcp_server.py
```
