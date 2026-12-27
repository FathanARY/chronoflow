# ChronoFlow

**Prompt-to-Workflow Visual AI Studio with Time-Travel Replay, Built-in Evals Lab, and a Custom Async Graph Execution Engine.**

ChronoFlow combines Figma/Notion-inspired visual workflow engineering with production AI systems capabilities: natural-language graph synthesis, deterministic O(1) time-travel state forking, hybrid `pgvector` RAG, isolated Python/JS code sandboxing, native Model Context Protocol (MCP) tool integration, Human-in-the-Loop approval gates, OpenTelemetry-compatible trace flamegraphs, and one-click publishing as REST/SSE APIs or shareable Mini-Apps.

---

## Core Capabilities

- **Custom Python Async Graph Engine:** Supports DAGs, bounded cyclic agentic loops (ReAct / self-correcting critics), parallel fan-out/fan-in, sub-workflows, immutable PostgreSQL step checkpoints, budget/cycle guardrails, and live WebSocket/SSE execution streaming.
- **Prompt-to-Workflow Copilot (`Cmd+K`):** Generates complete validated node graphs from natural language, applies conversational patch diffs directly on the canvas with visual previews, and diagnoses/repairs failed nodes in one click.
- **Time-Travel Replay & State Forking:** Inspect any historical step, modify its input/prompt/model/config, fork execution from node `N` while hydrating upstream steps `1..N-1` from checkpoints at `0ms` and `$0.00` cost, and compare Run A vs Run B side-by-side (with Safe Replay dry-run protection for external side effects).
- **Built-in Evals & Regression Lab:** Manage golden datasets, run deterministic assertions and LLM-as-a-Judge rubrics across workflow versions or models, inspect A/B pass/fail regression matrices, and configure publish quality gates.
- **Multi-Provider AI, Native Hybrid RAG & MCP:** Unified BYOK gateway (OpenAI, Anthropic, Google Gemini, OpenRouter, Ollama) + zero-key deterministic `MockDemoProvider`, strict JSON Schema auto-repair, PostgreSQL `pgvector` + FTS Reciprocal Rank Fusion RAG, 31 first-party nodes, dedicated isolated Code Sandbox, SSRF-guarded Headless Playwright, and native MCP Client support.
- **Enterprise-Grade Security & Studio UX:** Multi-tenant workspaces with RBAC, AES-256-GCM Secrets Vault with AAD and automatic log redaction, Git-style versioning/rollback, YAML/JSON import/export, OTLP trace export, and a **Light-First Clean Studio** aesthetic with Dark Mode toggle.

---

## Architecture Overview

| Directory | Stack & Role |
|---|---|
| `apps/web` | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, `@xyflow/react`, `elkjs`, Zustand, TanStack Query |
| `services/api` | Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2.0 (`asyncpg`), Alembic, PostgreSQL 16 + `pgvector` |
| `services/worker` | Custom Async Graph Execution Engine, ARQ + Redis 7, Multi-Provider LLM Gateway, Native MCP Client, 31 Nodes, Eval Runner |
| `services/sandbox` | Hardened non-root, no-egress Python 3.12 & Node 22 code execution microservice |
| `services/browser` | SSRF-guarded Headless Playwright Chromium microservice |
| `packages/graph-schema` | Canonical WorkflowGraph IR & Node Registry JSON Schemas |

---

## Documentation

- **Full Product Specification:** [`PRD.md`](./PRD.md) — Complete engineering specification covering architecture, execution semantics, all 31 nodes, PostgreSQL schema, API/event contracts, UI/UX design system, security architecture, showcase templates, testing strategy, and the 10-phase build plan.
- **Agent & Contributor Guide:** [`AGENTS.md`](./AGENTS.md) — Strict per-file atomic commit rules, engineering conventions, security non-negotiables, and verification gates.

---

## License

MIT License — see [`LICENSE`](./LICENSE).
