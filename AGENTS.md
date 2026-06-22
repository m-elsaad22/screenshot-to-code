# Project Agent Instructions

Python environment:

- Always use the backend Poetry virtualenv (`backend-py3.10`) for Python commands.
- Preferred invocation: `cd backend && poetry run <command>`.
- If you need to activate directly, use Poetry to discover it in the current environment:
  - `cd backend && poetry env activate` (then run the `source .../bin/activate` command it prints)

Testing policy:

- Always run backend tests after every code change: `cd backend && poetry run pytest`.
- Always run type checking after every code change: `cd backend && poetry run pyright`.
- Type checking policy: no new warnings in changed files (`pyright`).

## Frontend

- Frontend: `cd frontend && pnpm lint`

If changes touch both, run both sets.

## Prompt formatting

- Prefer triple-quoted strings (`"""..."""`) for multi-line prompt text.
- For interpolated multi-line prompts, prefer a single triple-quoted f-string over concatenated string fragments.

# Hosted

The hosted version is on the `hosted` branch. The `hosted` branch connects to a saas backend, which is a seperate codebase at ../screenshot-to-code-saas

## Cursor Cloud specific instructions

Two services make up the product (no database): a FastAPI backend and a React/Vite frontend that talk over WebSocket.

- Backend (dev): `cd backend && poetry run uvicorn main:app --reload --port 7001`. Serves HTTP + WebSocket on `7001`.
- Frontend (dev): `cd frontend && pnpm dev`. Vite serves the UI on `5173` (open http://localhost:5173). The frontend uses `pnpm` (the `frontend/pnpm-lock.yaml` lockfile is authoritative) even though the README mentions `yarn`.
- Lint/test/typecheck commands are already documented above; frontend unit tests are `cd frontend && pnpm test` (Jest).

Non-obvious caveats:
- The backend venv resolves to Python 3.12 (`pyproject.toml` allows `^3.10`), so its name is `backend-...-py3.12`, not the `backend-py3.10` referenced above. This is expected.
- Code generation requires at least one LLM provider key (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, or `GEMINI_API_KEY`) in `backend/.env` or entered via the in-app Settings dialog. Without any key the app loads and the UI is fully interactive, but generation cannot run. `REPLICATE_API_KEY` (image tools) must be set in `backend/.env`.
- Screenshot-preview (headless Chromium) availability is detected once at backend startup. If you install/update Chromium (`poetry run playwright install chromium`), you must restart the backend for the Settings dialog to show it as "Available".
- `pnpm install` reports "Ignored build scripts" for `esbuild`/`puppeteer`; this is harmless — the Vite dev server and build work fine.
- `pnpm lint` currently reports pre-existing errors on `main` (e.g. `@typescript-eslint/no-explicit-any`, react-hooks); these are not introduced by environment setup.
