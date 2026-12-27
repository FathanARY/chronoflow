# AGENTS.md — ChronoFlow Engineering & Agent Operating Guide

This file defines mandatory operating rules, Git commit discipline, architecture conventions, and quality gates for every AI coding agent and contributor working in the **ChronoFlow** repository (`D:/Projects/Work/chronoflow`).

**Primary Source of Truth:** Read [`PRD.md`](./PRD.md) before designing or implementing any subsystem. ChronoFlow is a **full mature build (no MVP cuts)** — implement complete, production-grade functionality rather than stubs or deferred placeholders.

---

## 1. Mandatory Git Workflow & Per-File Commit Policy

> **CRITICAL RULE — STRICT PER-FILE ATOMIC COMMITS:**
> Every single time you create, modify, rename, or delete **any file**, you **MUST** immediately stage and commit **ONLY that single file** before proceeding to other files or finishing your turn.

### 1.1 Per-File Commit Execution Rules
1. **One File = One Commit:** Never batch multiple files into a single commit.
   - **Forbidden:** `git add .`, `git add -A`, `git commit -a`, or `git add file1 file2`.
   - **Required for create/edit:**
     ```bash
     git add -- <path/to/single-file>
     git commit -m "<type>(<scope>): <concise description>"
     ```
   - **Required for delete:**
     ```bash
     git rm -- <path/to/deleted-file>
     git commit -m "<type>(<scope>): remove <concise description>"
     ```
   - **Required for rename/move:**
     ```bash
     git mv -- <old-path> <new-path>
     git commit -m "refactor(<scope>): move <old-name> to <new-name>"
     ```
2. **Immediate Commit Cadence:**
   - Commit each file immediately after creating or editing it.
   - If a tool call or code generator (e.g., Alembic migration, package lockfile update, scaffolding CLI) touches multiple files in one step, commit **each generated/changed file individually in separate atomic commits** immediately afterward, verifying `git diff --cached --name-only` contains exactly **1 file** before each commit.
3. **Commit Message Convention (Conventional Commits):**
   - Format: `<type>(<scope>): <imperative summary>` (subject <= 72 characters, lowercase description, no trailing period).
   - **Allowed types:** `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `style`, `perf`, `ci`, `build`.
   - **Allowed scopes:** `web`, `canvas`, `copilot`, `timetravel`, `evals`, `hitl`, `api`, `auth`, `vault`, `rag`, `worker`, `engine`, `nodes`, `llm`, `mcp`, `sandbox`, `browser`, `db`, `schema`, `infra`, `ci`, `docs`, `repo`.
   - **Good examples:**
     - `feat(engine): add Tarjan SCC bounded cycle validator`
     - `fix(vault): enforce workspace AAD during AES-256-GCM decrypt`
     - `test(sandbox): add egress network isolation escape test`
     - `style(canvas): apply light-first Figma surface tokens to node card`

### 1.2 Automated `git push` Policy (Task-Boundary Sync)
1. **Do NOT push after every individual file commit** while a multi-file task is in progress (pushing half-finished cross-file edits breaks remote CI).
2. **Automatically run `git push origin main`** (or the active feature branch) **once a complete task or phase unit is finished AND all verification gates pass**:
   - Confirm `git status --short` is completely empty (every changed file has its own commit).
   - Confirm lint, typecheck, and relevant tests pass with zero failures.
   - Push to origin (`git push origin <current-branch>`).
3. **Safety Prohibitions:**
   - Never run `git push --force`, `git reset --hard` on pushed history, or `--no-verify` to bypass checks.
   - Never commit `.env`, API keys, private certificates, `node_modules/`, `__pycache__/`, `.venv/`, or local temporary artifacts.

---

## 2. Repository & Architecture Map

ChronoFlow is a **Hybrid Monorepo** combining a Next.js visual studio frontend with Python 3.12 backend and execution services:

| Path | Responsibility | Primary Stack |
|---|---|---|
| `apps/web/` | Light-First Clean Studio UI (Figma/Notion-style + Dark Mode toggle), React Flow v12 canvas, Copilot, Time-Travel Diff Workbench, Evals Lab, HITL Inbox, Shareable Mini-Apps | Next.js 15 (App Router), React 19, TypeScript (strict), Tailwind CSS v4, shadcn/ui, `@xyflow/react`, `elkjs`, Zustand, TanStack Query |
| `services/api/` | Control Plane REST API (`/api/v1/*`), WebSocket/SSE fan-out gateway, Auth/RBAC, AES-256-GCM Secrets Vault, Copilot orchestrator, RAG ingestion API, Evals coordinator, Alembic migrations, showcase seeders | Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2.0 (`asyncpg`), Alembic, PostgreSQL 16 + `pgvector` |
| `services/worker/` | Custom Async Graph Execution Engine (`GraphCompiler`, `AsyncScheduler`, bounded cycle controller, immutable `CheckpointStore`, O(1) `ReplayHydrator`), Safe Expression Engine + `SecretRedactor`, Multi-Provider `LLMGateway` (+ `MockDemoProvider`), Native MCP Client, 31 first-party nodes, Eval batch runner, Cron scheduler | Python 3.12, `asyncio`, ARQ + Redis 7, `httpx`, `pydantic` |
| `services/sandbox/` | Isolated non-root, no-egress Python 3.12 & Node 22 code execution microservice with strict OS `RLIMIT` quotas | Python 3.12, Node 22, FastAPI IPC, hardened Docker container |
| `services/browser/` | Headless Playwright Chromium pool microservice with mandatory SSRF route interception, Markdown extraction, and screenshots | Python 3.12, Playwright, Chromium |
| `packages/graph-schema/` | Canonical JSON Schema contracts for `WorkflowGraph` IR and Node Registry manifests shared between Python and TypeScript | JSON Schema (Draft 2020-12) |

---

## 3. Coding & Design Standards

### 3.1 Python Services (`services/*`)
- Target **Python 3.12+**; annotate all function signatures and return types strictly (`mypy --strict` compatible where practical).
- Use **Pydantic v2** for all API payloads, Graph IR models, Node config/output schemas, and settings (`pydantic-settings`).
- All database, HTTP, Redis, LLM, and MCP operations in FastAPI and ARQ workers MUST be non-blocking `async/await`. Never call synchronous `requests` or blocking `time.sleep` inside async paths.
- Use **UUIDv7** for primary keys across all tables.
- Enforce **multi-tenant isolation** at the repository layer: every workspace-owned query MUST filter explicitly by `workspace_id`.
- Use `structlog` for structured JSON logging; include `request_id`, `workspace_id`, `run_id`, and `step_execution_id` context fields.
- Format and lint with `ruff` (`ruff check` and `ruff format`).

### 3.2 Frontend Studio (`apps/web`)
- Strict TypeScript (`strict: true`); avoid `any` — define explicit interfaces or infer types from shared schemas.
- **Visual Design System (Mandatory):**
  - Default theme is **Light-First Clean Studio** (Figma/Notion-inspired: crisp `#F8F9FA` dot-grid canvas, `#FFFFFF` elevated surfaces, `1px solid #E5E7EB` hairline borders, refined subtle shadows, Indigo `#4F46E5` accent).
  - Every component MUST use semantic CSS custom properties / Tailwind theme tokens so the **Dark Mode toggle** (`next-themes`) works seamlessly with WCAG 2.1 AA contrast across all screens.
  - Use `Inter` for UI and `JetBrains Mono` with `tabular-nums` for expressions, JSON, latency, tokens, and USD cost counters.
- State management separation:
  - Server state (workflows, runs, evals, KB, secrets) → **TanStack Query**.
  - Interactive graph canvas, undo/redo history, live execution stream overlays, replay selection → **Zustand**.
- Keep React Flow canvas responsive (60 fps): memoize custom node/edge components (`React.memo`), avoid re-rendering unchanged nodes during token streaming.

### 3.3 Contract Synchronization
- Any change to the Workflow Graph IR, Node Manifest schema, or Execution Event envelope MUST update `packages/graph-schema/`, Python schemas (`services/api` / `services/worker`), and TypeScript types (`apps/web/src/types/`) in lockstep (with separate atomic commits per file).

---

## 4. Security & Reliability Non-Negotiables

1. **Zero Secret Leakage:**
   - Secrets are encrypted at rest with **AES-256-GCM** using `AAD = workspace_id || secret_name`.
   - API endpoints MUST NEVER return plaintext secret values.
   - All resolved secrets in worker execution contexts MUST pass through `SecretRedactor` before persisting `step_executions`, emitting SSE/WS events, exporting OTLP traces, or logging errors.
2. **SSRF Protection:**
   - Every outbound user-controlled URL (`action.http`, `services/browser`, Knowledge Base URL crawl, MCP server registration/calls, outbound webhooks) MUST be validated against the shared SSRF guard (DNS resolution + private/loopback/link-local/metadata IP blocklist + redirect re-checking).
3. **Code Execution Isolation:**
   - Never execute user-provided Python or JavaScript inside `services/api` or `services/worker` (no `eval`, `exec`, or local `subprocess`). Always dispatch to `services/sandbox`.
4. **Safe Replay Mode:**
   - Every node classified as `MUTATING` MUST check `context.safe_replay_mode` and return a deterministic dry-run payload without executing external side effects when Safe Replay Mode is active (default for Time-Travel Replays and Eval Runs).
5. **RBAC & Auth Enforcement:**
   - Every workspace route MUST declare and enforce its minimum required role (`viewer`, `editor`, `admin`, `owner`) per the RBAC Matrix in `PRD.md` Section 11.2.
   - Never skip authorization checks even when `ENABLE_DEMO_MODE=true`.

---

## 5. Verification Gates (Required Before Pushing a Completed Task)

Before running `git push` at the end of a task/milestone, execute the relevant checks for every service touched:

- **Python (`services/api`, `services/worker`, `services/sandbox`, `services/browser`):**
  - `ruff check .`
  - `ruff format --check .`
  - `mypy .`
  - `pytest`
- **Frontend (`apps/web`):**
  - `npm run lint`
  - `npx tsc --noEmit`
  - `npm run test`
- **Full-Stack / Infrastructure changes:**
  - Verify `docker compose config` validates cleanly.
  - Run affected integration / Playwright E2E tests (`MockDemoProvider` enables zero-key deterministic verification).

---

## 6. Execution & Build Roadmap Discipline

1. Follow the ordered **10-Phase Full-Build Plan** in `PRD.md` Section 14 sequentially so foundational schemas, auth, engine checkpoints, and contracts are rock-solid before higher-level UI and publishing layers build on them.
2. When starting a new phase or feature:
   - Read the corresponding section of `PRD.md`.
   - Plan the exact files to create/edit.
   - Implement cleanly file-by-file, committing **each file atomically immediately after writing/editing it**.
   - Run verification tests for the completed milestone.
   - Ensure `git status` is clean, then push to `origin`.
