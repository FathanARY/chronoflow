# ChronoFlow — Product Requirements Document (PRD)

- **Product Name:** ChronoFlow
- **Category:** Visual AI Workflow Orchestration, Time-Travel Debugging, and Integrated Evaluation Studio
- **Repository:** `https://github.com/FathanARY/chronoflow`
- **Document Status:** Final Specification (Full Mature Build — No MVP Cuts)
- **Target Architecture:** Hybrid Monorepo (Next.js App Router + React Flow Frontend; Python 3.12 FastAPI + Custom Async Graph Execution Engine + Redis/ARQ + PostgreSQL 16/`pgvector`)
- **Last Updated:** 2026-12-27

---

## 1. Executive Summary & Product Vision

### 1.1 Vision
**ChronoFlow** is a full-featured, developer-grade visual AI workflow orchestration studio that combines node-based workflow engineering, natural-language workflow synthesis, deterministic time-travel debugging, native hybrid RAG, sandboxed code execution, Model Context Protocol (MCP) tool integration, and automated evaluation pipelines in a single cohesive platform.

Traditional workflow automation platforms (such as n8n or Zapier) treat AI as an opaque HTTP call, lack reproducible state snapshots, force developers to re-run entire expensive pipelines when iterating on a downstream prompt, and provide no integrated regression testing or observability. Conversely, code-only agent frameworks lack visual clarity, operational approval gates, and accessible publishing interfaces.

ChronoFlow bridges this gap with a **Light-First Clean Studio** aesthetic (inspired by Figma and Notion, with full Dark Mode support) backed by a **custom Python asynchronous graph execution engine** engineered from the ground up for transparency, determinism, and production reliability.

### 1.2 Target Personas
1. **AI Engineer:** Designs multi-step agentic workflows, iterates on prompts/models/schemas using Time-Travel Replay, connects MCP tool servers, builds hybrid RAG pipelines, and validates workflow quality via the Evals & Regression Lab before publishing.
2. **AI Automation Engineer:** Connects triggers (Webhooks, Cron, Forms), Playwright web scrapers, sandboxed Python/JS scripts, Human-in-the-Loop (HITL) approval gates, and external SaaS APIs into resilient production automations.
3. **Operations / Team Reviewer:** Reviews paused HITL approval requests, overrides payloads when anomalies occur, monitors cost/latency dashboards, and uses published Form/Chat Mini-Apps without touching graph internals.
4. **External Technical Evaluator / Recruiter:** Explores pre-seeded showcase workflows, tests Prompt-to-Workflow synthesis, forks historical runs via Time-Travel Replay, and inspects Eval A/B matrices immediately via optional `DEMO_MODE` (zero paid API keys required).

### 1.3 Core Flagship Pillars (Full Build Scope)
All six pillars below are first-class, mandatory components of the complete build:

| # | Pillar | Core Capability |
|---|---|---|
| 1 | **Custom Async Graph Execution Engine** | Python-native orchestrator supporting DAGs, bounded cyclic agentic loops, parallel fan-out/fan-in, sub-workflows, immutable PostgreSQL step checkpoints, HITL pause/resume, and real-time streaming. |
| 2 | **Prompt-to-Workflow Copilot** | Natural-language synthesis into validated visual node graphs, conversational patch-based graph editing with preview diff, auto-layout, and one-click failed-node auto-repair. |
| 3 | **Time-Travel Replay & State Forking** | Click any historical node `N`, edit its inputs/prompt/model/config, fork execution from `N` while hydrating steps `1..N-1` from immutable checkpoints at zero re-execution cost, and compare Run A vs Run B side-by-side. |
| 4 | **Built-in Evals & Regression Lab** | Manage golden test datasets, run deterministic + LLM-as-a-Judge evaluators across workflow versions/models, visualize A/B pass/fail matrices, and gate publishing on quality regressions. |
| 5 | **Multi-Provider AI, Native Hybrid RAG & MCP** | Unified BYOK gateway (OpenAI, Anthropic, Gemini, OpenRouter, Ollama) + deterministic Mock Demo Mode, strict JSON Schema auto-repair, PostgreSQL `pgvector` + FTS hybrid RAG, 30 first-party nodes, dedicated isolated Code Sandbox, Headless Playwright, and native MCP Client support. |
| 6 | **Versioning, Observability & One-Click Publishing** | Git-style immutable workflow versions with visual diffs and rollback, YAML/JSON import/export, interactive trace flamegraphs with token/USD telemetry + OTLP export, and automatic publishing as REST/SSE APIs, HMAC Webhooks, and shareable Form/Chat Mini-Apps. |

---

## 2. System Architecture & Monorepo Topology

### 2.1 High-Level Architecture

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        WEB["Next.js 15 Studio Web App\n(React Flow, Zustand, TanStack Query)"]
        APP["Published Shareable Mini-Apps\n(Form & Chat Runners)"]
        EXT["External Consumers\n(REST/SSE API & Webhooks)"]
    end

    subgraph ControlPlane["Control Plane — services/api (FastAPI, Python 3.12)"]
        REST["REST API (/api/v1/*)"]
        WS["WebSocket & SSE Gateway"]
        AUTH["Auth, RBAC & AES-256-GCM Vault"]
        COPILOT["Prompt-to-Workflow Copilot Engine"]
        EVAL_API["Evals & Analytics Coordinator"]
    end

    subgraph DataPlane["Execution & Worker Plane"]
        REDIS[("Redis 7\nARQ Job Queue, Streams, Pub/Sub, Rate Limits")]
        WORKER["services/worker\nCustom Async Graph Execution Engine\n(DAG + Bounded Loops + Checkpointer + Scheduler)"]
        SANDBOX["services/sandbox\nIsolated Code Runner Container\n(Non-root, No-Egress, ulimits)"]
        BROWSER["services/browser\nHeadless Playwright Chromium Pool\n(SSRF Guarded)"]
    end

    subgraph Storage["Persistence Layer"]
        PG[("PostgreSQL 16 + pgvector\nRelational State, Checkpoints, RAG HNSW+FTS, Audit")]
        BLOB[("Artifact Object Storage\nLocal Volume / S3-Compatible MinIO\n(Large Payloads, Docs, Screenshots)")]
    end

    subgraph External["External Gateways"]
        LLM["Multi-Provider LLM Gateway\n(OpenAI, Anthropic, Gemini, OpenRouter, Ollama, Mock)"]
        MCP["External MCP Servers\n(SSE / Streamable HTTP)"]
        SAAS["SaaS & HTTP Targets\n(Slack, Discord, Telegram, GitHub, Notion, SMTP)"]
    end

    WEB <--> REST
    WEB <--> WS
    APP <--> REST
    APP <--> WS
    EXT <--> REST

    REST --> AUTH
    REST --> PG
    REST --> REDIS
    REST --> COPILOT
    COPILOT --> LLM
    WS <--> REDIS

    REDIS <--> WORKER
    WORKER --> PG
    WORKER --> BLOB
    WORKER --> LLM
    WORKER --> MCP
    WORKER --> SAAS
    WORKER --> SANDBOX
    WORKER --> BROWSER
```

### 2.2 Technology Stack

| Layer | Technology | Rationale |
|---|---|---|
| **Frontend Studio** | Next.js 15 (App Router), React 19, TypeScript 5.x (strict), Tailwind CSS v4, shadcn/ui + Radix Primitives, `@xyflow/react` (React Flow v12), `elkjs` (auto-layout), Zustand, TanStack Query v5, Recharts, Monaco Editor / CodeMirror 6, `next-themes` | Best-in-class visual graph interactivity, clean Light-First design system, accessible primitives, crisp expression/code editing, and streaming UI responsiveness. |
| **Control Plane API** | Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2.0 (asyncpg), Alembic, `httpx`, `cryptography` (AES-256-GCM), `argon2-cffi`, `PyJWT` | Strong typing, async I/O throughput, native alignment with Python AI/data ecosystems, clean OpenAPI 3.1 contract generation. |
| **Execution Engine & Workers** | Custom Python 3.12 Async Graph Engine running on `ARQ` + `Redis 7` (job dispatch, cron scheduler, Redis Streams for ordered execution events, Pub/Sub for cancellation & WS fan-out) | Complete control over graph scheduling, bounded cycles, parallel fan-out, immutable checkpointing, and O(1) time-travel hydration without black-box framework lock-in. |
| **Database & Vector Search** | PostgreSQL 16 with `pgvector` extension (`vector` HNSW index) + native `tsvector` GIN full-text search | Single transactional source of truth for multi-tenant entities, immutable step checkpoints, hybrid RAG retrieval, and audit logs. |
| **Code Sandbox Service** | Dedicated FastAPI/IPC microservice container (`services/sandbox`) executing Python 3.12 and Node 22 scripts in restricted non-root subprocesses with OS resource limits and disabled external networking | Eliminates RCE risks on the API/worker host while avoiding insecure Docker-in-Docker socket mounts. |
| **Browser Automation Service** | Dedicated Playwright Chromium worker service (`services/browser`) with isolated incognito contexts and custom network route interceptor for SSRF enforcement | Isolates Chromium memory/CPU spikes and enforces strict security controls on outbound scraping. |
| **Observability** | Structured JSON logging (`structlog`), OpenTelemetry SDK (`opentelemetry-api`, `opentelemetry-exporter-otlp`), native PostgreSQL trace/cost storage | Enables both built-in UI flamegraphs and industry-standard OTLP export to Jaeger/Grafana/Datadog. |
| **Containerization & CI** | Docker & Docker Compose v2, GitHub Actions (`ruff`, `mypy`, `pytest`, `eslint`, `tsc`, `vitest`, `playwright`) | One-command reproducible startup and automated quality verification. |

### 2.3 Monorepo Directory Structure

```text
chronoflow/
├── AGENTS.md                        # Strict agent engineering & per-file commit rules
├── PRD.md                           # This comprehensive Product Requirements Document
├── README.md                        # Project overview, screenshots, quickstart, architecture
├── LICENSE                          # MIT License
├── .gitignore
├── .env.example                     # Complete documented environment variable catalog
├── docker-compose.yml               # Full local & production-like multi-service stack
├── docker-compose.dev.yml           # Hot-reload developer overrides
├── Makefile                         # Unified developer commands (dev, test, lint, migrate, seed)
├── apps/
│   └── web/                         # Next.js 15 Studio + Published Mini-App Frontend
│       ├── src/
│       │   ├── app/                 # App Router pages (studio, runs, evals, kb, mcp, vault, analytics, public apps)
│       │   ├── components/
│       │   │   ├── canvas/          # React Flow canvas, custom nodes, animated edges, minimap, layout
│       │   │   ├── copilot/         # Cmd+K Copilot bar, patch preview diff, auto-repair drawer
│       │   │   ├── timetravel/      # Checkpoint scrubber, fork modal, side-by-side diff viewer
│       │   │   ├── flamegraph/      # Execution waterfall timeline, token/cost breakdown
│       │   │   ├── evals/           # Dataset grid, rubric editor, A/B comparison matrix
│       │   │   ├── inspector/       # Contextual node inspector, {{expr}} autocomplete, schema builder
│       │   │   ├── hitl/            # Approval queue inbox & payload override editor
│       │   │   └── ui/              # Light-First Figma/Notion design system primitives
│       │   ├── stores/              # Zustand state (graph editor, live execution, replay mode)
│       │   ├── lib/                 # API client, WS/SSE manager, expression parser, diff utils
│       │   └── types/               # Generated TypeScript types synchronized with backend schemas
│       ├── tests/                   # Vitest unit/component tests & Playwright E2E suites
│       └── package.json
├── services/
│   ├── api/                         # FastAPI Control Plane & Shared Domain Models
│   │   ├── app/
│   │   │   ├── api/v1/              # Domain routers (auth, workspaces, workflows, runs, evals, kb, mcp, vault, public)
│   │   │   ├── core/                # Config, security, AES-256-GCM vault, RBAC, rate limiter, SSRF guard, logging
│   │   │   ├── db/                  # Async SQLAlchemy engine, ORM models, repositories, Alembic migrations
│   │   │   ├── schemas/             # Pydantic v2 API & Graph IR schemas
│   │   │   ├── services/            # Business services (copilot, versioning, rag_ingestion, eval_coordinator, otlp)
│   │   │   └── seeds/               # 5 pre-built showcase workflows, datasets, and historical replay runs
│   │   ├── tests/                   # Pytest unit & integration tests
│   │   └── pyproject.toml
│   ├── worker/                      # Custom Async Graph Execution Engine & ARQ Workers
│   │   ├── worker/
│   │   │   ├── engine/              # GraphCompiler, AsyncScheduler, CycleController, CheckpointStore, ReplayHydrator
│   │   │   ├── expressions/         # Safe {{...}} template/expression evaluator & secret redactor
│   │   │   ├── llm/                 # Multi-provider gateway, MockDemoProvider, SchemaAutoRepair, PricingRegistry
│   │   │   ├── mcp/                 # Native MCP client (SSE / Streamable HTTP), tool discovery & execution
│   │   │   ├── nodes/               # All 30 first-party node implementations + base NodeExecutor interface
│   │   │   ├── evals/               # Parallel dataset runner, deterministic & LLM-as-a-Judge graders
│   │   │   └── scheduler/           # Cron trigger dispatcher & DLQ recovery worker
│   │   ├── tests/                   # Engine state-machine, cycle-breaker, replay hydration, and node tests
│   │   └── pyproject.toml
│   ├── sandbox/                     # Isolated Code Execution Microservice (Python & Node.js)
│   │   ├── sandbox/                 # Subprocess jail, resource limits (RLIMIT), AST/module guards, IPC API
│   │   ├── Dockerfile               # Hardened non-root multi-runtime image
│   │   └── tests/                   # Escape attempt, timeout, OOM, and valid execution tests
│   └── browser/                     # Headless Playwright Scraper Microservice
│       ├── browser/                 # Chromium context pool, SSRF route interceptor, DOM-to-Markdown, screenshots
│       ├── Dockerfile
│       └── tests/
├── packages/
│   └── graph-schema/                # Canonical JSON Schema for WorkflowGraph IR & Node Registry manifests
└── .github/
    └── workflows/                   # CI pipelines (lint, typecheck, unit, integration, e2e, docker-build)
```

---

## 3. Core Execution Engine Specification

### 3.1 Workflow Graph Intermediate Representation (Graph IR)
Every workflow version stores a canonical, versioned JSON graph (`schema_version: "1.0"`):

```json
{
  "schema_version": "1.0",
  "viewport": { "x": 0, "y": 0, "zoom": 1.0 },
  "settings": {
    "max_run_duration_sec": 600,
    "max_total_steps": 250,
    "default_cycle_limit": 10,
    "on_error": "fail_run",
    "cost_budget_usd": 5.0
  },
  "variables": [
    { "key": "default_model", "type": "string", "default": "gpt-4o-mini" }
  ],
  "nodes": [
    {
      "id": "node_trigger_1",
      "type": "trigger.manual",
      "label": "Start Research",
      "position": { "x": 120, "y": 240 },
      "config": { "input_schema": { "type": "object", "properties": { "topic": { "type": "string" } }, "required": ["topic"] } },
      "retry_policy": { "max_attempts": 1, "initial_delay_ms": 1000, "backoff_multiplier": 2.0 },
      "timeout_ms": 30000
    }
  ],
  "edges": [
    {
      "id": "edge_1",
      "source": "node_trigger_1",
      "source_handle": "out",
      "target": "node_llm_1",
      "target_handle": "in",
      "condition": null,
      "is_back_edge": false
    }
  ]
}
```

### 3.2 Expression & Variable Resolution Engine
Node configurations support safe, sandboxed template interpolation without arbitrary Python `eval()`:
- `{{trigger.payload.<path>}}` — Trigger input data.
- `{{nodes.<node_id>.output.<path>}}` — Latest output of any upstream node (or current iteration output in loops).
- `{{loop.item}}`, `{{loop.index}}`, `{{loop.total}}` — Scoped variables inside `flow.foreach` subgraphs.
- `{{vars.<key>}}` — Workflow-level variables.
- `{{secrets.<SECRET_NAME>}}` — Resolved just-in-time from the AES-256-GCM Secrets Vault strictly inside the worker runtime; **never persisted** in `step_executions.config_snapshot`, logs, or SSE events. Any string matching a resolved secret value is replaced with `[REDACTED:SECRET_NAME]` by the log/snapshot sanitizer before persistence.
- Built-in safe helper pipes: `| json`, `| trim`, `| lower`, `| upper`, `| default("fallback")`, `| length`, `| truncate(500)`.

### 3.3 Graph Compilation & Validation Rules
Before saving a Published Version or executing any run, `GraphCompiler` validates:
1. Exactly one active entry trigger node per run invocation (multiple triggers allowed in a canvas; the invoked trigger defines the entry point).
2. All referenced node types exist in the Node Registry and pass their Pydantic `config` schema validation.
3. All `edge.source` and `edge.target` IDs exist and handle types are compatible.
4. **Cycle Validation:** Strongly Connected Components (SCCs) are detected via Tarjan's algorithm. Cycles are **permitted only** when explicitly marked with a back-edge (`is_back_edge: true` or routed via a `flow.if` / `flow.switch` / `ai.judge` loop edge) AND bounded by `max_iterations` (default `5`, hard cap `25`) plus the global `max_total_steps` budget. Unbounded unconditional cycles are rejected at compile time with an actionable diagnostic error.
5. All `{{nodes.<id>...}}` references point to reachable ancestor nodes; all `{{secrets.<name>}}` references exist in the workspace vault (warn in Draft mode, block or flag in Publish mode).

### 3.4 Execution State Machine

```mermaid
stateDiagram-v2
    [*] --> QUEUED
    QUEUED --> RUNNING : Worker claims job
    RUNNING --> WAITING_HUMAN : HITL Approval Gate reached
    WAITING_HUMAN --> RUNNING : Human Approved / Overridden
    WAITING_HUMAN --> CANCELLED : Human Rejected or Approval Timed Out
    RUNNING --> SUCCEEDED : All terminal nodes completed
    RUNNING --> FAILED : Unhandled node error / Budget exceeded
    RUNNING --> CANCELLED : User cancellation / Abort signal
    RUNNING --> TIMED_OUT : max_run_duration_sec exceeded
    FAILED --> QUEUED : Manual Retry / DLQ Replay
    SUCCEEDED --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
    TIMED_OUT --> [*]
```

### 3.5 Scheduling, Parallelism & Execution Mechanics
1. **Event-Driven Async Scheduler:** Uses Python `asyncio.TaskGroup` with a ready-queue frontier. Whenever a node succeeds, outgoing edges are evaluated; target nodes whose join semantics are satisfied (`ALL_UPSTREAM` for `flow.merge`, `ANY_ACTIVE` for standard nodes) are scheduled concurrently up to `workspace.max_parallel_branches` (default `16`).
2. **Branch Pruning (Dead-Branch Propagation):** When an `If/Else` or `Switch` node selects branch A, unchosen branch B is marked `SKIPPED` cleanly so downstream `Merge` nodes do not deadlock waiting for skipped ancestors.
3. **Immutable Checkpointing:** Upon completion (or failure/pause) of every node execution, the engine atomically commits a `step_executions` row containing:
   - `input_snapshot` (sanitized resolved inputs)
   - `config_snapshot` (sanitized node configuration)
   - `output_snapshot` (structured output payload, or pointer to Blob Storage if `> 256 KB`)
   - `trace_metadata` (prompts, LLM raw metadata, HTTP status/headers, tool call array, sandbox stdout/stderr)
   - `input_hash` and `output_hash` (SHA-256)
   - `prompt_tokens`, `completion_tokens`, `cached_tokens`, `cost_usd`, `duration_ms`
   - `cached_from_step_id` (populated when hydrated during Time-Travel Replay)
4. **Live Streaming & Cancellation:**
   - Every state transition and LLM token delta is published to Redis Stream `run:events:{run_id}` and mirrored over WebSocket/SSE to subscribed browser clients.
   - Clicking **Cancel** publishes an abort signal to `run:control:{run_id}`; the worker immediately cancels the active `asyncio` task, aborts in-flight `httpx` LLM streams, kills active sandbox executions, and closes active Playwright contexts.
5. **Budget & Guardrail Enforcement:** Before every LLM or paid tool call, the engine checks cumulative `run.total_cost_usd` against `settings.cost_budget_usd` and `step_count` against `settings.max_total_steps`. Breaching either halts execution deterministically with status `FAILED` and error code `BUDGET_EXCEEDED`.

---

## 4. Flagship Capabilities — Detailed Functional Specifications

### 4.1 Prompt-to-Workflow Copilot
Accessible globally in the Canvas Editor via floating **`Cmd+K` / `Ctrl+K` Copilot Bar** or a collapsible **Copilot Side Drawer**.

1. **Zero-to-Graph Generation:**
   - User describes a workflow in natural language (e.g., *"Scrape Hacker News AI posts every morning at 8 AM, filter for developer tools using Gemini, summarize the top 3 in Markdown, and send to my Discord channel"*).
   - Copilot calls the configured LLM with the live **Node Registry Catalog Schema** + workspace available Secrets/Knowledge Bases/MCP Servers (names & schemas only, never secret values).
   - Output is validated against `WorkflowGraph` JSON Schema + `GraphCompiler`. If validation fails, Copilot executes up to 3 automatic internal self-repair passes before streaming the graph to the client.
   - `elkjs` automatically computes clean left-to-right non-overlapping node coordinates.
2. **Conversational Patch-Based Editing:**
   - On an existing canvas, users can ask follow-up edits (e.g., *"Add a Human Approval step before sending to Discord, and fall back to email if Discord fails"*).
   - Copilot emits structured **Graph Patch Operations** (`ADD_NODE`, `UPDATE_NODE`, `REMOVE_NODE`, `ADD_EDGE`, `REMOVE_EDGE`).
   - **Visual Diff Preview:** Before applying, the canvas renders proposed additions in crisp emerald outline, modifications in amber, and removals in faded rose strikethrough. User clicks **Apply Changes** (pushing a single undoable entry to Canvas History) or **Discard**.
3. **One-Click Node Auto-Repair:**
   - When any node fails during a run (e.g., schema mismatch, expression typo, 400 API error, Python sandbox exception), the Inspector shows a **"Diagnose & Fix with Copilot"** button.
   - Copilot receives the node config, error traceback, and upstream step `output_snapshot` schema, then proposes a targeted config/prompt/expression patch with a one-sentence root-cause explanation.

### 4.2 Time-Travel Replay & State Forking
A signature differentiator enabling fast, deterministic, zero-waste iteration on multi-step AI pipelines.

1. **Checkpoint Inspection:** Opening any historical run overlays execution badges (duration, cost, status) on the visual canvas and opens the bottom **Timeline Scrubber**. Clicking any node opens its frozen inputs, rendered prompts, tool traces, and outputs.
2. **Fork & Replay from Node `N`:**
   - User clicks **"Fork & Replay from Here"** on any node `N` in a completed, failed, or cancelled run.
   - A **Replay Configuration Drawer** opens, allowing the user to optionally modify:
     - Node `N`'s input payload (JSON editor)
     - Node `N`'s configuration (prompt template, system prompt, model/provider, temperature, schema, code snippet, etc.)
     - Optional edits to any downstream node `> N`
     - **Safe Replay Mode (Dry-Run Side-Effect Guard):** Enabled by default for replays. External write/mutation nodes (`action.email`, `action.slack`, `action.discord`, `action.telegram`, `action.github` write ops, `action.notion` write ops, mutating `action.http` POST/PUT/PATCH/DELETE) intercept execution, record the exact payload they *would* have sent, and mark output `{ "dry_run": true, "simulated_payload": ... }` without triggering real external side effects. Users can explicitly toggle Safe Replay Mode off to execute live actions.
3. **O(1) Upstream Hydration Algorithm:**
   - The engine computes the ancestor subgraph `Anc(N)` and downstream reachable subgraph `Desc(N)` (including `N`).
   - All nodes in `Anc(N)` (and unaffected sibling branches already completed in the parent run) are **cloned as `CACHED` step executions** (`cached_from_step_id = parent_step.id`, `duration_ms = 0`, `cost_usd = 0`) directly from PostgreSQL snapshots.
   - Execution starts immediately at node `N` and runs `Desc(N)` with full live streaming.
   - On the canvas, hydrated upstream nodes display a crisp **Cached (`0ms · $0.00`)** pill badge, while newly executed forked nodes display live execution pulses.
4. **Side-by-Side Branch Diff View:**
   - Every forked run links back to `parent_run_id` and appears in a **Run Lineage Tree** (supporting multi-generation forks: Run #1 → Fork #1a → Fork #1b).
   - Clicking **"Compare with Parent"** (or selecting any two runs of the same workflow) opens a split-screen **Diff View**:
     - Summary header: Status Delta, Latency Delta (`-1.4s`), Token Delta (`-420 tokens`), Cost Delta (`-$0.0082`).
     - Synchronized step list highlighting `IDENTICAL`, `CACHED`, `MODIFIED`, `ADDED`, `REMOVED`.
     - Per-step structured JSON Diff and prose Word-Level Diff for LLM outputs.

### 4.3 Built-in Evals & Regression Lab
Brings production LLMOps rigor directly into the workflow studio.

1. **Datasets & Test Cases:**
   - Create named datasets scoped to a workflow or workspace.
   - Populate via inline spreadsheet-style UI editor, CSV/JSON bulk import, or **"Save Run as Eval Case"** from any production/debug run trace.
   - Each `eval_case` stores `name`, `input_payload` (JSON), `expected_output` (JSON/text, optional), `reference_context` (optional), and `tags`.
2. **Evaluator Suite:**
   - **Deterministic Graders:**
     - `exact_match` (deep JSON or normalized string equality)
     - `json_schema` (validates output against target JSON Schema)
     - `contains` / `not_contains` / `regex_match`
     - `numeric_range` (extracts path and asserts min/max)
     - `latency_lte` (asserts total run duration ≤ threshold ms)
     - `cost_lte` (asserts total run USD cost ≤ threshold)
     - `python_assertion` (runs custom assertion script inside `services/sandbox`)
   - **LLM-as-a-Judge Graders:**
     - `rubric_score` (custom prompt rubric returning structured score `1..5`, normalized `0.0..1.0`, pass threshold, and written rationale)
     - `faithfulness` (checks output claims against retrieved RAG chunks / `reference_context` for hallucinations)
     - `relevance` (checks answer alignment with input query)
     - `safety_injection_check` (detects prompt injection compliance or PII/secret leakage)
3. **Batch Execution & A/B Comparison Matrix:**
   - Select a Dataset + Evaluator Suite + Target (Draft, any Published Version `vN`, or Model Override matrix) and run with configurable parallelism (`concurrency: 1..10`) and Safe Replay Mode enabled automatically.
   - Dashboard displays aggregate pass rate, per-evaluator mean scores, p50/p95 latency, total eval cost, and a **Case-by-Case Grid** where clicking any cell opens the full execution trace & judge reasoning.
   - **Version A vs Version B Diff Matrix:** Highlights **Regressions** (Pass → Fail in rose), **Improvements** (Fail → Pass in emerald), and score deltas across all cases.
   - **Publish Quality Gate:** Workflows can configure an optional linked Eval Suite & minimum pass rate (e.g., `>= 90%`). Publishing a new version displays the latest eval badge and warns (or blocks when `strict_gate=true`) if regression thresholds fail.

### 4.4 Git-Style Workflow Versioning & Declarative Portability
1. **Draft vs Published Separation:** All canvas edits mutate the live **Draft** graph with debounced autosave and undo/redo history (50 levels). Production triggers (Cron, Webhooks, Published API, Shareable Mini-App) always execute the pinned **Active Published Version** until a new version is published.
2. **Immutable Version Snapshots:** Publishing freezes the validated graph as `v1`, `v2`, `v3`, ... with an author, timestamp, semantic release note/commit message, and optional Eval Run badge.
3. **Visual & Structural Diff Viewer:** Compare any two versions (or Draft vs Active Published) with both a visual canvas overlay (added/edited/removed nodes & edges) and a collapsible config-level diff list.
4. **One-Click Rollback:** Promoting any previous version `vK` as active creates a clean audit trail (or restores `vK` into Draft) without losing newer version history.
5. **Lossless YAML / JSON Export & Import:** Export any workflow version as clean, human-readable declarative YAML/JSON (with secrets referenced strictly by key name `{{secrets.OPENAI_API_KEY}}`, never plaintext). Import validates schema, flags missing workspace secrets/MCP servers, and lets the user map them via an interactive import checklist.

### 4.5 Trace Flamegraph & Cost/Token Observability
1. **Interactive Execution Flamegraph:**
   - Horizontal time-scaled waterfall chart per run displaying every node, parallel fan-out lane, loop iteration, nested sub-workflow span, and inner ReAct Agent tool-call span.
   - Color-coded bars by category/status (AI/LLM, Tool/MCP, Sandbox, Browser, HITL Wait, Cached Replay, Error).
   - Clicking any span synchronizes the Right Inspector to show exact rendered messages, system prompt, tool call payloads, raw model response, parsed JSON, latency breakdown, and token/cost figures.
2. **Workspace & Workflow Analytics:**
   - Filterable time-range metrics (`24h`, `7d`, `30d`, custom): Total Runs, Success Rate, Failure Rate, HITL Wait Time, p50/p95/p99 Run Duration, Total Tokens (Prompt / Completion / Cached), Total USD Spend.
   - Breakdown charts: Spend & Token usage by Provider/Model, Top Workflows by Cost & Error Rate, Node-level Latency Bottlenecks.
   - **Budget & Anomaly Alerts:** Workspace-configurable daily/monthly USD spend alerts and error-spike notifications dispatched to Slack/Discord/Email.
3. **OpenTelemetry (OTLP) Export:**
   - Every run emits structured spans conforming to OpenTelemetry GenAI semantic conventions (`gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`).
   - Supports live export to any configured workspace OTLP HTTP/gRPC endpoint AND on-demand **Download OTLP Trace JSON** from any run page.

### 4.6 One-Click Publishing (REST/SSE API, Webhooks & Shareable Mini-Apps)
1. **Versioned REST & Streaming API:**
   - `POST /api/v1/public/workflows/{workspace_slug}/{workflow_slug}/run` (synchronous completion or async `202 Accepted` with `run_id`)
   - `POST /api/v1/public/workflows/{workspace_slug}/{workflow_slug}/stream` (Server-Sent Events streaming step progress + final LLM tokens)
   - Authenticated via Workspace Scoped API Key (`Authorization: Bearer cf_live_...`).
   - Auto-generated interactive API drawer with OpenAPI 3.1 schema (derived from Trigger `input_schema`) and copyable cURL, Python, and TypeScript snippets.
2. **Inbound Webhooks:**
   - Unique URL per workflow webhook trigger with configurable HTTP method (`POST`/`PUT`/`GET`), optional HMAC-SHA256 signature verification header (`X-ChronoFlow-Signature`), custom response mapping, and payload history viewer.
3. **Shareable Public Mini-Apps (`/app/{workspace_slug}/{app_slug}`):**
   - Two layout modes derived from the workflow trigger:
     - **Structured Form Runner:** Auto-renders clean inputs (text, textarea, number, select, boolean toggle, file upload) directly from Trigger `input_schema`, shows live step-by-step progress cards while running, and renders formatted Markdown/JSON/table output with download buttons.
     - **Conversational Chat Runner:** For workflows with a `trigger.chat` entry point; supports multi-turn conversation history, streaming assistant responses, expandable "Show Agent Steps & Citations" accordion, and file attachments.
   - Access controls: Public link, Optional Passcode protection, or Workspace Members Only; configurable per-IP rate limiting.

---

## 5. AI / LLM Runtime & Native Hybrid RAG Specification

### 5.1 Multi-Provider BYOK Gateway
All LLM nodes, Copilot, and Eval Judges execute through a single unified `LLMGateway` abstraction supporting:

| Provider | Adapter | Capabilities |
|---|---|---|
| **OpenAI** | Official REST / `httpx` async client | Chat streaming, structured JSON schema, vision, tool calling, embeddings (`text-embedding-3-small/large`) |
| **Anthropic** | Messages API async client | Streaming, tool use, structured JSON via tool/schema mode, vision, prompt caching metrics |
| **Google Gemini** | Gemini API async client | Streaming, native `response_schema`, multimodal vision/PDF, tool calling, embeddings (`text-embedding-004`) |
| **OpenRouter** | OpenAI-compatible router | Unified access to 100+ open/closed models with automatic cost metadata |
| **Ollama (Local)** | Local OpenAI-compatible & Ollama API | Zero-cost local inference & local embeddings (`nomic-embed-text`, `llama3`, `qwen2.5`, etc.) |
| **Mock / Demo Provider** | Deterministic built-in simulator | Zero-API-key execution for `DEMO_MODE` and automated CI tests. Supports realistic streamed chunks, valid JSON conforming to any provided `output_schema`, deterministic ReAct tool-calling sequences, Copilot graph synthesis for common prompts, and deterministic 1536-dim pseudo-embeddings for Hybrid RAG testing. |

### 5.2 Structured Output Enforcement & Auto-Repair
1. When an LLM node defines an `output_schema` (JSON Schema), `LLMGateway` passes native structured-output parameters when supported by the provider.
2. The raw output is validated strictly via `jsonschema` / Pydantic v2.
3. If JSON parsing or schema validation fails, the engine triggers an **Auto-Repair Loop** (configurable `max_repair_attempts`, default `2`): it sends a compact follow-up prompt containing only the schema validation error diff and malformed snippet, logs each repair attempt as a sub-span in `trace_metadata`, and fails the node with `SCHEMA_VALIDATION_FAILED` only if all repair attempts fail.

### 5.3 Model Pricing & Token Accounting
- Built-in versioned `model_pricing.json` table mapping `(provider, model)` to `input_cost_per_1m`, `output_cost_per_1m`, and `cached_input_cost_per_1m`.
- Workspace admins can add custom pricing overrides (e.g., `$0.00` for self-hosted Ollama/vLLM endpoints).
- Every LLM call records exact `prompt_tokens`, `completion_tokens`, `cached_tokens`, and computed `cost_usd` (`NUMERIC(12, 8)`).

### 5.4 Native `pgvector` Hybrid RAG Knowledge Base
1. **Document Ingestion Pipeline (Async ARQ Job):**
   - Supported sources: File upload (`PDF`, `Markdown`, `TXT`, `CSV`, `DOCX`) up to 25 MB per file, or direct URL crawl (via `services/browser`).
   - Extraction: Text + structural metadata (page number, headings, source URL/filename).
   - Chunking: Configurable recursive character / Markdown heading-aware splitter (`chunk_size` default `800` tokens, `chunk_overlap` default `120` tokens).
   - Indexing: Generates embeddings via workspace-selected embedding provider (OpenAI, Gemini, Ollama, or Mock) and writes both `embedding vector(1536)` (indexed with `pgvector` HNSW `vector_cosine_ops`) and `content_tsv tsvector` (indexed with PostgreSQL `GIN`).
   - Document lifecycle status tracked live: `PENDING -> PROCESSING -> INDEXED | FAILED` with chunk counts and re-index action.
2. **Hybrid Retrieval Algorithm (`ai.rag_retrieve` node):**
   - Executes two parallel PostgreSQL queries scoped strictly to `workspace_id` and selected `knowledge_base_ids` (+ optional JSONB metadata filters):
     1. **Dense Vector Search:** Top `K_vec` chunks by cosine distance (`embedding <=> query_embedding`).
     2. **Sparse Lexical Search:** Top `K_fts` chunks by `ts_rank_cd(content_tsv, websearch_to_tsquery('english', query))`.
   - **Reciprocal Rank Fusion (RRF):** Combines both result lists using `score(d) = w_vec / (k + rank_vec(d)) + w_fts / (k + rank_fts(d))` (`k = 60`, configurable weights, default `0.6 / 0.4`).
   - **Optional Reranking:** Configurable LLM or cross-encoder rerank pass over the top-`N` fused candidates to select final `top_k` chunks.
   - **Citation Provenance:** Returns structured chunks containing `chunk_id`, `document_id`, `source_name`, `page_or_section`, `score`, and `content` for verifiable citations in downstream LLM prompts and Mini-Apps.

---

## 6. Complete First-Party Node Catalog (30 Nodes) & Native MCP Client

Every node adheres to a strict `NodeManifest` (ID, category, display metadata, icon, input/output handles, Pydantic `ConfigSchema`, `OutputSchema`, side-effect classification `READ_ONLY | MUTATING`).

### 6.1 Triggers (4 Nodes)
| Node Type | Purpose & Key Configuration |
|---|---|
| `trigger.manual` | Manual canvas execution & REST/SSE API entry point. Defines JSON `input_schema` and sample test payload. |
| `trigger.webhook` | Inbound HTTP webhook (`POST`/`PUT`/`GET`), optional HMAC-SHA256 secret verification, sync vs async response mode, custom response status/body template. |
| `trigger.cron` | Standard 5-field cron expression + IANA timezone selector, overlap policy (`skip` / `queue`), pause/resume toggle, next-5-runs preview. |
| `trigger.chat` | Multi-turn conversational trigger powering Shareable Chat Mini-Apps; manages `session_id`, conversation memory window, and file attachments. |

### 6.2 AI & Agent Nodes (7 Nodes)
| Node Type | Purpose & Key Configuration |
|---|---|
| `ai.llm_generate` | General-purpose streaming text/Markdown generation. Configurable provider, model, system/user prompt templates, temperature, top_p, max_tokens, stop sequences, fallback model. |
| `ai.structured_extract` | Enforces strict JSON Schema extraction from unstructured text/documents with built-in Auto-Repair retry loop and visual Schema Builder UI. |
| `ai.react_agent` | Autonomous ReAct tool-calling agent loop (`max_iterations` 1–20). Attaches any combination of **Built-in Tools** (RAG Retrieve, HTTP Fetch, Playwright Scrape, Python Sandbox, Sub-Workflow) and **Connected MCP Server Tools**. Emits nested flamegraph sub-spans for every thought, tool invocation, and observation. |
| `ai.rag_retrieve` | Queries one or more workspace Knowledge Bases via Hybrid Vector + FTS RRF search with metadata filters, optional reranking, and structured citation output. |
| `ai.semantic_router` | Zero-shot/few-shot LLM intent classifier routing execution dynamically to one of `N` named output handles based on semantic categories + confidence threshold + fallback handle. |
| `ai.llm_judge` | In-workflow quality evaluator/critic (ideal for self-correction loops!). Evaluates upstream output against a rubric, returning `{ "score": 0.0-1.0, "passed": bool, "feedback": "..." }` with `pass` / `fail` output handles so graphs can loop back to refine outputs within `max_iterations`. |
| `ai.vision_analyze` | Multimodal image/PDF-page analysis node (accepts URL, Base64, or Artifact ID from uploads/Playwright screenshots) returning text or strict structured JSON. |

### 6.3 Control Flow & Orchestration Nodes (7 Nodes)
| Node Type | Purpose & Key Configuration |
|---|---|
| `flow.if_else` | Deterministic boolean rule builder (`==`, `!=`, `>`, `<`, `contains`, `regex`, `is_empty`, `AND`/`OR` groups) with `true` and `false` handles. |
| `flow.switch` | Multi-branch expression matcher with `N` named case handles and mandatory `default` handle. |
| `flow.foreach` | Iterates over an array expression (`items`), executing a connected sub-branch or sub-workflow in `sequential` or `parallel` mode (`max_concurrency`), with `continue_on_error` vs `fail_fast`, collecting ordered results. |
| `flow.merge` | Fan-in synchronization barrier supporting `wait_all`, `first_completed`, `append_arrays`, and `merge_objects` strategies. Handles upstream `SKIPPED` branches gracefully. |
| `flow.delay` | Pauses execution for a fixed duration (seconds/minutes/hours) or until an ISO-8601 timestamp using non-blocking Redis delayed scheduling (frees worker slot while sleeping). |
| `flow.subworkflow` | Invokes another published workflow in the same workspace as a composable module (passing mapped inputs, receiving typed outputs, enforcing `max_depth = 5`, displaying nested spans in the flamegraph). |
| `flow.human_approval` | **Human-in-the-Loop Gate.** Suspends execution cleanly (`WAITING_HUMAN`), creates a `human_approval_requests` record, optionally notifies Slack/Discord/Email with a deep link, allows reviewer to **Approve**, **Approve with Edited Payload**, or **Reject**, and routes via `approved` / `rejected` / `timed_out` handles. |

### 6.4 Data & Code Transformation Nodes (4 Nodes)
| Node Type | Purpose & Key Configuration |
|---|---|
| `data.transform` | Declarative JSON mapping, filtering, reshaping, and aggregation using safe JMESPath / expression mappings. |
| `data.template` | Sandboxed Jinja2 template engine for constructing rich Markdown reports, HTML emails, or structured payloads. |
| `code.python` | Executes user-authored Python 3.12 script inside `services/sandbox` with typed `inputs` dict and JSON-serializable `output` return, capturing `stdout`, `stderr`, execution time, and memory usage. |
| `code.javascript` | Executes user-authored JavaScript (Node 22) script inside `services/sandbox` with strict timeout and memory isolation. |

### 6.5 External Actions & Integrations (8 Nodes)
| Node Type | Side-Effect Class | Purpose & Key Configuration |
|---|---|---|
| `action.http` | `READ_ONLY` (GET/HEAD) / `MUTATING` (POST/PUT/PATCH/DELETE) | Full HTTP/GraphQL client with auth presets (Bearer, Basic, Header, Vault Secret), query params, JSON/multipart body, retry policy, and mandatory SSRF guard. |
| `action.browser_scrape` | `READ_ONLY` | Dispatches job to `services/browser` (Playwright Chromium): navigate URL, optional wait selector/networkidle, optional click/scroll actions, extract clean Markdown, structured CSS selectors, HTML, and full/viewport PNG screenshot saved to Artifact Storage. |
| `action.sql_query` | `READ_ONLY` (default) / `MUTATING` | Parameterized SQL query execution against a configured PostgreSQL database URL stored in Secrets Vault (`read_only=true` enforced at transaction level by default to prevent accidental writes). |
| `action.email` | `MUTATING` | Sends transactional/report emails via SMTP or Resend API (HTML/Markdown body, attachments from Artifact Storage). |
| `action.slack` | `MUTATING` | Posts messages/Block Kit cards via Slack Bot Token or Incoming Webhook; supports thread replies. |
| `action.discord` | `MUTATING` | Posts formatted messages/embeds via Discord Webhook or Bot Token. |
| `action.telegram` | `MUTATING` | Sends Markdown/HTML messages and inline links via Telegram Bot API. |
| `action.github` | `READ_ONLY` / `MUTATING` | Read issues/PRs/files, create/comment on issues, add labels, or open PRs via GitHub REST API. |
| `action.notion` | `READ_ONLY` / `MUTATING` | Query databases, read page blocks, create pages, and update database properties via Notion API. |

*(Total: 31 first-party nodes including both GitHub and Notion; every mutating node automatically respects **Safe Replay Mode** during Time-Travel Replays and Eval Runs.)*

### 6.6 Native MCP (Model Context Protocol) Client Specification
1. **Workspace MCP Registry:** Users register external MCP servers with `name`, `transport` (`sse` or `streamable_http`), `endpoint_url` (validated by SSRF guard), `auth_headers` (referencing Secrets Vault keys), `timeout_ms`, and `enabled` flag.
2. **Tool Discovery & Caching:** "Sync Tools" connects to the MCP server, invokes `initialize` + `tools/list`, validates tool JSON Schemas, caches discovered tool metadata in `mcp_servers.cached_tools`, and surfaces them in the UI Connections panel.
3. **Agent Attachment & Governance:** Inside any `ai.react_agent` node, users select specific MCP servers and granularly allowlist individual tools (`read_only` vs `mutating` badge).
4. **Runtime Execution & Tracing:** When the ReAct Agent selects an MCP tool, the engine calls `tools/call` over the configured transport, enforces response size caps (`<= 512 KB`) and timeouts, sanitizes secrets, records the call as an inner flamegraph span, and respects Safe Replay Mode for tools marked mutating.

---

## 7. Dedicated Sandbox & Browser Service Security Architecture

### 7.1 Isolated Code Sandbox (`services/sandbox`)
Executing arbitrary user-submitted Python and JavaScript requires defense-in-depth:
1. **Network Isolation:** Runs on an internal-only Docker bridge reachable strictly by `services/worker`, with **zero outbound internet egress** (`internal: true` network) so sandboxed scripts cannot exfiltrate environment data or pivot into internal services.
2. **OS & Process Hardening:**
   - Non-root UID/GID (`sandboxuser:10001`), read-only container root filesystem (`read_only: true`), ephemeral size-capped `/tmp` (`tmpfs: size=64m,noexec,nosuid`).
   - All Linux capabilities dropped (`cap_drop: [ALL]`), `no-new-privileges: true`.
   - Per-execution subprocess isolation with strict `RLIMIT_AS` (256 MB RAM), `RLIMIT_CPU` (10s default, 30s max), `RLIMIT_NPROC` (16), `RLIMIT_FSIZE` (5 MB), and hard parent wall-clock `SIGKILL` watchdog.
3. **Runtime Guards:**
   - Environment variables stripped before spawning child process (only `PATH`, `LANG`, `HOME=/tmp`).
   - Python pre-execution AST check + restricted builtin importer allowlisting safe standard/data libraries (`json`, `re`, `math`, `datetime`, `collections`, `itertools`, `statistics`, `decimal`, `urllib.parse`, `base64`, `hashlib`, `uuid`, `pydantic`).
   - Node.js executes inside a restricted VM/subprocess with blocked filesystem/network module loaders (`fs`, `child_process`, `net`, `http`, `dns`).

### 7.2 Headless Browser Service (`services/browser`)
1. **Context Pool:** Maintains a bounded pool of Playwright Chromium contexts (configurable `MAX_CONCURRENT_PAGES=4`) with hard memory recycling after every 50 pages.
2. **SSRF Route Interception:** Every request (including initial navigation, redirects, subresources, and XHR/fetch) passes through a Playwright `page.route("**/*")` interceptor that:
   - Permits only `http://` and `https://` schemes (blocks `file://`, `ftp://`, `gopher://`, `data:` top-level navigations).
   - Resolves DNS prior to connection and rejects loopback (`127.0.0.0/8`, `::1`), RFC1918 private networks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), link-local / cloud metadata (`169.254.0.0/16`, `fe80::/10`), CGNAT (`100.64.0.0/10`), and IPv6 ULA (`fc00::/7`).
3. **Resource & Timeout Limits:** Hard 30s navigation timeout, max response size 10 MB, disabled downloads, automatic context disposal on completion or cancellation.

---

## 8. Data Model & PostgreSQL Database Schema

### 8.1 Entity-Relationship Overview

```mermaid
erDiagram
    users ||--o{ workspace_members : belongs_to
    workspaces ||--o{ workspace_members : has
    workspaces ||--o{ secrets : owns
    workspaces ||--o{ mcp_servers : configures
    workspaces ||--o{ knowledge_bases : owns
    workspaces ||--o{ workflows : contains
    workspaces ||--o{ api_keys : issues
    workspaces ||--o{ audit_logs : records
    knowledge_bases ||--o{ knowledge_documents : contains
    knowledge_documents ||--o{ knowledge_chunks : splits_into
    workflows ||--o{ workflow_versions : versions
    workflows ||--o{ workflow_runs : executes
    workflows ||--o{ eval_datasets : tests_with
    workflows ||--o| published_apps : publishes_as
    workflow_runs ||--o{ step_executions : checkpoints
    workflow_runs ||--o{ workflow_runs : forks_from
    workflow_runs ||--o{ human_approval_requests : pauses_for
    eval_datasets ||--o{ eval_cases : contains
    eval_datasets ||--o{ eval_runs : benchmarks
    eval_runs ||--o{ eval_case_results : scores
```

### 8.2 Core Table Specifications
All primary keys use **UUIDv7** (time-ordered UUIDs) for index locality and zero enumeration leakage. All workspace-scoped tables enforce `workspace_id` indexing and tenant isolation at the repository layer.

1. **Identity & Multi-Tenancy:**
   - `users`: `id`, `email (unique)`, `password_hash (Argon2id, nullable for OAuth-only)`, `full_name`, `avatar_url`, `is_active`, `created_at`, `updated_at`.
   - `oauth_accounts`: `id`, `user_id`, `provider (github|google)`, `provider_account_id`, `email`, `created_at`. Unique `(provider, provider_account_id)`.
   - `refresh_tokens`: `id`, `user_id`, `token_hash (SHA-256)`, `expires_at`, `revoked_at`, `user_agent`, `ip_address`, `created_at`.
   - `workspaces`: `id`, `name`, `slug (unique)`, `plan_limits (JSONB: max_parallel_branches, monthly_budget_usd, etc.)`, `otlp_config (JSONB)`, `is_demo (bool)`, `created_at`, `updated_at`.
   - `workspace_members`: `id`, `workspace_id`, `user_id`, `role (owner|admin|editor|viewer)`, `created_at`. Unique `(workspace_id, user_id)`.
   - `api_keys`: `id`, `workspace_id`, `created_by`, `name`, `key_prefix`, `key_hash (SHA-256)`, `scopes (TEXT[])`, `last_used_at`, `expires_at`, `revoked_at`, `created_at`.
   - `audit_logs`: `id`, `workspace_id`, `actor_user_id`, `actor_type (user|api_key|system)`, `action`, `resource_type`, `resource_id`, `metadata (JSONB)`, `ip_address`, `created_at`. (Append-only.)

2. **Secrets, MCP & Knowledge Base:**
   - `secrets`: `id`, `workspace_id`, `name`, `description`, `provider_hint`, `ciphertext (BYTEA)`, `nonce (BYTEA)`, `key_version (INT)`, `created_by`, `created_at`, `updated_at`. Unique `(workspace_id, name)`.
   - `mcp_servers`: `id`, `workspace_id`, `name`, `description`, `transport (sse|streamable_http)`, `endpoint_url`, `auth_secret_id (FK secrets, nullable)`, `headers_template (JSONB)`, `cached_tools (JSONB)`, `last_synced_at`, `status`, `is_enabled`, `created_at`, `updated_at`.
   - `knowledge_bases`: `id`, `workspace_id`, `name`, `description`, `embedding_provider`, `embedding_model`, `chunk_size`, `chunk_overlap`, `created_at`, `updated_at`.
   - `knowledge_documents`: `id`, `knowledge_base_id`, `workspace_id`, `source_type (upload|url)`, `source_name`, `mime_type`, `byte_size`, `artifact_key`, `status (pending|processing|indexed|failed)`, `chunk_count`, `error_message`, `metadata (JSONB)`, `created_at`, `updated_at`.
   - `knowledge_chunks`: `id`, `document_id`, `knowledge_base_id`, `workspace_id`, `chunk_index`, `content (TEXT)`, `token_count`, `metadata (JSONB)`, `embedding (vector(1536))`, `content_tsv (tsvector GENERATED ALWAYS AS (to_tsvector('english', content)) STORED)`. Indexes: HNSW `(embedding vector_cosine_ops)`, GIN `(content_tsv)`, B-tree `(workspace_id, knowledge_base_id)`.

3. **Workflows, Versioning & Publishing:**
   - `workflows`: `id`, `workspace_id`, `name`, `slug`, `description`, `icon`, `tags (TEXT[])`, `draft_graph (JSONB)`, `active_version_id (FK workflow_versions, nullable)`, `eval_gate_config (JSONB)`, `is_template (bool)`, `created_by`, `created_at`, `updated_at`, `deleted_at`. Unique `(workspace_id, slug)` where `deleted_at IS NULL`.
   - `workflow_versions`: `id`, `workflow_id`, `workspace_id`, `version_number (INT)`, `commit_message`, `graph_snapshot (JSONB)`, `graph_hash (SHA-256)`, `latest_eval_run_id (FK eval_runs, nullable)`, `published_by`, `created_at`. Unique `(workflow_id, version_number)`.
   - `workflow_schedules`: `id`, `workflow_id`, `workspace_id`, `trigger_node_id`, `cron_expression`, `timezone`, `is_enabled`, `overlap_policy`, `last_triggered_at`, `next_run_at`, `created_at`.
   - `published_apps`: `id`, `workflow_id`, `workspace_id`, `slug`, `title`, `description`, `mode (form|chat)`, `access_policy (public|passcode|workspace_only)`, `passcode_hash (nullable)`, `rate_limit_rpm`, `branding_config (JSONB)`, `is_enabled`, `created_at`, `updated_at`. Unique `(workspace_id, slug)`.

4. **Execution Runs, Checkpoints & HITL:**
   - `workflow_runs`: `id`, `workspace_id`, `workflow_id`, `workflow_version_id (nullable for draft test runs)`, `graph_snapshot (JSONB)`, `trigger_type (manual|webhook|cron|api|mini_app|eval|subworkflow|replay)`, `trigger_payload (JSONB)`, `status (queued|running|waiting_human|succeeded|failed|cancelled|timed_out)`, `parent_run_id (FK workflow_runs, nullable)`, `forked_from_step_id (FK step_executions, nullable)`, `parent_step_execution_id (nullable, for subworkflows)`, `safe_replay_mode (bool)`, `override_configs (JSONB)`, `final_output (JSONB)`, `error_payload (JSONB)`, `total_prompt_tokens`, `total_completion_tokens`, `total_cost_usd (NUMERIC(12,8))`, `duration_ms`, `started_at`, `completed_at`, `created_by`, `created_at`.
   - `step_executions`: `id`, `run_id`, `workspace_id`, `node_id`, `node_type`, `node_label`, `iteration_index (INT default 0)`, `attempt_number (INT default 1)`, `status (queued|running|waiting_human|succeeded|failed|skipped|cancelled|cached)`, `cached_from_step_id (FK step_executions, nullable)`, `input_snapshot (JSONB)`, `config_snapshot (JSONB)`, `output_snapshot (JSONB)`, `trace_metadata (JSONB)`, `error_payload (JSONB)`, `input_hash`, `output_hash`, `prompt_tokens`, `completion_tokens`, `cached_tokens`, `cost_usd (NUMERIC(12,8))`, `duration_ms`, `started_at`, `completed_at`, `created_at`. Indexes: `(run_id, started_at)`, `(run_id, node_id, iteration_index)`.
   - `human_approval_requests`: `id`, `workspace_id`, `run_id`, `step_execution_id`, `node_id`, `title`, `instructions`, `payload_to_review (JSONB)`, `status (pending|approved|rejected|timed_out)`, `decision_by (FK users, nullable)`, `decision_comment`, `override_payload (JSONB, nullable)`, `expires_at`, `decided_at`, `created_at`.

5. **Evals Lab & Copilot:**
   - `eval_datasets`: `id`, `workspace_id`, `workflow_id`, `name`, `description`, `created_by`, `created_at`, `updated_at`.
   - `eval_cases`: `id`, `dataset_id`, `workspace_id`, `name`, `input_payload (JSONB)`, `expected_output (JSONB)`, `reference_context (TEXT, nullable)`, `tags (TEXT[])`, `source_run_id (nullable)`, `created_at`, `updated_at`.
   - `eval_runs`: `id`, `workspace_id`, `workflow_id`, `dataset_id`, `workflow_version_id (nullable)`, `label`, `model_override (JSONB, nullable)`, `evaluators_config (JSONB)`, `status (queued|running|completed|failed|cancelled)`, `total_cases`, `passed_cases`, `pass_rate (NUMERIC(5,4))`, `summary_metrics (JSONB)`, `total_cost_usd (NUMERIC(12,8))`, `started_at`, `completed_at`, `created_by`, `created_at`.
   - `eval_case_results`: `id`, `eval_run_id`, `eval_case_id`, `workflow_run_id`, `passed (bool)`, `overall_score (NUMERIC(5,4))`, `evaluator_scores (JSONB)`, `duration_ms`, `cost_usd (NUMERIC(12,8))`, `error_message`, `created_at`.
   - `copilot_sessions`: `id`, `workspace_id`, `workflow_id`, `user_id`, `title`, `created_at`, `updated_at`.
   - `copilot_messages`: `id`, `session_id`, `role (user|assistant)`, `content (TEXT)`, `proposed_patch (JSONB, nullable)`, `patch_status (pending|applied|discarded, nullable)`, `token_usage (JSONB)`, `created_at`.

---

## 9. API & Real-Time Streaming Contract

All Control Plane endpoints are mounted under `/api/v1` with OpenAPI 3.1 auto-documentation at `/api/docs`.

### 9.1 Endpoint Groups

| Domain | Core Endpoints |
|---|---|
| **Auth** | `POST /auth/register`, `POST /auth/login`, `POST /auth/demo-login`, `POST /auth/refresh`, `POST /auth/logout`, `GET /auth/me`, `GET /auth/oauth/{provider}/start`, `GET /auth/oauth/{provider}/callback` |
| **Workspaces & RBAC** | `GET/POST /workspaces`, `GET/PATCH/DELETE /workspaces/{ws_id}`, `GET/POST /workspaces/{ws_id}/members`, `PATCH/DELETE /workspaces/{ws_id}/members/{member_id}`, `GET/POST/DELETE /workspaces/{ws_id}/api-keys`, `GET /workspaces/{ws_id}/audit-logs` |
| **Secrets Vault** | `GET/POST /workspaces/{ws_id}/secrets`, `PATCH/DELETE /workspaces/{ws_id}/secrets/{secret_id}` (never returns plaintext secret values) |
| **MCP Servers** | `GET/POST /workspaces/{ws_id}/mcp-servers`, `PATCH/DELETE /workspaces/{ws_id}/mcp-servers/{id}`, `POST /workspaces/{ws_id}/mcp-servers/{id}/sync` |
| **Knowledge Bases** | `GET/POST /workspaces/{ws_id}/knowledge-bases`, `DELETE /workspaces/{ws_id}/knowledge-bases/{kb_id}`, `POST /.../documents/upload`, `POST /.../documents/crawl`, `GET/DELETE /.../documents/{doc_id}`, `POST /.../query` (interactive retrieval playground) |
| **Node Registry** | `GET /nodes/catalog` (returns all 31 node manifests, schemas, handles, and UI metadata), `GET /models/catalog` |
| **Workflows & Versions** | `GET/POST /workspaces/{ws_id}/workflows`, `GET/PATCH/DELETE /.../workflows/{wf_id}`, `POST /.../workflows/{wf_id}/validate`, `POST /.../workflows/{wf_id}/publish`, `GET /.../workflows/{wf_id}/versions`, `GET /.../versions/{v1}/diff/{v2}`, `POST /.../versions/{v}/rollback`, `GET /.../export`, `POST /workspaces/{ws_id}/workflows/import` |
| **Copilot** | `POST /workspaces/{ws_id}/workflows/{wf_id}/copilot/generate` (SSE), `POST /.../copilot/edit` (SSE), `POST /.../copilot/repair-step` (SSE), `GET /.../copilot/sessions` |
| **Runs & Time-Travel** | `POST /workspaces/{ws_id}/workflows/{wf_id}/runs`, `GET /workspaces/{ws_id}/runs`, `GET /workspaces/{ws_id}/runs/{run_id}`, `POST /.../runs/{run_id}/cancel`, `POST /.../runs/{run_id}/fork-replay`, `GET /.../runs/{run_id_a}/diff/{run_id_b}`, `GET /.../runs/{run_id}/lineage`, `GET /.../runs/{run_id}/otlp`, `GET /.../runs/{run_id}/stream` (SSE), `WS /ws/workspaces/{ws_id}/runs/{run_id}` |
| **HITL Approvals** | `GET /workspaces/{ws_id}/approvals`, `GET /workspaces/{ws_id}/approvals/{req_id}`, `POST /workspaces/{ws_id}/approvals/{req_id}/decide` |
| **Evals Lab** | `GET/POST /workspaces/{ws_id}/workflows/{wf_id}/eval-datasets`, `POST /.../eval-datasets/{ds_id}/cases`, `POST /.../eval-datasets/{ds_id}/import`, `POST /.../eval-runs`, `GET /.../eval-runs/{eval_run_id}`, `GET /.../eval-runs/compare?run_a=...&run_b=...` |
| **Analytics** | `GET /workspaces/{ws_id}/analytics/overview`, `GET /workspaces/{ws_id}/analytics/costs`, `GET /workspaces/{ws_id}/analytics/errors` |
| **Public Runners** | `POST /public/workflows/{ws_slug}/{wf_slug}/run`, `POST /public/workflows/{ws_slug}/{wf_slug}/stream`, `ANY /public/webhooks/{ws_slug}/{wf_slug}/{trigger_id}`, `GET /public/apps/{ws_slug}/{app_slug}`, `POST /public/apps/{ws_slug}/{app_slug}/execute` |

### 9.2 Real-Time Execution Event Envelope (WebSocket & SSE)
```json
{
  "event_id": "1735300000-0",
  "event_type": "step.token_delta",
  "run_id": "01940812-...",
  "step_execution_id": "01940813-...",
  "node_id": "node_llm_1",
  "timestamp": "2026-12-27T13:30:00.123Z",
  "payload": {
    "delta": "Based on the retrieved sources...",
    "token_index": 42
  }
}
```
Supported `event_type` values: `run.queued`, `run.started`, `step.cached`, `step.queued`, `step.started`, `step.token_delta`, `step.tool_call_started`, `step.tool_call_completed`, `step.waiting_human`, `step.completed`, `step.failed`, `step.skipped`, `run.waiting_human`, `run.resumed`, `run.completed`, `run.failed`, `run.cancelled`.

### 9.3 Standard Error Envelope
All non-2xx responses return:
```json
{
  "error": {
    "code": "GRAPH_CYCLE_UNBOUNDED",
    "message": "Detected an unbounded cycle involving nodes ['node_a', 'node_b']. Configure max_iterations on a loop edge.",
    "details": { "cycle_nodes": ["node_a", "node_b"] },
    "request_id": "req_01940812abcd"
  }
}
```

---

## 10. UI/UX Design System & Studio Experience

### 10.1 Visual Aesthetic: Light-First Clean Studio (with Dark Mode Toggle)
ChronoFlow adopts a **Figma / Notion-inspired Light-First Clean Studio** aesthetic designed for clarity, precision, and long-session comfort, with a seamless Dark Mode toggle persisted via `next-themes`.

| Token | Light Mode (Default) | Dark Mode | Usage |
|---|---|---|---|
| `--bg-canvas` | `#F8F9FA` (subtle `#E2E8F0` dot grid) | `#0F1117` (subtle `#1E2433` dot grid) | Infinite React Flow canvas background |
| `--bg-surface` | `#FFFFFF` | `#161922` | Node cards, inspector drawers, modals, sidebar |
| `--bg-subtle` | `#F1F3F5` | `#1E2230` | Input fields, code chips, hover pills |
| `--border-default` | `#E5E7EB` | `#2A3042` | 1px crisp hairline borders across panels & nodes |
| `--text-primary` | `#111827` | `#F3F4F6` | Headings, node titles, primary labels |
| `--text-secondary` | `#6B7280` | `#9CA3AF` | Metadata, helper text, secondary counters |
| `--accent-primary` | `#4F46E5` (Indigo 600) | `#6366F1` (Indigo 500) | Primary buttons, active handles, Copilot highlights |
| `--status-success` | `#059669` | `#10B981` | Completed steps, passed evals, applied additions |
| `--status-cached` | `#0284C7` (Sky 600) | `#38BDF8` | Hydrated Time-Travel cached steps (`0ms · $0.00`) |
| `--status-waiting` | `#D97706` (Amber 600) | `#F59E0B` | HITL paused gate, modified diff nodes |
| `--status-error` | `#DC2626` (Rose 600) | `#F87171` | Failed steps, eval regressions, budget errors |

- **Typography:** `Inter` for clean UI hierarchy; `JetBrains Mono` for JSON payloads, `{{expressions}}`, code editors, token counts, latencies, and cost counters (`tabular-nums` everywhere).
- **Elevation & Depth:** Hairline `1px` borders paired with soft diffused drop shadows (`0 1px 2px rgba(0,0,0,0.04), 0 4px 12px rgba(0,0,0,0.04)`) on floating toolbars, node cards, and the `Cmd+K` Copilot bar.

### 10.2 Primary Views & Layout Ergonomics
1. **Studio Canvas Editor (`/w/[ws]/workflows/[id]`):**
   - **Top Header Bar (48px):** Back/Breadcrumb, inline editable workflow title, Draft/Published version switcher pill, Undo/Redo, Auto-Layout (`Shift+L`), Validate, **Run Test** button (with input payload modal), **Publish** button, Share Mini-App button, Light/Dark toggle.
   - **Left Collapsible Node Palette (260px):** Categorized searchable catalog of all 31 nodes + connected MCP servers; drag-and-drop onto canvas or double-click to insert.
   - **Infinite Canvas:** Custom clean React Flow node cards displaying icon, category accent strip (3px top or left indicator), title, key subtitle (e.g., `gemini-2.5-pro · temp 0.2`), live status pill, and duration/cost badge during/after runs. Animated SVG dashes pulse along active edges while data flows. Clicking `+` on any output handle opens a quick-add popover.
   - **Floating `Cmd+K` Copilot Command Bar + Expandable Drawer:** Generate full graphs, request edits, view color-coded visual graph diffs right on the canvas, and click Accept/Discard.
   - **Right Contextual Inspector (380px):** Tabbed (`Config`, `Schema`, `Last Run`, `Settings`). Includes a custom **Expression Picker & Autocomplete** showing live upstream JSON tree previews when typing `{{`.
   - **Bottom Collapsible Trace & Time-Travel Drawer (resizable):** Toggle between **Step Timeline**, **Interactive Flamegraph**, and **Console Stream**; includes a **"Fork & Replay from Selected Node"** primary CTA.
2. **Runs History & Time-Travel Diff Workbench (`/w/[ws]/runs` & `/w/[ws]/runs/[runId]`):**
   - Filterable run table with lineage tree indentation showing forked child runs beneath parent runs.
   - **Split-Screen Diff View (`/w/[ws]/runs/compare`):** Side-by-side Run A vs Run B inspector with synchronized node focus, JSON/text diff viewer, and delta summary bar.
3. **Evals & Regression Lab (`/w/[ws]/workflows/[id]/evals`):**
   - Tabbed: `Datasets`, `Eval Runs`, `Compare Versions`.
   - Spreadsheet-like inline case editor, modular evaluator builder, and color-coded A/B pass/fail matrix with one-click trace drill-down.
4. **HITL Approval Inbox (`/w/[ws]/approvals`):**
   - Pending count badge in sidebar; split master-detail view displaying workflow context, formatted payload to inspect, JSON/form override editor, comment box, and Approve / Reject buttons.
5. **Knowledge Bases (`/w/[ws]/knowledge`), MCP & Connections (`/w/[ws]/connections`), Secrets Vault (`/w/[ws]/vault`), Analytics (`/w/[ws]/analytics`), Audit Logs (`/w/[ws]/audit`), and Settings (`/w/[ws]/settings`).**

### 10.3 Keyboard Shortcuts & Accessibility
- `Cmd/Ctrl + K`: Open Prompt-to-Workflow Copilot bar.
- `Cmd/Ctrl + Enter`: Run workflow (or replay selected node in Replay Mode).
- `Cmd/Ctrl + Z` / `Cmd/Ctrl + Shift + Z`: Undo / Redo canvas mutations.
- `Shift + L`: Auto-layout graph via `elkjs`.
- `Space + Drag`: Pan canvas; `Backspace/Delete`: Delete selected node/edge; `Escape`: Deselect / close drawer.
- Full WCAG 2.1 AA contrast compliance in both Light and Dark themes, visible focus rings, and screen-reader labels on interactive canvas controls.

---

## 11. Security, Multi-Tenancy & Compliance Architecture

### 11.1 Authentication & Session Security
- **Password Storage:** Argon2id (`time_cost=3, memory_cost=65536, parallelism=4`).
- **Sessions:** Short-lived signed JWT access tokens (15 min) paired with opaque rotating refresh tokens stored in `HttpOnly`, `Secure`, `SameSite=Lax` cookies and hashed (`SHA-256`) in `refresh_tokens`. Token reuse detection revokes the entire token family.
- **OAuth 2.0:** GitHub and Google OAuth with PKCE and signed `state` nonce validation.
- **Scoped API Keys:** Prefix `cf_live_` + 32 bytes CSPRNG hex, stored exclusively as SHA-256 hash; displayed once on creation; scoped to `workflows:run`, `workflows:read`, `evals:run`, or `admin`.

### 11.2 RBAC Permission Matrix

| Capability | Owner | Admin | Editor | Viewer |
|---|:---:|:---:|:---:|:---:|
| View workflows, runs, traces, evals, analytics | Yes | Yes | Yes | Yes |
| Edit Draft workflows, run tests, Time-Travel Replay, Copilot | Yes | Yes | Yes | No |
| Publish versions, rollback, manage datasets & eval runs | Yes | Yes | Yes | No |
| Approve / Reject HITL approval gates | Yes | Yes | Yes | No |
| Manage Knowledge Bases & upload documents | Yes | Yes | Yes | No |
| Manage Secrets Vault, MCP Servers & API Keys | Yes | Yes | No | No |
| Manage Workspace Members, RBAC & OTLP settings | Yes | Yes | No | No |
| View Audit Logs | Yes | Yes | No | No |
| Delete Workspace / Transfer Ownership | Yes | No | No | No |

### 11.3 Secrets Vault Envelope Encryption & Redaction
- Master Key (`CHRONOFLOW_MASTER_KEY`, 32-byte base64 key) encrypts per-secret values using **AES-256-GCM** with a unique 96-bit CSPRNG nonce and Associated Authenticated Data (`AAD = workspace_id || secret_name`) preventing cross-tenant ciphertext swapping.
- Key version integer (`key_version`) supports zero-downtime key rotation via CLI command (`chronoflow rotate-keys`).
- **Log & Snapshot Sanitizer:** Before writing any `step_executions` record, error message, or SSE event, a streaming redactor scans serialized payloads for all resolved secret values in the current run context and masks exact and Base64-encoded occurrences with `[REDACTED:<SECRET_NAME>]`.

### 11.4 `DEMO_MODE` Guardrails
When `ENABLE_DEMO_MODE=true`:
- Login page displays a prominent **"Explore Live Demo Workspace (One-Click)"** button logging into a pre-seeded demo account (`demo@chronoflow.dev`) inside the seeded Showcase Workspace.
- Default LLM provider falls back seamlessly to `MockDemoProvider` when no user BYOK keys are configured (users can still test with their own BYOK key if desired).
- Enforces stricter rate limits (`30 runs/hour` per session) and caps Playwright scraping to an explicit safe allowlist or mock fixtures if `DEMO_RESTRICT_EGRESS=true`.

---

## 12. Seeded Showcase Templates & Portfolio Demo Suite

Running `make seed` (or automatic seed on initial startup when `AUTO_SEED_SHOWCASE=true`) populates a curated Showcase Workspace containing **5 complete, immediately executable end-to-end workflows** (compatible with both Mock Demo Mode and real BYOK keys):

1. **Autonomous Research & Executive Brief Pipeline (Self-Correcting Loop):**
   - `Manual Trigger` → Parallel (`Playwright Scraper` + `Hybrid RAG Retrieve`) → `Merge` → `LLM Generate Draft` → `LLM Judge` (scores faithfulness & completeness; loops back to refine up to 2 iterations if score `< 0.8`) → `Markdown Template` → `Discord / Email Output`.
   - Showcases: Parallel fan-out/fan-in, Hybrid RAG, Playwright, and bounded cyclic self-correction!
2. **Invoice Extraction & 3-Way Match with HITL Approval Gate:**
   - `Form Trigger` → `Vision/Structured Extractor` → `Python Sandbox` (validates totals vs PO table & detects discrepancy) → `If/Else Anomaly` → `Human Approval Gate` (pauses run with editable override form!) → `SQL/Webhook Update`.
   - Showcases: Structured output auto-repair, Python sandbox, and live HITL pause/resume!
3. **Multi-Tool Customer Ops ReAct Agent (MCP + Hybrid RAG + Escalation):**
   - `Chat Trigger` (published as a live Shareable Chat Mini-App!) → `ReAct Tool Agent` (equipped with seeded Product Policy Knowledge Base + Simulated Order Lookup Tool + Demo MCP Server) → `Semantic Router` (auto-escalates angry/high-value refund requests to HITL).
   - Showcases: ReAct multi-step tool spans, MCP client, RAG citations, and Shareable Chat Mini-App!
4. **Pre-Populated Time-Travel Replay Lineage Showcase:**
   - Ships with an already-executed **Parent Run** and a **Forked Child Run** branched at Node 3 with a refined prompt & upgraded model, so evaluators can immediately open the **Side-by-Side Diff View**, inspect cached `0ms · $0.00` upstream badges, and launch their own fork in 1 click.
5. **Pre-Populated Evals & Regression Lab Benchmark:**
   - Ships with a 15-case golden dataset, `Workflow v1` vs `Workflow v2` versions, and completed Eval Runs showing deterministic + LLM-as-a-Judge scores, a clear pass-rate improvement (`73% -> 93%`), and cost/latency comparison charts.

---

## 13. Non-Functional Requirements, Testing & CI/CD

### 13.1 Performance & Reliability Targets
- **Canvas Fluidity:** 60 fps pan/zoom/drag for graphs up to 150 nodes and 250 edges in Chrome/Firefox/Edge.
- **Engine Dispatch Overhead:** `< 50 ms` p95 from step completion to downstream step dispatch (excluding external API/LLM network time).
- **Streaming Latency:** `< 100 ms` p95 from LLM provider token receipt to browser WebSocket/SSE render.
- **Time-Travel Upstream Hydration:** `< 20 ms` per cached ancestor step from PostgreSQL checkpoint store.
- **Checkpoint Durability:** Every completed step is durably committed to PostgreSQL before downstream steps begin; worker crash recovery resumes or fails orphaned runs cleanly via heartbeat lease expiration.

### 13.2 Comprehensive Testing Strategy
1. **Backend Unit & Engine Tests (`pytest`, `pytest-asyncio`):**
   - Graph compiler validation (cycles, dead branches, orphan nodes, schema mismatches).
   - Async engine state machine (parallel fan-out, branch pruning, bounded cycle termination, budget cutoff, cancellation propagation, HITL pause/resume, O(1) time-travel hydration, Safe Replay dry-run interception).
   - Expression evaluator & secret redaction sanitizer (zero secret leakage in snapshots/logs/errors).
   - AES-256-GCM encryption/decryption & cross-tenant AAD tamper rejection.
   - SSRF validator (IPv4/IPv6 private ranges, DNS rebinding / redirect checks).
   - Hybrid RAG RRF math & SQL query scoping.
2. **Sandbox Security Test Suite (`services/sandbox/tests`):**
   - Verifies network exfiltration fails, filesystem write outside `/tmp` fails, fork-bomb/CPU infinite loop is killed cleanly at timeout, memory bomb triggers `RLIMIT_AS` cleanly without crashing the sandbox daemon.
3. **API Integration Tests (`pytest` + real PostgreSQL/`pgvector` + Redis via Docker):**
   - Full lifecycle tests across Auth, RBAC enforcement (Viewer blocked from editing/vault), Workflows, Versioning, Time-Travel Fork & Diff, Evals Lab, Knowledge Base upload/query, MCP mock server sync/call, and Public Mini-App/Webhook runners.
4. **Frontend Tests (`Vitest` + React Testing Library + `Playwright` E2E):**
   - Component tests for custom nodes, expression autocomplete, diff viewer, and flamegraph renderer.
   - Playwright E2E journeys against the full Docker Compose stack (with `MockDemoProvider`):
     1. One-click Demo Login → Canvas load → Light/Dark toggle.
     2. Prompt-to-Workflow Copilot generation → Preview diff → Apply → Run live.
     3. Time-Travel Replay from Node 3 → Verify upstream `CACHED` badges → Side-by-Side Diff View.
     4. HITL Approval Gate pause → Approve with payload override in Inbox → Verify run completion.
     5. Evals Lab batch run → Version A vs Version B comparison matrix.
     6. Public Shareable Form/Chat Mini-App execution.
5. **GitHub Actions CI (`.github/workflows/ci.yml`):**
   - Parallel jobs on every PR & push to `main`: `api-lint-typecheck` (`ruff`, `mypy`), `api-worker-tests`, `sandbox-security-tests`, `web-lint-typecheck-unit` (`eslint`, `tsc --noEmit`, `vitest`), `docker-compose-e2e` (Playwright smoke suite).

---

## 14. Full-Build Implementation Plan (Ordered Dependency Phases)

All phases below are mandatory parts of the complete ChronoFlow build (no MVP reduction). Each phase establishes verified contracts consumed by subsequent phases:

- **Phase 1 — Monorepo Foundation, Docker Infrastructure & Database Schema:**
  - Set up `apps/web`, `services/api`, `services/worker`, `services/sandbox`, `services/browser`, `packages/graph-schema`, Docker Compose stack (PostgreSQL 16 + `pgvector`, Redis 7), Alembic initial schema for all 24 tables, structured logging, health checks, and CI workflows.
- **Phase 2 — Auth, Multi-Tenancy, RBAC, Secrets Vault & Audit Logs:**
  - Implement Argon2id auth, JWT/rotating refresh sessions, GitHub/Google OAuth PKCE, Workspace RBAC middleware, AES-256-GCM Secrets Vault with AAD, Scoped API Keys, Audit Log writer, and `DEMO_MODE` login.
- **Phase 3 — Custom Async Graph Engine, Checkpointing & Core Nodes:**
  - Build `GraphCompiler` (Tarjan cycle detection, handle/schema checks), `AsyncGraphScheduler` (parallel fan-out, dead-branch pruning, bounded loops, budget guards, cancellation), immutable `CheckpointStore`, safe `ExpressionEngine` + `SecretRedactor`, Redis Streams event bus, WebSocket/SSE gateway, and Trigger/Control-Flow/Data nodes.
- **Phase 4 — Multi-Provider LLM Gateway, Native `pgvector` Hybrid RAG & MCP Client:**
  - Implement unified `LLMGateway` (OpenAI, Anthropic, Gemini, OpenRouter, Ollama, `MockDemoProvider`), structured output auto-repair, token/cost accounting, document ingestion & Hybrid RRF RAG pipeline, MCP Client registry/discovery/execution, and all 7 AI & Agent nodes.
- **Phase 5 — Dedicated Code Sandbox, Headless Playwright Browser & External Action Nodes:**
  - Build hardened `services/sandbox` (Python + JS), SSRF-guarded `services/browser` (Playwright), and all remaining external action nodes (HTTP/GraphQL, SQL, Email, Slack, Discord, Telegram, GitHub, Notion) with Safe Replay dry-run interception.
- **Phase 6 — Light-First Visual Studio Canvas & Inspector UI:**
  - Implement the Figma/Notion Light-First design system + Dark Mode toggle, React Flow v12 canvas with all 31 custom node renderers, live animated edge pulses, `elkjs` auto-layout, contextual Right Inspector with `{{expression}}` autocomplete & visual Schema Builder, and live execution console.
- **Phase 7 — Prompt-to-Workflow Copilot & Time-Travel Replay Workbench:**
  - Implement Copilot zero-to-graph generation, patch-based conversational editing with visual canvas diff preview, one-click failed-node auto-repair, O(1) `ReplayHydrator`, Run Lineage Tree, interactive **Trace Flamegraph**, and Side-by-Side Branch Diff View.
- **Phase 8 — Evals & Regression Lab, Versioning, Analytics & OTLP Export:**
  - Implement Git-style Workflow Versioning, visual version diff & rollback, lossless YAML/JSON import/export, full Evals & Regression Lab (datasets, deterministic + LLM-as-a-Judge graders, A/B comparison matrix, publish quality gates), Workspace Cost/Latency Analytics dashboard, and OpenTelemetry OTLP export.
- **Phase 9 — HITL Approval Inbox & Public Publishing (API, Webhooks, Shareable Mini-Apps):**
  - Implement HITL Approval Inbox with payload override & notification dispatch, versioned public REST/SSE runner with OpenAPI snippet drawer, HMAC inbound webhooks, Cron scheduler dispatcher, and Shareable Form & Chat Mini-Apps (`/app/[ws]/[slug]`).
- **Phase 10 — Showcase Seeding, End-to-End Verification & Polish:**
  - Build idempotent `make seed` populating all 5 showcase workflows, datasets, and pre-run Time-Travel & Eval comparisons; execute full unit, integration, sandbox-security, and Playwright E2E test suites; polish README, architecture diagrams, and one-command Docker deployment verification.
