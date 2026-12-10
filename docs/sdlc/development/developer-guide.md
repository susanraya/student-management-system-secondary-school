# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `cf0b582` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
This repository contains a generated student management system for a secondary school, delivered as two separate applications that share one repo. The `frontend/` is a Vite + React 19 single-page app whose screens were already reviewed and approved; it currently runs entirely on seeded sample data rather than live API calls. The `backend/` is a FastAPI 0.115 service generated from an (as-yet unapproved) architecture, so it only exposes a health check and a basic auth flow (login/me) today, with every other endpoint returning a typed 'not implemented' stub. The backend uses SQLAlchemy models, Pydantic (camelCase) schemas, and Alembic migrations against SQLite by default or PostgreSQL in other environments, run through Docker via the provided Dockerfile and docker-compose.yml.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js (for npm/Vite/React 19 tooling in frontend/package.json)
- Python 3.12 (matches backend/Dockerfile base image)
- pip
- Docker and Docker Compose (optional, for docker-compose.yml's Postgres/Redis services)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. Clone the repository and copy .env.example to .env, filling in any values it defines.
2. cd backend && pip install -r requirements.txt
3. Run the backend: uvicorn app.main:app --reload (starts on SQLite by default; it runs Alembic migrations automatically on startup via the app's lifespan hook).
4. In a separate terminal: cd frontend && npm install
5. Run the frontend: npm run dev (Vite dev server, defaults to talking to http://localhost:8000 per frontend/src/lib/api.ts unless VITE_API_BASE_URL is set).
6. Optional: docker compose up to start the PostgreSQL 16 and Redis containers defined in docker-compose.yml if you want the backend pointed at Postgres via DATABASE_URL instead of SQLite.
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| backend dev server | `cd backend && uvicorn app.main:app --reload` | Runs the FastAPI app with auto-reload; prepares the database via Alembic and seeds initial users on startup. |
| frontend dev server | `cd frontend && npm run dev` | Starts the Vite dev server for the React SPA. |
| frontend build | `cd frontend && npm run build` | Bundles the app with Vite (does not typecheck). |
| frontend preview | `cd frontend && npm run preview` | Serves the production build locally. |
| generate API client | `cd frontend && npm run gen:api` | Exports the backend's OpenAPI schema and regenerates frontend/src/api/schema.ts via openapi-typescript. |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `backend` | FastAPI service: models, schemas, routers, auth, database setup, Alembic migrations, and tests. |
| `backend/app` | Application code — main.py entrypoint, models.py, schemas.py, auth.py, database.py, services.py, seed.py, and routers/. |
| `backend/alembic` | Alembic migration environment and versioned migration scripts (alembic/versions/). |
| `backend/scripts` | Utility scripts: export_openapi.py (generates OpenAPI JSON) and smoke.py. |
| `backend/tests` | Pytest suite split into unit/ and integration/ (e.g. test_auth.py, test_health.py). |
| `frontend` | Vite + React 19 single-page app with the approved UI screens, running on seeded sample data. |
| `frontend/src` | App source: api client (src/api), reusable blocks (src/blocks), shared lib (src/lib), and entry point main.tsx. |
| `frontend/e2e` | Playwright end-to-end specs and support helpers. |
| `.devcontainer` | Dev container configuration for a consistent local environment. |
| `.quorq` | Platform metadata (handoff.json) used by the Quorq AI SDLC platform. |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend schemas inherit from a shared ApiModel (app/api_model.py) so JSON fields are camelCase while Python code stays snake_case.
- One FastAPI router per architecture component that owns endpoints (backend/app/routers/), included into main.py.
- Unimplemented endpoints return a typed StubResponse ('not_implemented') rather than erroring, keeping the service and its OpenAPI doc complete before handlers exist.
- Database schema changes go through Alembic migrations (alembic/versions/), never SQLAlchemy's create_all.
- Backend code is linted/formatted with ruff (ruff.toml); frontend code with ESLint (eslint.config.js) and Prettier (.prettierrc).
- Frontend component tests sit beside the components they test and run under Vitest with jsdom; Playwright e2e specs live under frontend/e2e/.
- Test runs write JUnit XML to a fixed reports/junit/ path for both backend (pytest.ini) and frontend (vitest/playwright configs), read by the platform's dashboard.
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| backend tests | `cd backend && pytest` | Runs the pytest suite (tests/unit, tests/integration); PostgreSQL may be required per TESTING.md. |
| backend lint | `cd backend && ruff check .` | Lints backend Python code. |
| backend format check | `cd backend && ruff format .` | Formats backend Python code. |
| frontend unit tests | `cd frontend && npm test` | Runs Vitest component tests with coverage reporting. |
| frontend lint | `cd frontend && npm run lint` | Runs ESLint over the frontend app; used as a gate during development. |
| frontend e2e tests | `cd frontend && npm run test:e2e` | Runs Playwright acceptance tests; boots the backend (SQLite) and a production preview build unless E2E_BASE_URL is set. |
| install e2e browsers | `cd frontend && npm run test:e2e:install` | Installs the Chromium browser Playwright needs. |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| Backend fails to start with an error about alembic.ini or migrations. | Ensure alembic.ini and the alembic/ directory are present beside backend/app (the Dockerfile copies both); the app refuses to start without them. |
| Frontend calls to the API fail with CORS errors. | Set ALLOWED_ORIGINS on the backend to include the frontend's origin; by default only http://localhost:5173 and http://127.0.0.1:5173 are allowed. |
| Frontend can't reach the backend or hits the wrong URL. | Set VITE_API_BASE_URL (frontend/src/lib/api.ts) to the backend's address; it defaults to http://localhost:8000. |
| `pytest` can't import `app` when run from a different directory. | Run pytest from the backend/ directory so pytest.ini's `pythonpath = .` takes effect. |
| Playwright e2e run fails because Chromium isn't installed. | Run `npm run test:e2e:install` once before `npm run test:e2e`. |
| Backend database tests fail against the default SQLite setup. | Point DATABASE_URL at a PostgreSQL instance (e.g. via docker-compose.yml's db service) as described in TESTING.md. |
<!-- sdlc:auto:end troubleshooting -->
