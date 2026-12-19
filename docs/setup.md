# Local Setup Guide — Secure Database MCP

## Prerequisites

- Python `3.12+` and `uv`
- Node.js `20+` and `npm`
- A Supabase project (PostgreSQL + Auth + OAuth server)
- Optional: Docker & Docker Compose

## 1. Configure Supabase

1. Enable **Email/Password**, **Allow new users to sign up**, and **Confirm email**.
2. Disable **Allow anonymous sign-ins**.
3. Set password minimum length to 8 characters and configure OTP email templates showing `{{ .Token }}` (6–10 digits).
4. Enable the **OAuth server** and dynamic client registration:
   - Site URL: `http://127.0.0.1:5173` (matches `FRONTEND_URL`)
   - Authorization Path: `/oauth/consent`
5. Ensure asymmetric JWT signing (`ES256` or `RS256`).
6. Copy both database URLs with `sslmode=require` or `verify-full` using the `postgresql+psycopg://` scheme:
   - `MIGRATION_DATABASE_URL`: owner connection (direct or session pooler, **not** transaction pooler)
   - `SESSION_DATABASE_URL`: `mcp_backend` runtime role (created automatically by migration `0001_user_connections`; set its password separately after the first migration)

## 2. Configure and Run the Backend

```bash
cd backend
cp .env.example .env
# Generate a strong encryption secret:
python -c "import secrets; print(secrets.token_urlsafe(48))"
# Edit .env with your Supabase values and generated secret.

uv sync --extra dev
uv run uvicorn app.main:app --host 127.0.0.1 --port 8002
```

For a local Docker PostgreSQL demo on loopback:
- Set `LOCAL_POSTGRES_DEMO=true`
- Set `BASE_URL=http://127.0.0.1:8002`
- Connect to `localhost` or `127.0.0.1` (the app pins `hostaddr=127.0.0.1` without TLS only under this explicit loopback mode).

## 3. Configure and Run the Frontend

```bash
cd frontend
cp .env.example .env
# Set VITE_API_ORIGIN=http://127.0.0.1:8002
npm ci
npm run dev
```

Open `http://127.0.0.1:5173`.

## 4. Run Tests & Checks

```bash
# Backend unit tests & lint
cd backend
uv run --extra dev pytest -q -p no:cacheprovider
uv run --extra dev ruff check app tests scripts

# Optional real PostgreSQL integration test
TEST_POSTGRES_URL="postgresql+psycopg://..." uv run --extra dev pytest tests/test_postgres_integration.py -q

# Frontend typecheck & production build
cd ../frontend
npm run build
```

## 5. Smoke Check Against a Running Endpoint

```bash
cd backend
uv run python scripts/smoke_check.py http://127.0.0.1:8002/mcp
```

## 6. Docker

```bash
cd backend
docker compose up --build -d
```

Compose binds the container to `127.0.0.1:8002:8000` and loads variables from `backend/.env`.
