# Secure Database — Remote PostgreSQL MCP Server

> **Public Code Showcase**
>
> This repository is a public engineering showcase intended for technical evaluation, portfolio review, and interview discussions.
>
> The actual production application is maintained in a separate private repository. Production deployment and AWS infrastructure are managed independently for security and operational reasons.
>
> This showcase preserves the relevant application architecture and implementation while excluding sensitive credentials, private infrastructure configurations, production deployment secrets, and user data.

---

## Navigation

- [Overview & Problem Statement](#1-project-overview)
- [Features & Technology Stack](#4-key-features)
- [System Architecture & Data Flow](#6-system-architecture)
- [Frontend & Backend Architecture](#8-frontend-architecture)
- [Authentication, Database & Security](#10-authentication-and-authorization)
- [Engineering Decisions & Challenges](#13-engineering-decisions-and-trade-offs)
- [Local Setup, API & Testing](#15-repository-structure)
- [Production Overview, Limitations & Author](#20-production-architecture-overview)
- Deep dives: [Architecture](docs/architecture.md) · [Security Model](docs/security.md) · [Setup Guide](docs/setup.md)

---

## 1. Project Overview

Secure Database is a hosted, multi-user **Model Context Protocol (MCP)** server that lets AI clients (such as Codex, Claude, or Cursor) inspect PostgreSQL schemas and execute strictly bounded, read-only SQL queries against a user's own database. Credentials are entered exclusively through an authenticated React web UI, encrypted at rest, and never passed through LLM prompts or MCP tool arguments.

- **Live site:** [mcp.mohamedasifs.tech](https://mcp.mohamedasifs.tech)

### Screenshots

Live captures from `https://mcp.mohamedasifs.tech` (public views only; no user credentials or real database data):

| Overview & Sample Workspace | Agent Setup Guide (`#agent`) |
| :---: | :---: |
| ![Secure Database hero and sample read-only workspace](assets/01-overview.png) | ![Secure Database MCP setup guide and first prompt](assets/02-connect-agent.png) |

## 2. Problem Statement

Connecting AI agents directly to PostgreSQL databases introduces three core risks:

1. **Credential exposure:** Passing database passwords or connection strings into chat prompts, tool calls, or client config files risks leaking secrets to model providers and logs.
2. **Unrestricted write/mutation access:** LLMs can generate `INSERT`, `UPDATE`, `DELETE`, `DROP`, data-modifying CTEs, `SELECT INTO`, or locking clauses (`FOR UPDATE`) if queries are not enforced as read-only at multiple layers.
3. **SSRF & resource exhaustion:** Allowing arbitrary hostnames or unbounded queries exposes internal/private network services, long-running locks, and excessive memory payloads.

## 3. Motivation

Many local MCP database servers require running stdio processes with plaintext credentials per machine. Secure Database explores how a **remote Streamable HTTP MCP service** can separate identity (OAuth 2.0 via Supabase Auth), credential storage (browser-only encrypted connection form), and query execution (AST validation, read-only transactions, DNS pinning, timeouts, and row/byte caps) in a single auditable codebase.

## 4. Key Features

Verified in `backend/` and `frontend/`:

- **Remote MCP over Streamable HTTP** mounted at `/mcp` via FastMCP (`stateless_http=True`).
- **Seven user-scoped MCP tools:** `connect_database`, `connection_status`, `disconnect_database`, `list_tables_tool`, `describe_table_tool`, `get_relationships_tool`, and `execute_read_query`.
- **Browser-only credential entry:** `connect_database` returns a setup URL rather than accepting secrets in tool arguments.
- **Supabase OAuth & email-verified account enforcement:** `VerifiedAccountProvider` rejects anonymous or unconfirmed accounts by calling a `SECURITY DEFINER` PostgreSQL function.
- **Encrypted HttpOnly browser sessions:** Server-side Supabase tokens are stored encrypted inside `private.browser_sessions` with `__Host-sdb_session` / `__Host-sdb_recovery` cookies.
- **Encrypted per-user target credentials:** PostgreSQL credentials are validated as read-only on save, encrypted with Fernet, and stored per `user_id` inside `private.database_connections`.
- **Defense-in-depth SQL safeguards:** `sqlglot` PostgreSQL AST allowlist/blocklist, `SET TRANSACTION READ ONLY`, `default_transaction_read_only=on`, `statement_timeout`, row truncation (`max_query_rows` + 1 probe), and JSON payload size cap (`max_result_size_mb`).
- **SSRF mitigation & TLS enforcement:** External hosts must resolve exclusively to globally routable IP addresses (pinned via `hostaddr`), with TLS required outside explicit loopback demo mode.
- **Schema & relationship discovery:** Reads table lists, column types/nullability, primary keys, and foreign keys via `information_schema` and `pg_catalog` (compatible with least-privilege `SELECT`-only roles).
- **Automated Alembic migrations:** Serialized startup migrations behind PostgreSQL advisory locks (or decoupled via `RUN_STARTUP_MIGRATIONS=false`).

## 5. Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend API & MCP** | Python `>=3.12`, FastAPI `0.165.1`, FastMCP `4.2.6`, Uvicorn `0.55.0`, Pydantic `2.14.4`, `pydantic-settings` `2.16.4`, `httpx2` `2.18.1` |
| **Database & SQL Safety** | PostgreSQL, SQLAlchemy `2.1.9`, `psycopg[binary]` `3.3.9`, Alembic `1.20.1`, SQLGlot `30.37.0` |
| **Security & Crypto** | `cryptography` `51.0.0` (Fernet), Supabase Auth (JWT `ES256`/`RS256` + OAuth consent), `SecretStr` masking |
| **Frontend** | React `19.2.0`, TypeScript `~5.9.3`, Vite `7.2.2`, React Router `7.9.6`, Axios `1.22.0` |
| **Testing & Tooling** | `pytest`, `pytest-asyncio`, `ruff`, `uv`, Docker, Docker Compose |

## 6. System Architecture

```mermaid
flowchart LR
    subgraph Clients["Clients"]
        AI["MCP Client\n(Streamable HTTP + OAuth)"]
        Browser["User Browser\n(React SPA)"]
    end

    subgraph App["FastAPI + FastMCP Server"]
        MW["BrowserApiMiddleware\n(CORS + Cache-Control: no-store)"]
        AuthAPI["/api/auth/*\n(Session & OAuth Consent)"]
        ConnAPI["/api/connection\n(GET / PUT / DELETE)"]
        MCP["/mcp\n(FastMCP Tools)"]
        Health["/health & /ready"]
        Safety["SQLReadOnlyValidator\n+ ReadOnlyQueryExecutor"]
        Store["ConnectionStore\n(Fernet + Short-Lived Engines)"]
    end

    subgraph ControlDB["Control Database (Supabase PostgreSQL)"]
        SupaAuth["Supabase Auth\n(/auth/v1 & OAuth Server)"]
        Private["private schema (RLS)\n- database_connections\n- browser_sessions\n- account_is_verified()"]
    end

    TargetDB["User's Target PostgreSQL\n(Public IP + TLS + Read-Only Role)"]

    AI -->|"Bearer JWT"| MCP
    Browser -->|"HttpOnly Cookie"| MW
    MW --> AuthAPI
    MW --> ConnAPI
    AuthAPI --> SupaAuth
    AuthAPI --> Private
    ConnAPI --> Store
    MCP -->|"Verify JWT + account_is_verified"| SupaAuth
    MCP --> Store
    MCP --> Safety
    Store --> Private
    Safety -->|"hostaddr pinned, READ ONLY, timeout"| TargetDB
```

## 7. Request and Data Flow

```mermaid
sequenceDiagram
    actor User
    participant Agent as MCP Client
    participant API as FastAPI / FastMCP
    participant Supa as Supabase Auth + DB
    participant Target as User PostgreSQL

    User->>Agent: Connect remote MCP server (/mcp)
    Agent->>API: OAuth discovery & authorization request
    User->>API: Sign in & verify email code (/signin, /signup), then approve (/oauth/consent)
    API->>Supa: Forward credentials & consent decision
    Supa-->>API: Tokens (stored encrypted in private.browser_sessions)
    API-->>Agent: OAuth authorization code -> Bearer JWT

    Agent->>API: Call execute_read_query(sql)
    API->>API: Verify JWT signature & reject anonymous accounts
    API->>Supa: SELECT private.account_is_verified(sub)
    API->>Supa: Load encrypted credentials for sub
    API->>API: Decrypt via Fernet, validate public IP & pin hostaddr
    API->>API: Validate single SELECT AST via sqlglot
    API->>Target: BEGIN; SET TRANSACTION READ ONLY; SET LOCAL statement_timeout
    Target-->>API: Stream rows via fetchmany() up to row & MB limits
    API-->>Agent: Structured columns, rows, row_count, execution_time_ms, truncated
```

## 8. Frontend Architecture

Located in `frontend/` (React 19 + TypeScript + Vite SPA):

- **`src/main.tsx`:** Defines routes for `/` (`Landing`), `/signin`, `/signup`, `/connect`, and `/oauth/consent`, lazy-loading the account shell (`src/account.tsx`).
- **`src/config.ts`:** Resolves `VITE_API_ORIGIN` (deriving `${apiOrigin}/mcp`) so the UI can be deployed separately from the API server.
- **`src/auth.ts`:** Handles browser API calls with HttpOnly session cookies, automatic renewal coordination, and safe error code mapping.
- **`src/workspace.tsx`:** Manages authenticated PostgreSQL connection status, credential submission (`PUT /api/connection`), and disconnection (`DELETE /api/connection`), including reconnection notices when saved credentials cannot be decrypted (`requires_reconnect`).
- **`src/product.tsx`:** Customer-facing overview and agent setup guide.
- **`public/_headers`:** Static hosting security headers for frontend delivery.

## 9. Backend Architecture

Located in `backend/app/`:

- **`main.py`:** Assembles FastAPI routes (`/health`, `/ready`, `/api/connection`, `/api/auth/*`, web redirects), applies `BrowserApiMiddleware`, and mounts FastMCP last at `/` so `/mcp` and OAuth discovery endpoints are served without shadowing API routes.
- **`lifecycle.py`:** Executes five logged startup phases: (1) configuration validation, (2) Supabase auth setup, (3) optional Alembic upgrades, (4) storage ping check, (5) ready; shuts down the control DB pool cleanly. Wraps blocking SQLAlchemy calls in `anyio.to_thread.run_sync` with a `CapacityLimiter` (`max_concurrent_queries`).
- **`config.py`:** Strict `pydantic-settings` validation (`hide_input_in_errors=True`, `SecretStr`, TLS-enforced `postgresql+psycopg` URLs, non-dashboard Supabase API origin checks, HTTPS origin enforcement outside loopback).
- **`auth.py`:** `VerifiedAccountProvider` extends FastMCP's `SupabaseProvider` to reject anonymous tokens and re-verify confirmed, unbanned, non-deleted account state in PostgreSQL.
- **`mcp/tools.py` & `mcp/server.py`:** Registers the seven MCP tools and sanitizes database exceptions so raw driver errors or credentials never leak to clients.
- **`services/connections.py`:** Manages `ConnectionStore` using Fernet encryption (key derived via SHA-256 of `SESSION_ENCRYPTION_SECRET`) and creates **short-lived, single-connection target engines** (`pool_size=1`, `max_overflow=0`) disposed immediately after each operation.
- **`services/database.py`:** Enforces global-IP DNS validation with `hostaddr` pinning, TLS requirement, read-only session defaults, and `pg_catalog`/`information_schema` inspection.
- **`services/sql_safety.py`:** Implements `SQLReadOnlyValidator` and `ReadOnlyQueryExecutor`.
- **`services/browser_auth.py`:** Server-side Supabase Auth proxy storing hashed session IDs and encrypted token pairs in `private.browser_sessions`.
- **`services/migrations.py`:** Programmatic Alembic runner (`upgrade head`).

## 10. Authentication and Authorization

Two separate auth boundaries exist:

1. **MCP Clients (`/mcp` & Bearer API requests):** Clients authenticate via Supabase OAuth 2.0 (`ES256` or `RS256` JWTs). `api_user()` and `mcp_user()` derive `user_id` strictly from the verified JWT `sub` UUID—no client-supplied user ID is ever accepted.
2. **Browser UI (`/api/auth/*` & cookie API requests):** Credentials are exchanged server-side with Supabase Auth; access and refresh tokens remain encrypted in `private.browser_sessions`. Browsers receive only an opaque random session ID inside an `HttpOnly`, `SameSite=Lax` cookie (`__Host-sdb_session` over HTTPS). Origin checks (`allowed_browser_origin`) mitigate CSRF on credentialed requests.

## 11. Database Design

Alembic revisions under `backend/app/migrations/versions/` isolate all application state inside a restricted `private` PostgreSQL schema:

| Object | Migration | Purpose & Access Control |
| :--- | :--- | :--- |
| `private.database_connections` | `0001_user_connections` | Stores one encrypted credential blob per `user_id` (`REFERENCES auth.users ON DELETE CASCADE`). RLS enabled; revoked from `PUBLIC`, `anon`, `authenticated`; accessible only to `mcp_backend`. |
| `private.account_is_verified(uuid)` | `0002_verified_accounts` | `SECURITY DEFINER` SQL function (`SET search_path = ''`) returning only a boolean checking non-anonymous, email-confirmed, unbanned, non-deleted status in `auth.users`. |
| `private.browser_sessions` | `0003_browser_sessions` | Stores `id_hash` (PK), `user_id`, `email`, `purpose` (`account` \| `recovery`), `encrypted_tokens`, `access_expires_at`, and `expires_at` (indexed for expiry cleanup). RLS enabled; `mcp_backend` only. |

A dedicated least-privilege runtime role (`mcp_backend`, `NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT`) separates normal request handling from schema migration ownership (`MIGRATION_DATABASE_URL`).

## 12. Security Architecture

Full threat model and control breakdown are documented in [docs/security.md](docs/security.md). Key layers:

1. **Zero credentials in MCP prompts/responses:** `connect_database` returns only a URL; `safe_metadata()` omits passwords.
2. **Encryption at rest:** Target DB credentials and Supabase session tokens are Fernet-encrypted with a server-side secret kept outside the database.
3. **SSRF & DNS rebinding protection:** Hostnames are resolved before engine creation, every returned IP must satisfy `ipaddress.is_global`, and the validated IP is pinned via `psycopg` `hostaddr`.
4. **AST-level SQL gate (`sqlglot`):** Accepts a single statement whose root is `Select`, `Union`, `With`, `Subquery`, `Values`, or `Paren`, containing a `Select`, and walks the entire AST blocking `Insert`, `Update`, `Delete`, `Drop`, `Alter`, `TruncateTable`, `Create`, `Grant`, `Revoke`, `Command`, `Merge`, `Into`, `Lock`, `Returning`, `Set`, `Call`, `Execute`, `Analyze`, `Vacuum`, `Copy`, `Pragma`, `Transaction`, `Commit`, and `Rollback`.
5. **Transaction & connection guardrails:** `options="-c default_transaction_read_only=on -c statement_timeout=5000"` plus per-query `SET TRANSACTION READ ONLY` and `SET LOCAL statement_timeout`.
6. **Resource caps:** Outer `LIMIT (max_query_rows + 1)` wrapper, streaming `fetchmany(min(100, row_limit + 1))`, UTF-8 JSON size accounting capped at `max_result_size_mb`, and per-process concurrency limiter (`max_concurrent_queries`).
7. **Error sanitization:** Raw SQLAlchemy/psycopg exceptions are suppressed from API and MCP responses; `ConnectionStore.status()` detects `InvalidToken` safely and flags `requires_reconnect: true` without overwriting stored ciphertext.

## 13. Engineering Decisions and Trade-offs

- **Short-lived target engines instead of pooled tenant connections:** Disposing each target engine immediately after a tool call avoids stale cached credentials when a user updates or disconnects a database and prevents cross-user pool reuse, at the cost of per-call TCP/TLS handshake latency.
- **SQLGlot AST validation + PostgreSQL read-only transactions:** Neither layer alone is sufficient (parsers can miss dialect edge cases; `READ ONLY` transactions do not block arbitrary privileged functions). Combining both with a user-supplied `SELECT`-only role creates defense in depth.
- **`pg_catalog` over `information_schema` for PK/FK metadata:** Querying `pg_constraint`, `pg_class`, `pg_namespace`, and `pg_attribute` ensures least-privilege `SELECT`-only roles can inspect relationships that `information_schema` views sometimes hide.
- **Stateless HTTP MCP (`stateless_http=True`):** Simplifies horizontal scaling and container restarts without relying on sticky in-memory session state.

## 14. Technical Challenges and Solutions

- **Preventing credential leakage on startup/validation errors:** `pydantic-settings` runs with `hide_input_in_errors=True`, and `get_settings()` maps validation failures to human-readable field hints without echoing values.
- **Graceful handling of rotated/invalid encryption keys:** If `InvalidToken` occurs when decrypting a saved connection, `status()` returns `connected: false, requires_reconnect: true` without destroying the encrypted record or returning a 500 error.
- **DNS rebinding window mitigation:** Validating resolved IPs and pinning `hostaddr` in `connect_args` stops a malicious hostname from switching between a public IP during validation and a private IP (`169.254.169.254`, `10.0.0.0/8`) during connect.

## 15. Repository Structure

```text
secure-database-mcp/
├── backend/
│   ├── app/
│   │   ├── api/            # health, browser_auth, connections, web redirects
│   │   ├── mcp/            # FastMCP server setup & 7 MCP tools
│   │   ├── migrations/     # Alembic environment & 3 versioned revisions
│   │   ├── schemas/        # Pydantic input models
│   │   ├── services/       # connections, database, sql_safety, browser_auth, migrations
│   │   ├── web/            # Empty placeholder dirs (api/web.py redirects to FRONTEND_URL or returns 404)
│   │   ├── auth.py         # VerifiedAccountProvider & auth dependencies
│   │   ├── config.py       # Strict pydantic-settings validation
│   │   ├── dependencies.py # Typed FastAPI dependency wiring
│   │   ├── errors.py       # Safe HTTP error handlers
│   │   ├── lifecycle.py    # 5-step startup & bounded thread executor
│   │   └── main.py         # FastAPI assembly & FastMCP mount
│   ├── scripts/
│   │   └── smoke_check.py  # Hosted OAuth/MCP smoke verification script
│   ├── tests/              # Unit & optional live PostgreSQL integration tests
│   ├── .dockerignore
│   ├── .env.example
│   ├── alembic.ini
│   ├── docker-compose.yml
│   ├── Dockerfile
│   ├── pyproject.toml
│   ├── README.md
│   └── uv.lock
├── frontend/
│   ├── public/             # _headers security header config
│   ├── src/                # React 19 SPA (landing, auth, consent, connection UI)
│   ├── .env.example
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   ├── README.md
│   └── tsconfig.json
├── docs/
│   ├── architecture.md
│   ├── security.md
│   └── setup.md
├── assets/                 # Verified live UI screenshots from mcp.mohamedasifs.tech
├── .gitignore
└── README.md
```

## 16. Local Installation Instructions

See [docs/setup.md](docs/setup.md) for full Supabase configuration and local PostgreSQL demo steps. Quick start:

```bash
# Backend
cd backend
cp .env.example .env
uv sync --extra dev
uv run uvicorn app.main:app --host 127.0.0.1 --port 8002

# Frontend (separate terminal)
cd frontend
cp .env.example .env
npm ci
npm run dev
```

## 17. Environment Configuration

Copy `backend/.env.example` to `backend/.env` and `frontend/.env.example` to `frontend/.env`. Required backend settings include `BASE_URL`, `SUPABASE_PROJECT_URL`, `SUPABASE_PUBLISHABLE_KEY`, `SESSION_DATABASE_URL`, `MIGRATION_DATABASE_URL` (when `RUN_STARTUP_MIGRATIONS=true`), and `SESSION_ENCRYPTION_SECRET` (>= 32 characters). All placeholders are non-secret.

## 18. API Documentation

| Endpoint | Method(s) | Auth | Description |
| :--- | :--- | :--- | :--- |
| `/health` | `GET` | None | Liveness probe (`{"status": "ok"}`) |
| `/ready` | `GET` | None | Readiness probe verifying `private` schema & function access |
| `/mcp` | Streamable HTTP | Bearer JWT | FastMCP endpoint exposing the 7 database tools |
| `/api/connection` | `GET`, `PUT`, `DELETE` | Bearer JWT or Session Cookie | Inspect, save/replace (verified read-only), or delete user DB connection |
| `/api/auth/login` | `POST` | Origin check | Password login proxy; sets encrypted HttpOnly session cookie |
| `/api/auth/signup` | `POST` | Origin check | Account registration (`202 Accepted`; requires email verification) |
| `/api/auth/resend` | `POST` | Origin check | Resend signup verification OTP (`202 Accepted`) |
| `/api/auth/recover` | `POST` | Origin check | Password recovery OTP request (`202 Accepted`) |
| `/api/auth/verify` | `POST` | Origin check | Verify 6–10 digit signup or recovery code |
| `/api/auth/session` | `GET` | Session Cookie | Return public account metadata & expiry |
| `/api/auth/refresh` | `POST` | Session Cookie | Serialized upstream token renewal |
| `/api/auth/logout` | `POST` | Session Cookie | Revoke stored session & clear cookie (`204`) |
| `/api/auth/recovery/password` | `POST` | Recovery Cookie | Complete password reset (`204`) |
| `/api/auth/consent/{authorization_id}` | `GET`, `POST` | Session Cookie | Inspect OAuth client details & approve/deny MCP access |
| `/`, `/connect`, `/oauth/consent` | `GET` | None | Redirect browser paths to configured `FRONTEND_URL` |

## 19. Testing Instructions

```bash
cd backend
uv run --extra dev pytest -q -p no:cacheprovider
uv run --extra dev ruff check app tests scripts

# Optional live PostgreSQL integration test
TEST_POSTGRES_URL="postgresql+psycopg://..." uv run --extra dev pytest tests/test_postgres_integration.py -q

# Frontend typecheck & production build
cd ../frontend
npm run build
```

## 20. Production Architecture Overview

In the private production deployment (infrastructure templates and CI/CD workflows are intentionally excluded from this showcase):

- The containerized FastAPI + FastMCP backend runs on **AWS ECS Fargate** with **Amazon ECR** image storage, **AWS Secrets Manager** for credentials, and **CloudWatch** logging.
- Public HTTPS ingress is routed through **Cloudflare Tunnel** (no direct inbound container exposure required).
- Automated CI/CD builds, tests, runs database migrations as a dedicated task, and deploys updates via **GitHub Actions** using **AWS OIDC** (no long-lived AWS keys).
- The React frontend builds to static assets hosted separately (Cloudflare Pages-compatible `_headers` included).

## 21. Known Limitations

- **Supabase JWT audience binding (RFC 8707):** FastMCP's Supabase provider does not guarantee resource-specific token audience binding; project-issued tokens should not be treated as independently audience-bound to this MCP server alone (noted in source README).
- **Read-only transactions are not a full sandbox:** Privileged PostgreSQL functions could still cause side effects if granted; users must connect with a dedicated least-privilege `SELECT`-only PostgreSQL role.
- **External client validation:** Automated protocol tests do not certify end-to-end compatibility across every external MCP client (ChatGPT, Claude, Cursor, Codex).

## 22. Future Improvements

- Add rate limiting at the application/edge layer for signup, verification, and query execution endpoints.
- Support optional PostgreSQL SSL root CA pinning per user connection for `verify-full` with custom CAs.
- Add automated end-to-end Playwright tests against the React onboarding and OAuth consent flows.
- Provide structured query explain/plan inspection tools under the same AST guardrails.

## 23. Author

**Mohamed Asif S** — AI & Backend Engineer

- Portfolio: [mohamedasifs.tech](https://mohamedasifs.tech)
- GitHub: [github.com/MohamedAsifS](https://github.com/MohamedAsifS)
- LinkedIn: [linkedin.com/in/MohamedAsifSCode](https://www.linkedin.com/in/MohamedAsifSCode/)
- LeetCode: [leetcode.com/u/Asifar](https://leetcode.com/u/Asifar/)
- Email: [maasifar@gmail.com](mailto:maasifar@gmail.com)
