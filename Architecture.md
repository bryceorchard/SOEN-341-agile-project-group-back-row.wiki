# Architecture

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Angular 22, TypeScript |
| Backend | Express 5 (Node.js) |
| Database | SQLite via `better-sqlite3` |
| Auth | JSON Web Tokens + bcrypt password hashing |
| AI provider | Groq's OpenAI-compatible endpoint (configurable `AI_BASE_URL`/`AI_MODEL`), with a deterministic mock mode (`AI_PROVIDER=mock`) so CI and local dev never need a real key |
| CI/CD | GitHub Actions (build, test, lint, SonarCloud static analysis) |

## System design

A single-page Angular app calls a stateless Express REST API over JSON. The API authenticates every protected route with a JWT bearer token (`src/middleware.js`) and talks to one SQLite database file through `better-sqlite3` (synchronous, in-process, no separate DB server). There is no server-side session state: all state lives in the database or in the client's stored token.

```
Angular SPA (frontend/)
   |  fetch + Authorization: Bearer <JWT>
   v
Express API (backend/src)
   |  one route file per resource (auth, profile, resumes, jobs,
   |  applications, notifications, saved-jobs, resume-feedback, job-matches)
   v
SQLite (backend/data/careerconnect.db via better-sqlite3)
```

Backend layout (`backend/src/`):

- `routes/` — one file per resource; each exports a function that takes the `db` handle (and, for the AI routes, injectable dependencies for testing) and returns an Express router.
- `ai/` — the two AI features, each split into the same four pieces: a prompt builder, a response JSON-schema + validator, a provider module (real HTTP call + mock), and a shared rate limiter. Resume feedback (US-10) and job matching (US-11) each have their own prompt/schema/provider files but reuse the same HTTP/env plumbing in `provider.js` and the same resume-text preparation in `prompt.js`.
- `middleware.js` — JWT auth and role checks (`requireAuth`, `requireRole`).
- `blind-mode.js` — Blind Resume Mode (US-23) masking/redaction rules, used by `jobs.js` and `resumes.js`.
- `notify.js` / `deadline-reminders.js` — the one code path every notification trigger goes through.
- `application-stats.js` — analytics aggregation for the Analytics dashboard (US-21).

## Data model

See [the ERD](https://github.com/bryceorchard/SOEN-341-agile-project-group-back-row/blob/main/docs/ERD.md) for the diagram. Tables (`backend/db/schema.sql`): `users`, `profiles`, `resumes`, `resume_feedback`, `job_matches`, `jobs`, `saved_jobs`, `applications`, `application_status_history`, `notifications`. Schema changes to an existing table ship as a guarded `ALTER TABLE` in `backend/db/migrate.js` so an existing local database upgrades in place.

## Quality pipeline

GitHub Actions (`.github/workflows/ci.yml`) runs on every push/PR to `main`: a backend job (`npm ci`, `npm test` with coverage, ESLint), a frontend job (same, Angular/Karma), and a `sonar` job that uploads both coverage reports to SonarQube Cloud, which enforces a quality gate (coverage, duplication and security rating on new code) directly on the PR. Findings are tracked by rule in [`docs/quality/static-analysis.md`](https://github.com/bryceorchard/SOEN-341-agile-project-group-back-row/blob/main/docs/quality/static-analysis.md).
