# Security Model — Secure Database MCP

This document traces every security control directly to its implementation in `backend/app/`.

## 1. Identity & Access Control

| Control | Implementation | Purpose |
| :--- | :--- | :--- |
| Asymmetric JWT verification | `app/auth.py` (`VerifiedAccountProvider`) | Verifies `ES256`/`RS256` tokens against Supabase Auth keys. |
| Anonymous & unverified account blocking | `private.account_is_verified(uuid)` (`0002_verified_accounts.py`) | Rejects anonymous, unconfirmed, banned, or soft-deleted accounts on both MCP calls and API requests. |
| Server-derived tenant identity | `subject()` / `mcp_user()` / `api_user()` | Always derives `user_id` from verified JWT `sub` or server session; ignores client-supplied IDs. |
| HttpOnly browser sessions | `app/api/browser_auth.py` | Stores hashed session IDs (`id_hash`) and encrypted Supabase tokens server-side; sets `__Host-sdb_session` (`HttpOnly`, `Secure`, `SameSite=Lax`) over HTTPS. |
| Origin CSRF protection | `allowed_browser_origin()` + `BrowserApiMiddleware` | Restricts credentialed browser endpoints to configured origins and attaches `Cache-Control: no-store`. |

## 2. Database Credential Protection

- **Browser-only entry:** `connect_database` returns only `{ "setup_url": "<origin>/connect" }`; secrets never traverse LLM prompts or tool arguments.
- **Masking:** `DatabaseCredentials.password` uses Pydantic `SecretStr` to prevent accidental exposure in reprs or logs.
- **Encryption at rest:** `ConnectionStore` derives a Fernet key from SHA-256 of `SESSION_ENCRYPTION_SECRET` (minimum 32 chars). Encrypted ciphertext stays in `private.database_connections`, while the encryption secret lives outside Supabase.
- **Least-privilege DB isolation:** `private` schema, tables, and function revoke all privileges from `PUBLIC`, `anon`, and `authenticated`. Row-Level Security is enabled, and only the non-superuser `mcp_backend` role is granted runtime access.
- **Key-change resilience:** On `InvalidToken`, `ConnectionStore.status()` returns `connected: false, requires_reconnect: true` without overwriting ciphertext or leaking tracebacks.

## 3. SSRF & Transport Protection

Implemented in `backend/app/services/database.py`:

- Outside explicit local demo mode (`LOCAL_POSTGRES_DEMO=true` **and** loopback `BASE_URL`), `ssl_mode="disable"` is rejected.
- Hostnames are resolved via `socket.getaddrinfo()`, and **every** resolved address must pass `ipaddress.ip_address(ip).is_global`.
- The validated IP is passed via `psycopg` `connect_args={"hostaddr": hostaddr}`, closing DNS rebinding gaps between validation and TCP connection.

## 4. Layered Read-Only SQL Enforcement

Implemented in `backend/app/services/sql_safety.py`:

1. **Single-statement parsing:** `sqlglot.parse(sql, read="postgres")` rejects empty input, parse errors, and multi-statement strings (`len != 1`).
2. **Root expression allowlist:** Only `Select`, `Union`, `With`, `Subquery`, `Values`, and `Paren` roots containing at least one `Select` node are accepted.
3. **Full AST walk blocklist:** Rejects data-modifying CTEs, `SELECT INTO`, locking reads, DDL, DCL, and session commands (`Insert`, `Update`, `Delete`, `Drop`, `Alter`, `TruncateTable`, `Create`, `Grant`, `Revoke`, `Command`, `Merge`, `Into`, `Lock`, `Returning`, `Set`, `Call`, `Execute`, `Analyze`, `Vacuum`, `Copy`, `Pragma`, `Transaction`, `Commit`, `Rollback`).
4. **PostgreSQL connection defaults:** `options="-c default_transaction_read_only=on -c statement_timeout=5000"` applied at connect time.
5. **Transaction-level enforcement:** Every execution begins with `SET TRANSACTION READ ONLY` and `SET LOCAL statement_timeout = <ms>`.
6. **Bounded results:** Wraps SQL as `SELECT * FROM (<normalized>) AS mcp_read_query LIMIT <max_query_rows + 1>`, streams batches with `fetchmany()`, sets `truncated=True` if extra rows exist, and enforces `max_result_size_mb`.

## 5. Known Security Boundaries

- **Privileged database functions:** PostgreSQL `READ ONLY` transactions do not fully sandbox `SECURITY DEFINER` or side-effecting functions if granted to the connected role. Always connect a dedicated least-privilege `SELECT`-only role.
- **RFC 8707 audience binding:** As noted in FastMCP's Supabase provider documentation, project-issued Supabase JWTs are not independently audience-bound to this MCP server alone.
- **Error hygiene:** Raw database exceptions are intentionally suppressed from HTTP/MCP responses and logged only as exception class names.
