---
agent: agent
description: Get my development workspace ready
tools: ['execute/runTask', 'execute/runInTerminal', 'read', 'search', 'todo']
---

Your goal is to successfully build and run the workspace as local development environment.

## Mandatory Development Checklist
- [ ] Lint code (`uv run ruff check .`)
- [ ] Build project (if applicable)
- [ ] Run tests (`uv run pytest`)

## Setup Checklist
- [ ] Dependencies installed (Python 3.13+, uv)
- [ ] Sync deps (`uv sync`)
- [ ] Start server (`uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`)
- [ ] Open site (`$BROWSER http://localhost:8000`)
- [ ] Welcome tour

## Important
- Avoid VS Code Simple Browser; use external browser for HTMX.