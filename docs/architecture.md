# Architecture Overview — Secure Database MCP

This document details the runtime architecture verified directly against `backend/` and `frontend/`.

## Component Boundaries

1. **React SPA (`frontend/`):** Static client handling landing copy, sign-in/sign-up, OTP verification, OAuth consent approval/denial, and target PostgreSQL credential management. It never stores Supabase JWTs in `localStorage` or talks directly to target PostgreSQL databases.
2. **FastAPI Host (`backend/app/main.py`):** Exposes health probes (`/health`, `/ready`), cookie-authenticated browser auth endpoints (`/api/auth/*`), connection management (`/api/connection`), and web redirect routes (`/`, `/connect`, `/oauth/consent`). FastMCP is mounted last at `/` so `/mcp` and OAuth discovery paths resolve cleanly.
3. **FastMCP Tool Layer (`backend/app/mcp/`):** Stateless Streamable HTTP server (`stateless_http=True`) exposing seven tools backed by `ConnectionStore` and `ReadOnlyQueryExecutor`.
4. **Control Database (Supabase PostgreSQL):** Hosts Supabase Auth (`auth.users`) and the isolated `private` schema containing encrypted connection credentials, encrypted browser sessions, and `private.account_is_verified(uuid)`.
5. **Target PostgreSQL Databases:** User-owned external PostgreSQL servers reached via short-lived, single-connection SQLAlchemy engines (`pool_size=1`, `max_overflow=0`).

## Startup Lifecycle

`backend/app/lifecycle.py` executes five logged startup stages:

1. **Validate configuration:** Loads `Settings` with `hide_input_in_errors=True` and strict URL/TLS/secret checks.
2. **Configure authentication:** Builds `VerifiedAccountProvider` (extending FastMCP `SupabaseProvider`) wired to `account_is_verified()`.
3. **Apply Alembic migrations (optional):** Runs `upgrade_database()` when `RUN_STARTUP_MIGRATIONS=true`, serialized via PostgreSQL advisory lock so concurrent workers do not race.
4. **Verify storage:** Calls `ConnectionStore.ping()` to assert read access to `private.database_connections`, `private.browser_sessions`, and `private.account_is_verified(NULL::uuid)`.
5. **Serve MCP & API:** Enters `mcp_app.lifespan(app)` and logs readiness on `/mcp`. On shutdown, `store.close()` disposes the control database pool.

## Concurrency Model

Blocking SQLAlchemy/psycopg calls (both control DB and user target DB operations) execute inside worker threads via `anyio.to_thread.run_sync(..., limiter=CapacityLimiter(max_concurrent_queries))`. This prevents slow target database queries from stalling the FastAPI event loop while bounding simultaneous database connections per process.

## Database Schema (Control DB)

```mermaid
erDiagram
    AUTH_USERS ||--o| DATABASE_CONNECTIONS : owns
    AUTH_USERS ||--o{ BROWSER_SESSIONS : holds

    AUTH_USERS {
        uuid id PK
        boolean is_anonymous
        timestamptz email_confirmed_at
        timestamptz banned_until
        timestamptz deleted_at
    }

    DATABASE_CONNECTIONS {
        uuid user_id PK,FK
        text encrypted_credentials
        timestamptz updated_at
    }

    BROWSER_SESSIONS {
        text id_hash PK
        uuid user_id FK
        text email
        text purpose
        text encrypted_tokens
        bigint access_expires_at
        bigint expires_at
    }
```

## Production Deployment Topology (Conceptual)

Production infrastructure manifests and CI/CD workflows are omitted from this showcase. Conceptually:

```mermaid
flowchart LR
    Users["Browsers & MCP Clients"] --> CF["Cloudflare Edge + Tunnel"]
    CF --> ECS["AWS ECS Fargate\n(FastAPI + FastMCP container)"]
    ECS --> SM["AWS Secrets Manager"]
    ECS --> CW["CloudWatch Logs"]
    ECS --> Supa["Supabase Auth & PostgreSQL"]
    ECS --> Target["User Target PostgreSQL"]
    Pages["Static Frontend Host"] --> Users
```
