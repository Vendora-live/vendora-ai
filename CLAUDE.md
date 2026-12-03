# vendora-ai — Guide

Python 3.11 FastAPI service: natural language → PostgreSQL SELECT → analysis + Chart.js config. LangGraph multi-agent pipeline, OpenAI GPT-4o.
Workspace rules: `../CLAUDE.md`. Full description: `README.md`.

## Pipeline (`graph.py`, `agents/`)
guardrails_agent (intent: sql_query / greeting / off_topic / unsafe) → sql_agent → db_executor (→ error_agent retry on SQL error) → analysis_agent → visualization_agent.

## Runtime
- Internal URL from the backend: `http://ai-agent:8000/chat` (`AI_AGENT_URL`); `/health` for the Docker healthcheck.
- Entry points: `api.py` (FastAPI), `main.py`; state in `state.py`; tools in `tools/`; guardrails config in `guardrails_config/`.
- Tests: `tests/test_security_attacks.py` (prompt-injection / SQL attack cases) — run with `pytest`.

## Rules
- The agent must only run read-only SELECTs; any change to guardrails or the SQL executor needs a security test first.
- Never log or echo DB credentials or the OpenAI key.
