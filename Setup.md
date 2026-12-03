# Setup

## Prerequisites

- **git**
- **Node.js 24** for both the backend and the frontend (`.nvmrc` at the repo root; CI uses the same file). The backend accepts `>=22 <25` and Angular 22 needs `^22.22.3`, `^24.15` or `>=26`, so 24 satisfies both.
- A Node version manager (**nvm** recommended). Running `nvm use` in either folder picks up the root `.nvmrc`.

## Backend

```
cd backend
nvm install         # installs the version in .nvmrc (Windows: nvm install 24)
nvm use             # Windows: nvm use 24
npm install
npm run db:migrate  # create tables
npm run db:seed     # demo users (password: Password123!), ~15 jobs, demo applications
npm test            # run the test suite
npm run lint        # ESLint (CI runs this too)
npm start           # http://localhost:3000
```

## Frontend

In a second terminal:

```
cd frontend
npm install
npm start           # http://localhost:4200
```

## Configuration

The backend reads these environment variables (all optional in development — see `backend/.env.example`):

- `PORT` — API port (default `3000`)
- `CORS_ORIGIN` — allowed frontend origin (default `http://localhost:4200`)
- `JWT_SECRET` — token signing secret (**must** be set in production)
- `DB_PATH` — SQLite file location (default `backend/data/careerconnect.db`)
- `UPLOAD_DIR` — resume upload directory (default `backend/uploads/`)
- `DEADLINE_REMINDER_DAYS` — days before a posting's deadline that reminders start (default `3`)
- `AI_API_KEY` — key for the AI provider (resume feedback / job matching). Without it, set `AI_PROVIDER=mock` to get deterministic fixed replies instead of calling out — this is what CI and the test suite use, and what a teammate without a key should use locally (`AI_PROVIDER=mock npm run dev`).
- `AI_MODEL` / `AI_BASE_URL` — override the AI model/endpoint (default is Groq's OpenAI-compatible API).

See [`backend/README.md`](https://github.com/bryceorchard/SOEN-341-agile-project-group-back-row/blob/main/backend/README.md) for the full API reference and [the Architecture page](Architecture) for the data model.

## Running the quality checks locally

```
cd backend && npm run lint && npm run test:coverage
cd frontend && npm run lint && npm test
```

These are the same checks CI runs (`.github/workflows/ci.yml`), plus a SonarQube Cloud scan that only runs in CI.
