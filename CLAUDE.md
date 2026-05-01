# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Setup

```bash
# Install all dependencies, copy .env example files, and initialize the database
yarn setup

# Start all three services concurrently
yarn dev:all

# Or start individually in separate terminals
yarn dev:server      # Express server on :3001
yarn dev:frontend    # Vite/React on :3000
yarn dev:collector   # Document collector on :8888
```

## Commands

```bash
# Linting (auto-fix)
yarn lint                    # lint all three packages
cd server && yarn lint       # lint server only
cd frontend && yarn lint     # lint frontend only
cd collector && yarn lint    # lint collector only

# Linting (check only, used in CI)
yarn lint:ci

# Tests (run from repo root)
yarn test                                          # run all Jest tests
npx jest server/__tests__/models/user.test.js      # run a single test file
npx jest --testPathPattern="TextSplitter"          # run tests matching a pattern

# Database
yarn prisma:generate   # regenerate Prisma client after schema changes
yarn prisma:migrate    # run migrations
yarn prisma:seed       # seed the database
yarn prisma:setup      # generate + migrate + seed (full setup)
yarn prisma:reset      # wipe and re-migrate the SQLite DB

# Swagger docs
cd server && yarn swagger   # regenerate openapi.json from JSDoc annotations

# Translations
yarn translations:verify    # verify all translation files are complete
yarn translations:normalize # normalize and sort translation files
```

## Architecture Overview

AnythingLLM is a three-process application where each process runs independently:

### `server/` — Express API (Node.js, CJS modules)
The central backend. Handles authentication, workspace management, chat orchestration, and all database operations. Starts on port 3001. In production it also serves the built React frontend as static files from `server/public/`.

**Key architectural patterns:**
- All routes are registered in `server/index.js` and defined in `server/endpoints/`. Each endpoint file exports a function that receives the Express router and registers its routes.
- Auth middleware lives in `server/utils/middleware/`. The key middleware is `validatedRequest` (checks JWT or static auth token) and `flexUserRoleValid`/`strictMultiUserRoleValid` (RBAC). Single-user vs. multi-user mode is detected at runtime from `system_settings`.
- The system has two auth modes toggled by `system_settings.multi_user_mode`: **single-user** (one password, no user accounts) and **multi-user** (full user accounts with roles: `admin`, `manager`, `default`).
- All LLM provider selection, embedding engine selection, and vector DB selection is runtime-configurable via environment variables. The factory functions `getLLMProvider()`, `getEmbeddingEngineSelection()`, and `getVectorDbClass()` in `server/utils/helpers/index.js` instantiate the correct provider class based on `LLM_PROVIDER`, `EMBEDDING_ENGINE`, and `VECTOR_DB` env vars.
- **Provider classes** follow a consistent interface defined by JSDoc typedefs in `server/utils/helpers/index.js` (`BaseLLMProvider`, `BaseVectorDatabaseProvider`, `BaseEmbedderProvider`). When adding a new provider, implement all methods from the relevant base interface.
- Prisma is used exclusively for the SQLite (default) or PostgreSQL database. The client is a singleton exported from `server/utils/prisma/index.js`. Model files in `server/models/` wrap Prisma calls and contain `migrations()` methods for lightweight column-level migrations that run at startup (see `server/utils/database/index.js`).
- The `server/storage/` directory stores uploaded documents (`documents/`), LanceDB files (`lancedb/`), vector cache (`vector-cache/`), and the SQLite database (`anythingllm.db`). In production, override with `STORAGE_DIR` env var.
- Background jobs run via Bree (a Node.js job scheduler) managed by `BackgroundService` in `server/utils/BackgroundWorkers/`. Job scripts live in `server/jobs/`. Scheduled user-defined jobs use `scheduled_jobs` + `scheduled_job_runs` Prisma models.

### `collector/` — Document Processor (Node.js, CJS modules)
A separate Express service on port 8888 that handles document ingestion: parsing files (PDF, DOCX, XLSX, etc.), scraping URLs/YouTube, cloning Git repos, and connecting to external sources (Confluence, Notion, etc.). The server never processes documents directly — it calls the collector via `CollectorApi` (`server/utils/collectorApi/index.js`).

**Security:** All requests from server→collector are signed with an RSA keypair (`CommunicationKey`) and verified by `verifyPayloadIntegrity` middleware. The collector port should never be exposed publicly.

### `frontend/` — React SPA (Vite, ES modules)
Built with React 18 + React Router v6 + Tailwind CSS. The `@` alias maps to `frontend/src/`. In development, the Vite dev server proxies nothing — the frontend calls `VITE_API_BASE` (default `/api`) which in dev hits the server directly. Contexts in `src/` (e.g., `AuthContext`, `ThemeContext`, `LogoContext`) provide global state.

API calls from the frontend go through model files in `frontend/src/models/` (e.g., `Workspace`, `System`, `Document`), which are plain objects with async methods that call `fetch()` with `baseHeaders()`. Streaming chat uses `@microsoft/fetch-event-source`.

## Chat Flow

1. Frontend sends a POST to `/api/workspace/:slug/stream-chat` (or via workspace thread endpoint).
2. `streamChatWithWorkspace()` in `server/utils/chats/stream.js` orchestrates the flow:
   - Checks for slash commands (`/reset`, user presets).
   - Checks if the message is an agent invocation (`@agent` prefix or `automatic` chat mode with a provider supporting native tool calling).
   - If agent: routes to `AgentHandler` → `AIbitat` (custom multi-agent framework in `server/utils/agents/aibitat/`).
   - If normal chat: calls `getLLMProvider()` + `getVectorDbClass()`, performs similarity search, builds prompt, streams response.
3. Responses are streamed as Server-Sent Events (SSE) chunks written via `writeResponseChunk()`.

## Agent System

The agent system uses a custom framework called **AIbitat** (`server/utils/agents/aibitat/`). Agents are powered by LangChain chat model wrappers (in `aibitat/providers/`) rather than the direct LLM provider classes used for normal chat. Agent plugins (tools) live in `server/utils/agents/aibitat/plugins/`. Custom user-imported plugins and MCP server tools are loaded dynamically. Agent flows (multi-step automated pipelines) are stored as JSON files in `storage/plugins/agent-flows/` and executed by `AgentFlows` + `FlowExecutor`.

## Adding a New LLM Provider

1. Create a provider class in `server/utils/AiProviders/<name>/index.js` implementing the `BaseLLMProvider` interface.
2. Add a case in the three switch statements in `server/utils/helpers/index.js`: `getLLMProvider()`, `getLLMProviderClass()`, and `getBaseLLMProviderModel()`.
3. Create a matching agent provider in `server/utils/agents/aibitat/providers/<name>.js` extending `Provider`.
4. Add the new provider case in `server/utils/agents/aibitat/providers/index.js`.
5. Add the corresponding frontend settings UI under `frontend/src/components/LLMSelection/` and update `frontend/src/models/system.js`.

## Adding a New Vector Database

1. Create a class in `server/utils/vectorDbProviders/<name>/index.js` extending `VectorDatabase` (from `server/utils/vectorDbProviders/base.js`).
2. Add a case in `getVectorDbClass()` in `server/utils/helpers/index.js`.
3. Add the frontend settings UI under `frontend/src/components/VectorDBSelection/`.

## Key Environment Variables

Server (`.env.development` / `.env`):
- `LLM_PROVIDER` — active LLM (e.g., `openai`, `anthropic`, `ollama`)
- `VECTOR_DB` — active vector store (default: `lancedb`)
- `EMBEDDING_ENGINE` — embedder (default: native local model)
- `JWT_SECRET`, `SIG_KEY`, `SIG_SALT` — required for auth and encryption
- `STORAGE_DIR` — override storage path (important for Docker/production)
- `COLLECTOR_PORT` — collector service port (default: `8888`)
- `SERVER_PORT` — server port (default: `3001`)
- `DATABASE_URL` — set this (and change `schema.prisma` datasource) to use PostgreSQL instead of SQLite

Frontend (`.env`):
- `VITE_API_BASE` — API base URL (default: `/api`; set to `http://localhost:3001/api` for local dev with separate ports)

## Testing Notes

Tests use Jest and live in `__tests__/` directories within `server/` and `collector/`. There is no test runner configuration at the root beyond what's in `package.json`. Tests do not require a running server or database — they test utilities, models, and helpers in isolation.
