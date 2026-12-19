# Secure Database MCP — Backend

FastAPI and FastMCP backend for the Secure Database remote PostgreSQL MCP server.

See the [root README](../README.md) and [docs/](../docs/) for full architecture, security controls, and setup instructions.

## Local run

```bash
uv sync
uv run uvicorn app.main:app --host 127.0.0.1 --port 8002
```

## Verification

```bash
uv run --extra dev pytest -q -p no:cacheprovider
uv run --extra dev ruff check app tests scripts
```
