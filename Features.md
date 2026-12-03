# Features

Status as of Sprint 4. ✅ = merged to `main` and usable end-to-end (API + UI). 🟡 = backend done, not yet merged/no UI yet.

## Core features

### User management

- ✅ Registration, login and session management (JWT) — `auth.js` / `login.component`
- ✅ Job seeker and recruiter profiles — `profile.js` / `profile.component`
- ✅ Resume upload, replace, view and delete — `resumes.js` / `profile.component`

### Job search and applications

- ✅ Job search and filtering by keyword, location and category — `jobs.js` (`GET /jobs`) / `jobs.component`
- ✅ Job posting details view — `GET /jobs/:id` / `job-detail.component`
- ✅ Application submission and confirmation, optionally attaching a resume — `applications.js` (`POST /applications`)
- ✅ Application tracking through all five statuses (Applied, Under Review, Interview, Offered, Rejected) — `my-applications.component`
- ✅ Application history (every status change, oldest first) — `application_status_history` table / `application-history` component
- 🟡 Save/favourite a posting (US-04, #40) — backend (`GET`/`POST`/`DELETE /saved-jobs`) just built; frontend not started

### Recruiter features

- ✅ Creation, editing, closing/reopening, archiving and restoring of job postings — `jobs.js` / `recruiter-postings.component`
- ✅ Application review and filtering (status, date range) — `GET /jobs/:id/applications` / `posting-applicants.component`
- ✅ Candidate status management — `PATCH /applications/:id`

## Notifications and analytics

- ✅ In-app notifications and deadline reminders — `notify.js`, `deadline-reminders.js` / `notifications.component`
- ✅ Analytics dashboard: totals, status breakdown, response rate, per-week submissions, open/closed postings — `application-stats.js` (`GET /applications/stats`) / `analytics.component` (chart.js)

## AI features (US-10, US-11)

### US-10 — AI-assisted resume feedback ✅

- **Problem / need:** job seekers don't know if their resume is effective before applying.
- **Access:** from the profile page, a job seeker requests feedback on an uploaded resume.
- **How it works:** `extract-text.js` pulls text from the PDF/DOC/DOCX (with a column-aware PDF path for two-column layouts), `prompt.js` builds a prompt that redacts PII before it reaches the model, and the reply is validated against a strict JSON schema (`feedback-schema.js`) before being shown or stored.
- **Validation / quality:** evaluated by hand against a fixture set (see [docs/ai/us10-resume-feedback.md](https://github.com/bryceorchard/SOEN-341-agile-project-group-back-row/blob/main/docs/ai/us10-resume-feedback.md)); grounding checks (`checks.js`) catch hallucinated quotes or leaked contact info; a deterministic rule (`injection.js`) catches prompt-injection attempts in the resume text even if the model misses them.
- **Limitations / failure handling:** 422 for unreadable/non-resume files, 429 for rate limiting (5/min/user), 502 for a reply that fails validation, 503 if the provider is unavailable — the job seeker always gets a clear message, never a raw error.

### US-11 — AI job-matching suggestions 🟡 (#54)

- **Problem / need:** recommend relevant open postings based on a job seeker's resume and profile instead of making them search manually.
- **Status:** backend complete and tested (`job-match-prompt.js`, `job-match-schema.js`, `job-match-provider.js`, `POST`/`GET /resumes/:id/job-matches`) in PR #245, reusing US-10's provider/HTTP plumbing; **not yet merged to `main` and no frontend yet**. See [docs/ai/us11-job-matching.md](https://github.com/bryceorchard/SOEN-341-agile-project-group-back-row/blob/main/docs/ai/us11-job-matching.md) for the design.
- **How it works (once merged):** a single model call scores every open posting against the resume/profile; a returned `jobId` outside the postings actually offered is treated as a hard validation failure, never shown.
- **Known open item:** the Sprint 4 handout requires two AI features and names job-matching explicitly, but the team separately recorded the TA verbally saying the second AI slot could be covered by the non-AI unique feature (Blind Resume Mode) instead — flagged for the team/TA to confirm before the evaluation.

## Bonus feature

### US-23 — Blind Resume Mode ✅

- **Value:** lets a recruiter hide applicant identity (name, email, phone, resume filename, and optionally location/school/year in Strict mode) until a candidate reaches the Interview stage, reducing unconscious bias in the initial screen.
- **Rationale:** chosen and approved by the TA as the team's unique non-AI feature (#200); per-posting toggle with Standard/Strict presets (`blind-mode.js`), applied consistently across the applicants list, candidate review panel, resume download and recruiter notifications.
