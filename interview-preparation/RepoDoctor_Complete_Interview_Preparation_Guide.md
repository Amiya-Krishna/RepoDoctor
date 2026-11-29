# RepoDoctor — Complete Technical Interview Preparation Guide

**Prepared for:** B.Tech Computer Science Engineering (Internship & Placement Interviews)  
**Project Repository:** https://github.com/Amiya-Krishna/RepoDoctor  
**Source of Truth:** Audited directly from the local `F:\RepoDoctor` codebase (source files, Prisma schema and migrations, Docker files, tests, and CI/CD workflows). Where `README.md` or older architecture sections disagree with the actual source code, this guide states what the code actually executes.

---

## How to Use This Guide

1. **Practice Chapter 12 out loud** until the 30-second, 1-minute, 2-minute, and 5-minute explanations flow naturally in your own words.
2. **Redraw the 7 diagrams in Chapter 3 on paper** without looking—especially the High-Level Architecture, Repair & Verification Sequence, and Database ER Diagram.
3. **Lead with the Short Answer** (20–30 seconds) on every interview question, then expand into the **Detailed Explanation**, **Simple Example**, and **RepoDoctor Implementation** only when the interviewer probes deeper.
4. **Never bluff or invent features.** Use Chapter 14 to defend limitations honestly as deliberate engineering trade-offs. Where the codebase does not confirm a behavior, this guide explicitly states: _"Not confirmed in the current codebase."_

### Standard Answer Structure Used Across Core Questions

- **Question:** The exact interview question.
- **Short Answer:** A crisp 20–30 second spoken answer.
- **Detailed Explanation:** Step-by-step technical breakdown in simple English.
- **Simple Example:** An intuitive real-world or code-level analogy.
- **RepoDoctor Implementation:** How the actual local repository implements this.
- **Code Reference:** Exact file paths, functions, classes, and API endpoints.
- **Possible Follow-up Questions:** Likely cross-questions interviewers ask next.
- **Common Mistake:** Pitfalls candidates frequently make.

---

## Table of Contents

1. [Chapter 1: Complete Project Repository Audit & Implementation Inventory](#chapter-1-complete-project-repository-audit--implementation-inventory)
   - [1.1 Verified Summary of What RepoDoctor Actually Does](#11-verified-summary-of-what-repodoctor-actually-does)
   - [1.2 Documentation Drift: README / Older Docs vs. Actual Source Code](#12-documentation-drift-readme--older-docs-vs-actual-source-code)
   - [1.3 Complete Repository Folder Map](#13-complete-repository-folder-map)
   - [1.4 Deep Module-by-Module Audit (7-Point Analysis)](#14-deep-module-by-module-audit-7-point-analysis)
   - [1.5 Implementation Inventory (Implemented vs. Partial vs. Unimplemented vs. Debt)](#15-implementation-inventory-implemented-vs-partial-vs-unimplemented-vs-debt)
2. [Chapter 2: Complete Technology Stack Deep Dive](#chapter-2-complete-technology-stack-deep-dive)
   - [2.1 Verified Stack Versions from Manifests](#21-verified-stack-versions-from-manifests)
   - [2.2 Deep Dive into All 18 Technologies (11-Point Analysis Each)](#22-deep-dive-into-all-18-technologies-11-point-analysis-each)
   - [2.3 Key Technology Comparisons for Interviews](#23-key-technology-comparisons-for-interviews)
3. [Chapter 3: Project Architecture & End-to-End Workflow](#chapter-3-project-architecture--end-to-end-workflow)
   - [3.1 Whiteboard Explanation (Spoken Guide)](#31-whiteboard-explanation-spoken-guide)
   - [3.2 High-Level Architecture Diagram](#32-high-level-architecture-diagram)
   - [3.3 Backend Request Lifecycle Diagram](#33-backend-request-lifecycle-diagram)
   - [3.4 Repository Analysis Workflow Diagram](#34-repository-analysis-workflow-diagram)
   - [3.5 Repair, Verification, Approval & Publication Sequence Diagram](#35-repair-verification-approval--publication-sequence-diagram)
   - [3.6 Authentication & GitHub OAuth Workflow Diagram](#36-authentication--github-oauth-workflow-diagram)
   - [3.7 Database Relationship Diagram (21 Models)](#37-database-relationship-diagram-21-models)
   - [3.8 Worker & Queue Architecture Diagram](#38-worker-and-queue-architecture-diagram)
   - [3.9 Step-by-Step Verification of All 19 End-to-End Flow Steps](#39-step-by-step-verification-of-all-19-end-to-end-flow-steps)
4. [Chapter 4: Backend Engineering Interview Questions](#chapter-4-backend-engineering-interview-questions)
5. [Chapter 5: AI Engineering & Code Analysis](#chapter-5-ai-engineering--code-analysis)
6. [Chapter 6: Docker, Sandboxing & Repair Engineering](#chapter-6-docker-sandboxing--repair-engineering)
7. [Chapter 7: Database & System Design](#chapter-7-database--system-design)
8. [Chapter 8: Security Interview Preparation](#chapter-8-security-interview-preparation)
   - [8.1 19-Topic Security Matrix (6-Part Breakdown)](#81-19-topic-security-matrix-6-part-breakdown)
   - [8.2 Deep Security Interview Questions](#82-deep-security-interview-questions)
9. [Chapter 9: Frontend Engineering Interview Questions](#chapter-9-frontend-engineering-interview-questions)
10. [Chapter 10: Testing & Deployment](#chapter-10-testing--deployment)
11. [Chapter 11: Complete Interview Question Bank (Levels 1 to 5)](#chapter-11-complete-interview-question-bank-levels-1-to-5)
    - [Level 1 — Fundamentals](#level-1--fundamentals)
    - [Level 2 — Implementation](#level-2--implementation)
    - [Level 3 — Intermediate Engineering](#level-3--intermediate-engineering)
    - [Level 4 — Advanced Engineering](#level-4--advanced-engineering)
    - [Level 5 — Interview Cross-Questioning](#level-5--interview-cross-questioning)
12. [Chapter 12: Project Explanations for Interviews (Spoken Scripts)](#chapter-12-project-explanations-for-interviews-spoken-scripts)
13. [Chapter 13: Answer Writing Rules & Verification Discipline](#chapter-13-answer-writing-rules--verification-discipline)
14. [Chapter 14: Project Limitations & Honest Defense](#chapter-14-project-limitations--honest-defense)
15. [Chapter 15: Glossary, Revision Checklist & Inspected File Index](#chapter-15-glossary-revision-checklist--inspected-file-index)

---

## Chapter 1: Complete Project Repository Audit & Implementation Inventory

### 1.1 Verified Summary of What RepoDoctor Actually Does

RepoDoctor AI is a full-stack web application and asynchronous worker platform for **JavaScript and TypeScript** repositories that performs privacy-gated AI analysis and sandbox-verified repair proposals:

1. **Account Auth:** Users register and log in using email and bcrypt-hashed passwords, receiving a stateless JWT (`server/src/controllers/auth.controller.ts`, `server/src/services/auth.service.ts`).
2. **GitHub OAuth:** Authenticated users link GitHub via OAuth 2.0 protected by a signed 10-minute state JWT bound to an `HttpOnly` cookie, choosing either `public_repo` or `repo` scope (`server/src/controllers/github.controller.ts`, `server/src/services/github.service.ts`). Tokens are encrypted at rest with AES-256-GCM (`server/src/security/token-encryption.ts`).
3. **Privacy-First Egress Gate:** By default (`PrivacySettings.dataMode = "NONE"`), **zero repository code leaves the server**. The user must explicitly opt into `"CLOUD"` (OpenRouter -> Groq -> Gemini) or `"LOCAL"` (self-hosted OpenAI-compatible server) and record versioned consent (`server/src/privacy/privacy.policy.ts`, `server/src/privacy/privacy.service.ts`).
4. **Asynchronous Repository Analysis:** On manual trigger (`POST /api/repositories/ingest`), signed GitHub webhook (`POST /api/github/webhook`), or hourly scheduler (`server/src/workers/maintenance.scheduler.ts`), BullMQ enqueues a job on `repository-scan`. The scan worker performs a shallow (`--depth 1`) clone into a temporary directory, captures a structural snapshot (`server/src/analyzers/repository.analyzer.ts`), builds up to 30 JS/TS/JSON source files ≤ 50 KB (`server/src/context/context.builder.ts`), optionally indexes/retrieves lexical hashed vectors (`server/src/services/repository-memory.service.ts`), runs three structured AI agents (Bug Detection, Security + 6 deterministic regex rules, Test Generation) through `GuardedAIProvider`, calculates deterministic risk scores (`server/src/risk/risk.calculator.ts`), saves all findings and tests, and deletes the temporary clone.
5. **Bounded Autonomous Repair & Docker Sandbox:** When a user requests repair (`POST /api/repairs`) with an allow-listed test command (`server/src/security/test-command-policy.ts`), the `autonomous-repair` queue executes `runAutonomousRepair` on a worker host with Docker (`server/src/workers/repair.worker.ts`). It tries up to **3 attempts** (`DEFAULT_RETRY_POLICY.maxAttempts = 3`), each in a fresh `git clone --no-local` workspace. Each attempt generates a structured fix, enforces `validatePatchPolicy` and symlink checks (`server/src/repair/patch-policy.ts`, `server/src/repair/repair.patch.ts`), installs dependencies in a locked-down install container with `--ignore-scripts` and registry-only `install-policy.ts` into named Docker volumes, runs the test command inside a network-less (`--network none`), capability-dropped (`--cap-drop ALL`), non-root, read-only rootfs Docker container (`server/src/execution/docker.args.ts`), and passes the evidence to `VerificationAgent` + the deterministic `enforceExecutionEvidence` gate (`server/src/services/verification-gate.ts`).
6. **Human-in-the-Loop Approval & Crash-Recoverable Publication:** A verified fix **does not open a Pull Request automatically**. It stops at `RepairJob.status = "AWAITING_APPROVAL"` and records a canonical `patchHash`, `baseCommitSha`, and `preImageHashes` (`server/src/services/autonomous-repair.service.ts`, `server/src/repair/patch-hash.ts`). Only after the repository owner submits `POST /api/repairs/:repairJobId/approve` with the matching `patchHash` does the `repair-publish` queue re-clone the repo, verify unchanged pre-images, re-apply the patch, re-run the full sandboxed test suite, push a deterministic branch (`repodoctor/fix-<hash12>`), open an unmerged PR, and mark the job `COMPLETED` (`server/src/repair/publication.ts`, `server/src/services/publish-approved.service.ts`). **RepoDoctor never merges pull requests.**

---

### 1.2 Documentation Drift: README / Older Docs vs. Actual Source Code

Interviewers often read `README.md` or `docs/ARCHITECTURE.md` and compare them against the code. Knowing where older documentation lags behind the hardened codebase demonstrates genuine ownership:

| Older Claim in `README.md` / `docs/ARCHITECTURE.md` / `server/README.md` / `client/README.md`                                                  | What the Actual Local Codebase Implements Now                                                                                                                                                                                                                                                         | Verified Code Reference                                                                                                                |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `README.md` §Implementation Status: GitHub OAuth _"token stored unencrypted"_ & `ARCHITECTURE.md` §7.2 _"githubAccessToken is plain text"_     | AES-256-GCM encryption (`v1:<keyId>:<iv>:<tag>:<ct>`) is **mandatory** by default (`protectToken` throws without key unless `ALLOW_PLAINTEXT_TOKENS=true` outside production). Production refuses startup if any plaintext/unreadable token exists.                                                   | `server/src/security/token-encryption.ts`, `server/src/security/token-migration.ts`, `server/src/server.ts`                            |
| `README.md` §Implementation Status & `ARCHITECTURE.md` §9: Verification _"exit code not independently enforced"_                               | `enforceExecutionEvidence` deterministically downgrades `VERIFIED` to `FAILED` or `INCONCLUSIVE` unless `testResult.success === true && testResult.exitCode === 0 && !testResult.timedOut`.                                                                                                           | `server/src/services/verification-gate.ts`, `server/src/services/verification.service.ts`                                              |
| `README.md` §Connecting GitHub: scopes are `repo read:user user:email`                                                                         | Code requests `public_repo` by default or `repo` when `?access=private`. Comment explicitly states `read:user` and `user:email` are NOT requested.                                                                                                                                                    | `server/src/services/github.service.ts` (`scopeFor`)                                                                                   |
| `README.md` §Database initialisation & `server/README.md`: _"16 migrations"_                                                                   | There are **19** migration folders in `server/prisma/migrations/` (ending with `20261102000000_pull_request_duplicate_archive`). `SHIPPED_MIGRATIONS.sha256` pins the first 17.                                                                                                                       | `server/prisma/migrations/`, `server/prisma/SHIPPED_MIGRATIONS.sha256`                                                                 |
| `README.md` §Workers under Compose: _"The repair-worker container has no docker CLI..."_                                                       | `repair-worker` was deliberately **removed** from `docker-compose.yml`; header comments explain it belongs on a dedicated sandbox host with a local Docker daemon.                                                                                                                                    | `docker-compose.yml` (lines 17–23)                                                                                                     |
| `README.md` §Run on port 8080: Redis _"no host ports"_                                                                                         | `docker-compose.yml` binds Redis to `"127.0.0.1:6379:6379"` on localhost.                                                                                                                                                                                                                             | `docker-compose.yml` (lines 84–85)                                                                                                     |
| `ARCHITECTURE.md` §2 & §7.2: _"Generated tests are not persisted"_ / _"SecurityAuditEvent (never written)"_ / _"not present: CI/CD workflows"_ | `analysis.pipeline.ts` calls `saveGeneratedTests` and `RepositoryAnalysis.tsx` renders them. `recordAudit` writes to `SecurityAuditEvent` (protected by a PostgreSQL append-only trigger). `.github/workflows/ci.yml` and `deploy.yml` exist and are tested by `workflows.test.ts`.                   | `server/src/pipeline/analysis.pipeline.ts`, `server/src/audit/audit.service.ts`, `.github/workflows/*.yml`                             |
| `ARCHITECTURE.md` §7.1 & §9: `onVerified` immediately opens PR; _"security modules not connected"_                                             | `autonomous-repair.service.ts` passes `undefined` for `onVerified`, stopping at `AWAITING_APPROVAL`. Publication runs later via `repair-publish` queue + `publish-approved.service.ts`. `validateTestCommand`, `GuardedAIProvider`, `wrapUntrustedContext`, and `recordAudit` are all actively wired. | `server/src/services/autonomous-repair.service.ts`, `server/src/controllers/repair.controller.ts`, `server/src/ai/guarded.provider.ts` |
| `client/README.md`: _"There are no unit tests for the client."_                                                                                | Vitest + React Testing Library component tests exist and run in CI (`Privacy.test.tsx`, `RepairReport.test.tsx`).                                                                                                                                                                                     | `client/src/__tests__/Privacy.test.tsx`, `client/src/__tests__/RepairReport.test.tsx`                                                  |
| `docs/OPERATIONS_SECURITY.md` §4: _"no log-redaction layer exists"_                                                                            | `logging/logger.ts` implements `log()` which runs `redactSecrets()` over both `message` and `fields` and truncates them.                                                                                                                                                                              | `server/src/logging/logger.ts`                                                                                                         |

---

### 1.3 Complete Repository Folder Map

```text
RepoDoctor/
├── .github/
│   ├── dependabot.yml                 # Automated dependency/action SHA PRs (server, client, actions, docker)
│   └── workflows/
│       ├── ci.yml                     # PR/main CI: typecheck, unit, real PG+Redis+Docker integration, migration diff, client, audit, Trivy
│       └── deploy.yml                 # Manual SemVer image release to ghcr.io after tests + Trivy scans
├── client/                            # React 19 + TypeScript + Vite SPA
│   ├── e2e/                           # Playwright specs (auth.spec.ts, privacy-flow.spec.ts)
│   ├── src/
│   │   ├── __tests__/                 # Vitest + RTL component tests (Privacy.test.tsx, RepairReport.test.tsx)
│   │   ├── components/                # AuthForm.tsx, AuditHistory.tsx, Spinner.tsx
│   │   ├── lib/                       # api.ts (Axios instance + 401 interceptor), auth.ts
│   │   ├── pages/                     # Repositories, RepositoryAnalysis, AnalysisHistory, RepairReport, PrivacySettings, Activity
│   │   ├── services/                  # repository.service.ts
│   │   ├── types/                     # repository.ts
│   │   ├── App.tsx, main.tsx          # View switcher, session boot check, GitHub OAuth trigger
│   ├── Dockerfile, nginx.conf         # Unprivileged nginx on 8080 proxying /api/ and /socket.io/ to server:4000
│   └── vite.config.ts, vitest.config.ts, playwright.config.ts
├── docs/                              # Architecture, Operations/Security, Deployment, Migrations, Actions Pins, Manual Testing
├── scripts/                           # start-local.ps1, stop-local.ps1 (Windows local orchestration)
├── server/                            # Express 5 + TypeScript (NodeNext ESM) API and Workers
│   ├── benchmarks/seeded-repo/        # 5-case seeded defect benchmark fixture + ground-truth.json
│   ├── prisma/
│   │   ├── migrations/                # 19 chronological SQL migrations
│   │   ├── SHIPPED_MIGRATIONS.sha256  # Byte-level immutability manifest for 17 shipped migrations
│   │   └── schema.prisma              # 21 models, 1 enum (AnalysisStatus)
│   ├── scripts/                       # db-preflight.sql, pre-migrate-archive-duplicate-pull-requests.sql, check-db/redis, checksum check
│   └── src/
│       ├── agents/                    # bug-detection, security, test-generation, fix, verification (+ .schema.ts & .types.ts)
│       ├── ai/                        # ai.config, provider interface, OpenRouter, Groq, Gemini, Local, GuardedAIProvider, Manager, Factory
│       ├── analyzers/                 # repository.analyzer.ts (package.json, framework, test runner, linter, counts)
│       ├── audit/                     # audit.service.ts (metadata-only, stripForbidden + redactSecrets, failClosed support)
│       ├── benchmark/                 # benchmark-evaluator.ts, run-benchmark.ts
│       ├── config/                    # prisma.ts (native or pg adapter), startup-checks.ts, env-number.ts
│       ├── context/                   # context.builder.ts, context.filters.ts, context.formatter.ts, context.types.ts
│       ├── controllers/               # auth, github, github-webhook, repository, ingestion, analysis, repair, privacy
│       ├── execution/                 # docker.runner.ts, docker.args.ts, docker.dependencies.ts, install-policy.ts, safe-path.ts, sandbox-config.ts
│       ├── github/                    # github.client.ts, github.pr.service.ts, git-env.ts, webhook-{signature,replay,store,dispatcher,recovery}.ts
│       ├── logging/                   # logger.ts (structured JSON logs + requestLogger + securityHeaders)
│       ├── middleware/                # auth.middleware.ts (protect), rate-limit.middleware.ts
│       ├── pipeline/                  # analysis.pipeline.ts (+ errors/types)
│       ├── privacy/                   # privacy.policy.ts, privacy.service.ts
│       ├── prompts/                   # 5 system prompt templates
│       ├── queue/                     # scan.queue.ts, repair.queue.ts (autonomous-repair + repair-publish)
│       ├── rag/                       # chunker.ts, lexical-embedding.ts (384-d FNV-1a hashed vector + cosine)
│       ├── realtime/                  # socket.ts (Socket.IO server + BullMQ QueueEvents bridge)
│       ├── repair/                    # repair.workspace.ts, repair.patch.ts, patch-policy.ts, patch-hash.ts, repair-guard.ts, publication.ts, retry/
│       ├── risk/                      # risk.rules.ts, risk.calculator.ts, risk.engine.ts
│       ├── routes/                    # auth, github, repository, repair, privacy
│       ├── security/                  # token-encryption.ts, token-migration.ts, secret-redactor.ts, test-command-policy.ts, untrusted-context.ts, static-security-scanner.ts, safe-error.ts
│       ├── services/                  # 34 orchestration and persistence services
│       ├── tests/                     # 20 node:test files (unit + real PG/Redis/Docker integration tests)
│       ├── workers/                   # scan.worker.ts, repair.worker.ts, maintenance.scheduler.ts
│       ├── app.ts, server.ts, health.ts
├── bug-test-repo/, security-test-repo/, test-generation-repo/   # Small local fixture repositories
└── docker-compose.yml                 # Public zone stack (client, server, scan-worker, migrate, redis, optional postgres)
```

---

### 1.4 Deep Module-by-Module Audit (7-Point Analysis)

Every important module is audited below across the 7 core engineering questions: (1) problem solved, (2) why it exists, (3) internal mechanism, (4) dependents, (5) implementation files, (6) failure behavior, and (7) limitations.

#### Module 1: Authentication & Session Security

- **Problem solved & Why it exists:** Proves caller identity on every API and WebSocket request without maintaining server-side session tables.
- **How it works internally:** `register` and `login` normalize email (`trim().toLowerCase()`), validate password length (`8–128`), hash/compare with `bcryptjs` cost factor 10, and issue HMAC-signed JWTs carrying `{ userId }` via `jsonwebtoken` (`JWT_EXPIRES_IN`, regex-validated `[1-9]\d{0,5}[smhd]` defaulting to `"1d"`). `protect` extracts `Bearer <token>`, runs `jwt.verify`, and attaches `req.user = { userId }`.
- **Dependencies:** Depends on PostgreSQL (`User` table) and `recordAudit` (`AUTH_LOGIN_FAILED`). Depended on by every protected route and `realtime/socket.ts`.
- **Implementation files:** `server/src/routes/auth.routes.ts`, `server/src/controllers/auth.controller.ts`, `server/src/services/auth.service.ts`, `server/src/middleware/auth.middleware.ts`.
- **When it fails:** Invalid input returns `400`; duplicate email returns `409` (including catching Prisma `P2002` on concurrent races); bad credentials or unknown email both return identical `401` (`"Invalid email or password"`) to prevent email enumeration; expired/invalid JWT returns `401` and triggers `AUTH_EXPIRED_EVENT` on the client.
- **Limitations:** No refresh tokens, no server-side revocation/deny-list (logout only removes the token from browser `localStorage`), no email verification or password reset routes.

#### Module 2: GitHub OAuth & Token Protection

- **Problem solved & Why it exists:** Allows RepoDoctor to clone private/public repos and open PRs on the user's behalf without asking users to paste raw Personal Access Tokens, while preventing stolen DB dumps from exposing plaintext GitHub tokens.
- **How it works internally:** `GET /api/github/connect` signs a 10-minute state JWT `{ userId, purpose: "github_oauth", nonce }` and sets it as an `HttpOnly`, `SameSite=Lax`, path-scoped (`/api/github/callback`) cookie, returning GitHub's authorize URL with scope `public_repo` or `repo`. `githubCallback` verifies cookie == query `state`, verifies the state JWT, exchanges `code` for an access token, calls `protectToken(accessToken)` (AES-256-GCM using a 32-byte key with random 12-byte IV, 16-byte auth tag, and AAD `"repodoctor:github-token:v1:<keyId>"`), and redirects to `FRONTEND_URL`. Key rotation is supported via `GITHUB_TOKEN_ENCRYPTION_OLD_KEYS` and `npm run tokens:migrate`.
- **Dependencies:** Depends on GitHub OAuth endpoints, `JWT_SECRET`, `GITHUB_TOKEN_ENCRYPTION_KEY`, `Prisma.User`, `audit.service.ts`. Depended on by `scan.worker.ts`, `repair.worker.ts`, `publish-approved.service.ts`, `ingestion.controller.ts`, `repair.controller.ts`.
- **Implementation files:** `server/src/controllers/github.controller.ts`, `server/src/services/github.service.ts`, `server/src/security/token-encryption.ts`, `server/src/security/token-migration.ts`, `server/src/scripts-migrate-tokens.ts`.
- **When it fails:** Mismatched/missing OAuth cookie returns `400`; upstream `401` on repo sync clears the stored token so UI prompts reconnect; missing/weak encryption key or leftover plaintext token aborts production startup (`assertSecureConfiguration`, `assertTokenStoreSecure`).
- **Limitations:** One GitHub token per RepoDoctor user; `repo` OAuth scope grants broad access to all user private repos rather than per-repo GitHub App installation tokens; `getGitHubRepositories` fetches only the first page (`per_page: 100`, sorted by `updated`).

#### Module 3: Privacy Policy, Consent & Audit Gate

- **Problem solved & Why it exists:** Prevents accidental exfiltration of proprietary source code or secrets to external LLMs, enforces user consent, and logs security events immutably.
- **How it works internally:** `PrivacySettings` defaults to `dataMode: "NONE"`. `createAIProviderForRepository` runs `evaluateAIEgress` before constructing any provider, checking mode (`CLOUD`/`LOCAL`), `consentedAt`, `consentVersion === CURRENT_CONSENT_VERSION (1)`, and consent age (`<= 365` days). `updatePrivacySettings` persists the setting and audit event in one atomic `prisma.$transaction`. On PostgreSQL, trigger `SecurityAuditEvent_append_only` rejects any `UPDATE` and any `DELETE` on rows newer than 365 days.
- **Dependencies:** Depends on `Prisma.PrivacySettings`, `Prisma.SecurityAuditEvent`, `ai.config.ts`. Depended on by `analysis.pipeline.ts`, `repair.retry.service.ts`, `maintenance.scheduler.ts`.
- **Implementation files:** `server/src/privacy/privacy.policy.ts`, `server/src/privacy/privacy.service.ts`, `server/src/audit/audit.service.ts`, `server/src/controllers/privacy.controller.ts`, `server/prisma/migrations/20261101000000_reliability_hardening/migration.sql`.
- **When it fails:** `evaluateAIEgress` denies with `PrivacyPolicyError` carrying machine-readable `code` and user-facing `recovery` text; `scan.worker.ts` wraps it in BullMQ `UnrecoverableError` so it never retries. If an `AI_EGRESS` or `PR_APPROVED` or `DATA_DELETION_REQUESTED` audit write fails (`failClosed: true`), the operation aborts.
- **Limitations:** Consent is per user, not per repository; regex-based redaction can still miss novel/custom credential formats or multi-line split tokens.

#### Module 4: AI Provider Layer & `GuardedAIProvider`

- **Problem solved & Why it exists:** Abstracts multiple LLM vendors with automatic fallback while guaranteeing that every single outbound prompt (including retries and fallbacks) passes redaction, size limits, consent checks, and auditing.
- **How it works internally:** `createAIProvider` builds leaf providers (`LocalProvider` in `LOCAL` mode; `OpenRouterProvider -> GroqProvider -> GeminiProvider` in `CLOUD` mode, only for configured keys) and wraps **each leaf** in `GuardedAIProvider`. `GuardedAIProvider.prepare` appends `UNTRUSTED_DATA_PREAMBLE`, redacts both prompts via `redactSecretsDetailed`, re-scans with `scanForSecrets` (failing closed with `SECRET_REMAINS`), caps at `600_000` chars (`PROMPT_TOO_LARGE`), re-checks live consent, logs `AI_EGRESS` SHA-256 metadata (`failClosed: true`), and launches an `AbortController` watchdog re-checking consent every `2000ms` while the call is in flight (plus one final check before returning). `AIProviderManager` estimates tokens (`chars / 4`), skips providers whose `maxInputTokens` (e.g., Groq's `6500`) is exceeded, retries transient errors (`429/5xx/ECONNRESET/ETIMEDOUT`) twice with exponential backoff starting at `3000ms`, and never retries `PrivacyPolicyError`.
- **Dependencies:** Depends on `openai` SDK, `@google/genai` SDK, `secret-redactor.ts`, `privacy.service.ts`. Depended on by all 5 agents.
- **Implementation files:** `server/src/ai/ai.config.ts`, `ai.provider.ts`, `ai.provider.factory.ts`, `ai.provider.manager.ts`, `guarded.provider.ts`, `openrouter.provider.ts`, `groq.provider.ts`, `gemini.provider.ts`, `local.provider.ts`.
- **When it fails:** Throws `PrivacyPolicyError` on policy violation/revocation or `All AI providers failed` after exhausting retries and configured providers. OpenRouter falls back from `response_format: json_schema` to plain-text JSON prompt on `400`/`404` (`generateStructuredFallback`).
- **Limitations:** `chars / 4` token estimation is approximate; `isTransient` inspects error strings rather than structured SDK error types on all paths; `OpenRouterProvider` hardcodes `HTTP-Referer: http://localhost:8080`.

#### Module 5: Repository Ingestion, Snapshot & Context Construction

- **Problem solved & Why it exists:** Safely fetches repository code without modifying the user's working tree or leaking git credentials, detects stack metadata, and bounds prompt size.
- **How it works internally:** `ingestRepository` creates a UUID workspace under `os.tmpdir()/repodoctor/<id>`, runs `git clone --depth 1 --branch <branch>` passing the GitHub token via `GIT_CONFIG_KEY_0` / `GIT_CONFIG_VALUE_0` env vars (`GIT_TERMINAL_PROMPT=0`), runs `analyzeRepository` (detects TypeScript, package manager via lockfiles, framework, test framework, linter, file counts), saves the `Analysis`, runs `buildRepositoryContext` (collects first **30** `.js/.jsx/.ts/.tsx/.mjs/.cjs/.json` files ≤ **50 KB**, skipping `node_modules`, `.git`, `dist`, `build`, `coverage`, `.next`, `.turbo`, `out`, and lockfiles), and wraps source blocks via `wrapUntrustedContext` (excluding `isSensitiveFilePath`). `finally` removes the workspace.
- **Dependencies:** Depends on `git` CLI, `workspace.service.ts`, `untrusted-context.ts`, `secret-redactor.ts`. Depended on by `scan.worker.ts` and `repair.retry.service.ts`.
- **Implementation files:** `server/src/services/ingestion.service.ts`, `server/src/services/workspace.service.ts`, `server/src/analyzers/repository.analyzer.ts`, `server/src/context/context.builder.ts`, `context.filters.ts`, `context.formatter.ts`.
- **When it fails:** Missing token/branch or clone timeout (`120s`) fails the job; `finally` guarantees temp directory deletion.
- **Limitations:** Traversal picks the first 30 files in `fs.readdir` order, not by relevance to a bug or import graph; `limitContextSize` in `context.builder.ts` is unused by the pipeline (size enforcement happens via `GuardedAIProvider`'s `600_000` char limit); `analyzeRepository` only checks root `package.json`, missing monorepo subpackages.

#### Module 6: Repository Memory (Lexical RAG)

- **Problem solved & Why it exists:** Injects additional chunks from repo docs/code and past analyses into the analysis prompt beyond the 30-file context window.
- **How it works internally:** `indexRepositoryMemory` walks up to 250 files (`MAX_FILE_BYTES = 256 KB`, `MAX_TOTAL_BYTES = 3 MB`, `MAX_CHUNKS = 1500`), excludes `.env*` and lockfiles, splits text into 70-line chunks with 10-line overlap via `chunkText` (which runs `redactSecrets`), pulls historical findings/fixes from the last 10 `COMPLETED` analyses, hashes unigrams and bigrams into a normalized 384-dimension signed vector using 32-bit FNV-1a (`createLexicalEmbedding`), and replaces all `RepositoryMemoryChunk` rows for that repo in one transaction. `retrieveRepositoryMemory` loads all chunks for `repositoryId` and ranks top 6 by cosine similarity in JS.
- **Dependencies:** Depends on `Prisma.RepositoryMemoryChunk`, `chunker.ts`, `lexical-embedding.ts`, `untrusted-context.ts`. Depended on by `analysis.pipeline.ts` (gracefully degraded if it throws).
- **Implementation files:** `server/src/rag/chunker.ts`, `server/src/rag/lexical-embedding.ts`, `server/src/services/repository-memory.service.ts`.
- **When it fails:** `analysis.pipeline.ts` catches errors, logs a warning, emits `repository-memory-warning` progress, and continues without memory.
- **Limitations:** Pure lexical token hashing (no semantic embeddings); loads all chunk JSON arrays into Node memory per query (no `pgvector` ANN index); rebuilt on every scan; NOT used during `FixAgent` repair retries.

#### Module 7: Analysis Agents, Static Security Scanner & Deterministic Risk Engine

- **Problem solved & Why it exists:** Identifies bugs, vulnerabilities, and proposed tests while preventing AI hallucinations from controlling risk scores.
- **How it works internally:** `BugDetectionAgent`, `SecurityAgent`, and `TestGenerationAgent` call `aiProvider.generateStructured(...)` with strict JSON Schemas (`additionalProperties: false`). Bug and security agents **filter out** findings whose `filePath` is absent from `context.files` or whose line numbers exceed file length; `TestGenerationAgent` **throws** if any `targetFilePath` is missing from context. `SecurityAgent` runs deterministic `scanStaticSecurity` (6 regex rules: hardcoded secrets, dynamic `exec`/`execSync`, `eval`/`new Function`, SQL concatenation, `req.*` path traversal, wildcard CORS) and merges with AI findings keyed by `filePath:lineStart:category`. `risk.calculator.ts` computes deterministic scores: `(severityScore + categoryBonus) * (0.7 + confidence * 0.3)` capped at `100`, mapped to `CRITICAL/HIGH/MEDIUM/LOW` and `P0–P3`. `calculateRepositoryRisk` averages the top 5 scores.
- **Dependencies:** Depends on `AIProvider`, `static-security-scanner.ts`, `risk.rules.ts`. Depended on by `analysis.pipeline.ts`.
- **Implementation files:** `server/src/agents/*.ts`, `server/src/prompts/*.ts`, `server/src/security/static-security-scanner.ts`, `server/src/risk/*.ts`, `server/src/pipeline/analysis.pipeline.ts`.
- **When it fails:** Schema/validation errors throw `AnalysisPipelineError`, marking `Analysis.status = "FAILED"`; retries clear prior partial findings atomically via `clearPreviousResults`.
- **Limitations:** Static scanner is 6 single-line regexes (no AST/taint analysis); `riskSummary` computed in `analysis.pipeline.ts` is returned to `scan.worker.ts` but NOT stored on the `Analysis` table or rendered by `RepositoryAnalysis.tsx`; `GeneratedTest` rows are saved and displayed, never executed automatically.

#### Module 8: Repair Retry Loop, Patch Policy & Docker Sandbox Execution

- **Problem solved & Why it exists:** Generates targeted code fixes and verifies them against real tests inside an isolated container without risking the host or source repo.
- **How it works internally:** `repair.worker.ts` shallow-clones `sourceRef` into a temp source dir, re-validates `testCommand` with `validateTestCommand` (strict allowlist for `npm`/`pnpm`/`yarn`/`node`), and calls `runAutonomousRepair` -> `runRepairRetryLoop`. Each of up to 3 attempts creates a fresh `git clone --no-local` workspace and branch, calls `FixAgent`, saves `FixProposal`, runs `validatePatchPolicy` (≤ 5 files, ≤ 10 changes, ≤ 200 lines/change, ≤ 40k chars, forbids `.git`/`.github`/`.env`/`package.json`/lockfiles/Dockerfiles, forbids added secrets or `child_process`/`eval`/remote `fetch`/`curl`), checks symlinks via `assertNoSymlinkInPath`, verifies `originalCode` matches (relocating within ±25 lines), applies edits bottom-to-top, scans workspace via `assertWorkspaceSafe`, checks `install-policy.ts`, installs dependencies into throw-away named Docker volumes with `--ignore-scripts`, runs `runDockerTest` (`--network none`, `--ipc none`, `--cap-drop ALL`, `--security-opt no-new-privileges`, `--read-only`, `--memory`/`--memory-swap`, `--cpus`, `--pids-limit 128`, `--ulimit nofile=1024:1024`, `--tmpfs ...noexec`, non-root `--user`), saves redacted `DockerTestRun`, runs `VerificationAgent`, enforces `enforceExecutionEvidence` (requires `exitCode === 0 && success && !timedOut` for `VERIFIED`), and if verified captures `patchHash`, `baseCommitSha`, and `preImageHashes` and sets `RepairJob.status = "AWAITING_APPROVAL"`. On `FAILED`/`ERROR`, `retry.replanner.ts` extracts ESM/module/assertion diagnostics for the next attempt.
- **Dependencies:** Depends on `git`, Docker daemon + `node:22-bookworm-slim`, AI provider, PostgreSQL. Depended on by `repair.worker.ts` and `publish-approved.service.ts`.
- **Implementation files:** `server/src/workers/repair.worker.ts`, `server/src/services/autonomous-repair.service.ts`, `server/src/repair/retry/repair.retry.service.ts`, `retry.replanner.ts`, `retry.policy.ts`, `server/src/repair/patch-policy.ts`, `repair.patch.ts`, `repair.workspace.ts`, `server/src/execution/*.ts`, `server/src/services/verification-gate.ts`.
- **When it fails:** `assertDockerAvailable` or `assertTestCommandRunnable` fail fast before calling LLMs; `RepairPatchError` retries up to 3 attempts; `PatchPolicyError` audits `PATCH_REJECTED` and stops; environment faults (`exitCode === null || timedOut`) immediately return `INCONCLUSIVE` without burning retries.
- **Limitations:** Default Docker runtime is `runc` (shares host kernel unless `REPAIR_SANDBOX_RUNTIME=runsc` is configured); workspace mount is `:rw` so runaway test scripts could fill host disk up to timeout; `test` scripts that exit 0 trivially or test files edited by the patch (not in `FORBIDDEN_PATH`) can cause false verification; `test-autonomous-repair.ts` harness script bypasses `validateTestCommand` by calling `runAutonomousRepair` directly.

#### Module 9: Approval Gate, Crash-Recoverable Publication & Pull Requests

- **Problem solved & Why it exists:** Guarantees no code reaches GitHub unless the owner explicitly approves the exact patch diff and a fresh-clone re-test passes, with idempotent crash recovery.
- **How it works internally:** `POST /api/repairs/:repairJobId/approve` verifies ownership via `decideApproval`, recomputes `computePatchHash` from stored `FixProposal.changes`, checks submitted `patchHash` (`409 PATCH_CHANGED` on mismatch), writes `PR_APPROVED` audit (`failClosed: true`), transitions `RepairJob` atomically (`AWAITING_APPROVAL` -> `APPROVED`), and enqueues `repair-publish` with deterministic job id `publish-<id>-<gen>`. `runPublication` acquires a 10-minute lease (`publishLockedUntil`), re-checks GitHub push access, verifies `approvedPatchHash`, shallow-clones a fresh repo, verifies `baseCommitSha` or `preImagesMatch` (transitioning to `NEEDS_REAPPROVAL` if touched files changed), checks revocation (`revokeApproval` works in `APPROVED`, `REVALIDATING`, `TESTING`), re-runs full sandbox tests (`decidePublication`), commits only the approved file set, checks remote branch tree SHA (`ls-remote` + `fetch`, reusing identical trees or blocking with `PUBLISH_BLOCKED` on conflicting trees — never force-pushing), creates or reuses an existing PR (`findPullRequestByHead` + `422` race recovery), persists `PullRequest` (unique `(analysisId, findingId)`), and marks `COMPLETED`. `recoverStaleRepairJobs` runs at worker startup and every 5 minutes to mark dead `RUNNING` jobs `INTERRUPTED` and re-enqueue lost approvals or expired publication leases up to `MAX_PUBLISH_RECOVERIES = 5`.
- **Dependencies:** Depends on PostgreSQL, `repair-publish` queue, `git`, GitHub REST API, Docker sandbox, `audit.service.ts`. Depended on by `repair.controller.ts` and `repair.worker.ts`.
- **Implementation files:** `server/src/controllers/repair.controller.ts`, `server/src/repair/repair-guard.ts`, `server/src/repair/patch-hash.ts`, `server/src/repair/publication.ts`, `server/src/services/publish-approved.service.ts`, `server/src/services/repair-recovery.service.ts`, `server/src/github/github.client.ts`.
- **When it fails:** Transient GitHub `5xx`/`429` or sandbox infra error sets `PUBLISH_FAILED_RETRYABLE` with 60s backoff; permanent `4xx` or `>= 5` attempts sets `PUBLISH_BLOCKED` and notifies the owner truthfully whether a branch exists on GitHub.
- **Limitations:** No auto-merge (intentional); `REVALIDATING` / `TESTING` jobs cannot distinguish temporary outage from permanent revocation until lease expires or `revokeApproval` runs.

#### Module 10: Webhooks, Transactional Outbox, BullMQ Queues & Socket.IO Realtime

- **Problem solved & Why it exists:** Ensures reliable, deduplicated background scanning from GitHub events even if Redis is temporarily offline, and streams live progress safely per user.
- **How it works internally:** `createWebhookHandler` verifies `X-Hub-Signature-256` against `req.rawBody` using `crypto.timingSafeEqual`, validates delivery id format (`^[A-Za-z0-9-]{8,64}$`), enforces replay freshness (`WEBHOOK_MAX_EVENT_AGE_HOURS = 168`), ignores fork PRs and non-`autoScan` repos, and atomically writes `WebhookDelivery` + `WebhookScanOutbox` rows in one PostgreSQL transaction (`createMany({ skipDuplicates: true })`). `dispatchDelivery` claims a 60s lease via CAS (`status = "PROCESSING"`), enqueues each outbox row to `repository-scan` with deterministic id `github-<deliveryId>-<repoId>` (`5s` timeout), and `startWebhookRecoveryLoop` (every 30s in `scan.worker.ts`) recovers failed/stale deliveries up to 8 attempts with exponential backoff (`5s` to `15m`). `initRealtime` runs in the API server, validates JWT on Socket.IO handshake, joins `user:<userId>`, and bridges BullMQ `QueueEvents` from Redis to room emissions (`scan:*`, `repair:*`).
- **Dependencies:** Depends on PostgreSQL, Redis, BullMQ, Socket.IO. Depended on by GitHub webhooks, `Repositories.tsx`, `RepositoryAnalysis.tsx`.
- **Implementation files:** `server/src/controllers/github-webhook.controller.ts`, `server/src/github/github-webhook.signature.ts`, `webhook-replay.ts`, `webhook-store.ts`, `webhook-dispatcher.ts`, `webhook-recovery.ts`, `server/src/queue/*.ts`, `server/src/realtime/socket.ts`.
- **When it fails:** Bad signature returns `401` before touching DB; DB outage returns `503`; Redis outage saves `FAILED_RETRYABLE` and returns `202 { queued: false }` truthfully so recovery finishes it later.
- **Limitations:** `Socket.IO` CORS checks `FRONTEND_URL` strictly even in dev (unlike Express CORS in `app.ts` which also allows any localhost/127.0.0.1 port in non-production); missed socket events on `RepositoryAnalysis.tsx` have no automatic polling fallback (unlike `Repositories.tsx` and `RepairReport.tsx`).

#### Module 11: Lifecycle, Retention Purge & React Client

- **Problem solved & Why it exists:** Enforces data minimization/deletion rights and provides a transparent dashboard for consent, scans, findings, diffs, and approvals.
- **How it works internally:** `maintenance.scheduler.ts` runs `runScheduledScans` hourly and `purgeExpiredData` daily (respecting each user's `retentionDays` 1–365 while protecting analyses with active/pending repairs; purging webhook deliveries after `WEBHOOK_RETENTION_DAYS`, notifications after 90 days, audit events after 365 days). `deleteRepositoryData` and `deleteAllUserData` record `DATA_DELETION_REQUESTED` fail-closed and atomically delete dependent rows (including string-keyed `RepairAttempt` and `DockerTestRun`) alongside `DATA_DELETED`. The React SPA uses local `useState`/`useEffect` with `AuthForm`, `Repositories`, `RepositoryAnalysis`, `AnalysisHistory`, `RepairReport`, `PrivacySettings`, `Activity`, and `AuditHistory`.
- **Implementation files:** `server/src/services/lifecycle.service.ts`, `maintenance.ts`, `workers/maintenance.scheduler.ts`, `client/src/**/*`.
- **Limitations:** No client URL router (page reload resets `view` to `"repos"` unless mode is `NONE`); JWT stored in `localStorage`; `client/nginx.conf` does not emit an HTML Content-Security-Policy header.

---

### 1.5 Implementation Inventory (Implemented vs. Partial vs. Unimplemented vs. Debt)

| Category                    | Capability                                                                                                                                                                                                                                                                                                                                                               | Evidence / File Reference                                                                                                                      |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Fully Implemented**       | Registration, login, bcrypt (cost 10), JWT (`1d` default), `protect` middleware                                                                                                                                                                                                                                                                                          | `server/src/controllers/auth.controller.ts`, `services/auth.service.ts`, `middleware/auth.middleware.ts`                                       |
| **Fully Implemented**       | GitHub OAuth with signed state + HttpOnly cookie + `public_repo`/`repo` choice                                                                                                                                                                                                                                                                                           | `server/src/controllers/github.controller.ts`, `services/github.service.ts`                                                                    |
| **Fully Implemented**       | Mandatory AES-256-GCM GitHub token encryption (`v1` AAD), key rotation CLI & startup check                                                                                                                                                                                                                                                                               | `server/src/security/token-encryption.ts`, `token-migration.ts`, `scripts-migrate-tokens.ts`                                                   |
| **Fully Implemented**       | Privacy mode (`NONE`/`CLOUD`/`LOCAL`), consent version/expiry, fail-closed `GuardedAIProvider` + 2s in-flight watchdog                                                                                                                                                                                                                                                   | `server/src/privacy/privacy.policy.ts`, `privacy.service.ts`, `ai/guarded.provider.ts`                                                         |
| **Fully Implemented**       | Append-only `SecurityAuditEvent` with sanitizer + DB trigger (`UPDATE` blocked, `DELETE < 365d` blocked)                                                                                                                                                                                                                                                                 | `server/src/audit/audit.service.ts`, `migrations/20261101000000_reliability_hardening`                                                         |
| **Fully Implemented**       | Multi-provider AI fallback (`OpenRouter -> Groq -> Gemini`) & isolated `LocalProvider`                                                                                                                                                                                                                                                                                   | `server/src/ai/ai.provider.factory.ts`, `ai.provider.manager.ts`                                                                               |
| **Fully Implemented**       | Bug, Security (AI + 6 regex rules), and Test-Generation agents with schema validation                                                                                                                                                                                                                                                                                    | `server/src/agents/*.ts`, `server/src/security/static-security-scanner.ts`                                                                     |
| **Fully Implemented**       | Deterministic risk engine (`calculateRisk`, `calculateRepositoryRisk`)                                                                                                                                                                                                                                                                                                   | `server/src/risk/risk.rules.ts`, `risk.calculator.ts`, `risk.engine.ts`                                                                        |
| **Fully Implemented**       | Durable webhook HMAC + replay/staleness protection + PostgreSQL transactional outbox + recovery loop                                                                                                                                                                                                                                                                     | `server/src/controllers/github-webhook.controller.ts`, `server/src/github/webhook-*.ts`                                                        |
| **Fully Implemented**       | Bounded 3-attempt repair loop, disposable workspace, `patch-policy.ts`, ESM replanner, `verification-gate.ts`                                                                                                                                                                                                                                                            | `server/src/repair/**/*`, `server/src/services/verification-gate.ts`                                                                           |
| **Fully Implemented**       | Strict `testCommand` allowlist (`npm/pnpm/yarn/node`), install policy, workspace symlink/special-file check                                                                                                                                                                                                                                                              | `server/src/security/test-command-policy.ts`, `execution/install-policy.ts`, `execution/safe-path.ts`                                          |
| **Fully Implemented**       | Hardened Docker execution (`--network none`, `--cap-drop ALL`, `--read-only`, `--no-new-privileges`, limits, noexec tmpfs)                                                                                                                                                                                                                                               | `server/src/execution/docker.args.ts`, `docker.runner.ts`, `docker.dependencies.ts`                                                            |
| **Fully Implemented**       | Owner approval gate (`patchHash`, `preImageHashes`), revocation, crash-safe fresh-clone re-test & PR publication                                                                                                                                                                                                                                                         | `server/src/controllers/repair.controller.ts`, `repair/publication.ts`, `services/publish-approved.service.ts`                                 |
| **Fully Implemented**       | BullMQ queues (`repository-scan`, `autonomous-repair`, `repair-publish`), Socket.IO per-user rooms, scheduled scans & retention purge                                                                                                                                                                                                                                    | `server/src/queue/*.ts`, `workers/*.ts`, `realtime/socket.ts`, `services/lifecycle.service.ts`                                                 |
| **Fully Implemented**       | React 19 UI (Auth, Privacy, Repos, Analysis, RepairReport diff & approval, Activity/Audit), Vitest + Playwright tests                                                                                                                                                                                                                                                    | `client/src/**/*`, `client/e2e/*.spec.ts`                                                                                                      |
| **Fully Implemented**       | CI/CD workflows (SHA-pinned actions, typecheck, unit, PG+Redis+Docker integration, migration diff, Trivy, `npm audit`)                                                                                                                                                                                                                                                   | `.github/workflows/ci.yml`, `deploy.yml`, `docs/ACTIONS_PINS.md`                                                                               |
| **Partially Implemented**   | Context builder (first 30 JS/TS/JSON files ≤ 50 KB in `readdir` order; `limitContextSize` helper unused by pipeline)                                                                                                                                                                                                                                                     | `server/src/context/context.builder.ts`                                                                                                        |
| **Partially Implemented**   | Static security scanner (6 line-level regexes; not full AST/dataflow SAST)                                                                                                                                                                                                                                                                                               | `server/src/security/static-security-scanner.ts`                                                                                               |
| **Partially Implemented**   | Repository memory RAG (384-d FNV-1a lexical hashing in Postgres JSON; loaded in full in JS; not used in `FixAgent`)                                                                                                                                                                                                                                                      | `server/src/rag/lexical-embedding.ts`, `services/repository-memory.service.ts`                                                                 |
| **Partially Implemented**   | Sandbox runtime hardening (`--runtime runsc` / gVisor flag implemented and unit-tested, **not exercised against live `runsc`**; default is `runc`)                                                                                                                                                                                                                       | `server/src/execution/sandbox-config.ts`, `docs/OPERATIONS_SECURITY.md` §17                                                                    |
| **Partially Implemented**   | GitHub repo pagination (only fetches 1 page of up to 100 most recently updated repos)                                                                                                                                                                                                                                                                                    | `server/src/services/github.service.ts`                                                                                                        |
| **Partially Implemented**   | Generated tests (`GeneratedTest` saved and displayed in UI, **never executed automatically** during repair)                                                                                                                                                                                                                                                              | `server/src/pipeline/analysis.pipeline.ts`, `client/src/pages/RepositoryAnalysis.tsx`                                                          |
| **Partially Implemented**   | Repository risk summary (`calculateRepositoryRisk` runs in pipeline, **ignored by `scan.worker.ts` and UI**; per-finding `riskAssessments` fetched by API but not rendered in UI)                                                                                                                                                                                        | `server/src/pipeline/analysis.pipeline.ts`, `client/src/pages/RepositoryAnalysis.tsx`                                                          |
| **Experimental / Harness**  | Seeded 5-case benchmark evaluator (`evaluateBenchmark` implemented and unit-tested; **no real measured benchmark run results published**)                                                                                                                                                                                                                                | `server/src/benchmark/benchmark-evaluator.ts`, `server/benchmarks/seeded-repo/`                                                                |
| **Unimplemented / Planned** | JWT refresh tokens & server-side token revocation; React Router URL routing; Redis-backed distributed rate limiting; multi-language support (Python/Go/Java); auto-deploy to AWS/Kubernetes; GitHub App fine-grained permissions; auto-merge (deliberately excluded)                                                                                                     | `server/src/middleware/rate-limit.middleware.ts`, `client/src/App.tsx`, `README.md`                                                            |
| **Technical Debt**          | Outdated claims in `README.md`, `server/README.md`, `client/README.md`, `docs/ARCHITECTURE.md` §§1–9; no CSP header in `client/nginx.conf`; JWT in `localStorage`; legacy unused `services/pull-request.service.ts` kept for `test-github-pr.ts`; no polling fallback on `RepositoryAnalysis.tsx` if Socket.IO drops; `Socket.IO` CORS stricter than Express CORS in dev | `client/nginx.conf`, `server/src/realtime/socket.ts`, `client/src/pages/RepositoryAnalysis.tsx`, `server/src/services/pull-request.service.ts` |

---

## Chapter 2: Complete Technology Stack Deep Dive

### 2.1 Verified Stack Versions from Manifests

| Area                      | Technology & Declared Version                                                                                                       | Verified Source File                                                          |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Runtime                   | Node.js 22 (`node:22-bookworm-slim` in Docker/CI)                                                                                   | `server/Dockerfile`, `.github/workflows/ci.yml`                               |
| Language                  | TypeScript (`^7.0.2` server, `~6.0.2` client), JavaScript (ESM `"type": "module"`)                                                  | `server/package.json`, `client/package.json`                                  |
| Backend Framework         | Express (`^5.2.1`)                                                                                                                  | `server/package.json`                                                         |
| Frontend Framework        | React (`^19.2.8`), React DOM (`^19.2.8`)                                                                                            | `client/package.json`                                                         |
| Build & Dev Bundler       | Vite (`^8.3.0`) + `@vitejs/plugin-react` (`^6.1.1`)                                                                                 | `client/package.json`, `client/vite.config.ts`                                |
| Relational Database       | PostgreSQL (`16-alpine` in Compose/CI)                                                                                              | `docker-compose.yml`, `.github/workflows/ci.yml`                              |
| ORM & Driver              | Prisma (`^6.19.3`), `@prisma/client` (`^6.19.3`), `@prisma/adapter-pg` (`^6.19.3`), `pg` (`^8.23.1`)                                | `server/package.json`, `server/src/config/prisma.ts`                          |
| Queue Store & Engine      | Redis (`7-alpine` in Compose/CI), BullMQ (`^5.58.5`), `ioredis` (transitive / `check-redis.mjs`)                                    | `docker-compose.yml`, `server/package.json`, `server/scripts/check-redis.mjs` |
| Real-Time Transport       | Socket.IO (`^4.8.1` server & `socket.io-client` `^4.8.1`)                                                                           | `server/package.json`, `client/package.json`                                  |
| Security & Auth Libraries | `jsonwebtoken` (`^9.0.3`), `bcryptjs` (`^3.0.3`), `express-rate-limit` (`^8.7.1`), `cors` (`^2.8.6`), Node `node:crypto`            | `server/package.json`, `server/src/security/`                                 |
| HTTP & Git Integration    | `axios` (`^1.20.0`), native `fetch` (`github.client.ts`), `git` CLI (`child_process.execFile`)                                      | `server/package.json`, `server/src/github/`                                   |
| AI SDKs                   | `openai` (`^7.23.0` for OpenRouter, Groq, Local), `@google/genai` (`^2.24.0` for Gemini)                                            | `server/package.json`, `server/src/ai/`                                       |
| Containers & Proxy        | Docker Engine, Docker Compose, Nginx (`nginxinc/nginx-unprivileged:alpine`)                                                         | `docker-compose.yml`, `client/Dockerfile`, `client/nginx.conf`                |
| Testing & Linting         | `node:test` + `tsx` (`^4.23.13`), Vitest (`^3.2.7`), React Testing Library (`^16.3.3`), Playwright (`^1.65.1`), ESLint (`^10.10.0`) | `server/package.json`, `client/package.json`                                  |
| CI/CD & Security Scans    | GitHub Actions, Trivy (`aquasecurity/trivy-action` v0.36.0), `npm audit`, Dependabot                                                | `.github/workflows/ci.yml`, `deploy.yml`, `dependabot.yml`                    |

---

### 2.2 Deep Dive into All 18 Technologies (11-Point Analysis Each)

Every technology actually present in the repository is analyzed below across all 11 interview dimensions.

#### 1. JavaScript & TypeScript (ESM / NodeNext)

1. **What is it?** JavaScript is a dynamic, single-threaded scripting language; TypeScript adds static compile-time type checking on top of JavaScript.
2. **Why is it needed?** RepoDoctor analyses JavaScript/TypeScript repositories and builds both a web UI and backend API. Static typing prevents schema, route, and state-machine bugs across 90+ backend modules.
3. **What problem does it solve?** Catches mismatched property names, invalid union states (e.g., `VerificationStatus`, `DataMode`), nullability errors, and contract mismatches between agents, services, and DB calls before runtime.
4. **How is it used in RepoDoctor?** Server uses `"type": "module"` with `"module": "NodeNext"` and `"strict": true` (requiring explicit `.js` extensions in relative TS imports). Client uses `"jsx": "react-jsx"` with `tsc -b`.
5. **Which files implement it?** `server/tsconfig.json`, `client/tsconfig.json`, `client/tsconfig.app.json`, `server/src/**/*.ts`, `client/src/**/*.{ts,tsx}`.
6. **How does it work internally?** `tsc` type-checks AST nodes and emits plain `.js` ESM files into `server/dist/` (run via `node dist/server.js`), while `tsx` compiles on-the-fly for dev/tests (`tsx watch`, `tsx --test`). In client, `tsc -b` type-checks and Vite bundles ESM into static assets.
7. **Advantages:** Single language across frontend/backend/test-target domain; strict null checks; IDE refactoring; ESM tree-shaking and top-level `await` (`prisma.ts`).
8. **Disadvantages:** TypeScript erases types at runtime (so external JSON from HTTP or LLMs still needs runtime validation); NodeNext requires `.js` suffixes in `.ts` import paths, confusing beginners.
9. **Alternatives:** Plain JavaScript (JSDoc), Python (FastAPI), Go.
10. **Why chosen here:** Sharing JS/TS expertise aligns directly with the target domain (analyzing JS/TS repositories) and lets one team share conventions across React, Express, and Node workers.
11. **Common Interview Questions:** _Difference between `interface` and `type`? Why does `NodeNext` require `.js` in TypeScript imports? What happens to TypeScript types at runtime (why do agents still need `validateResult`)?_

#### 2. Node.js (v22)

1. **What is it?** An open-source, cross-platform JavaScript runtime built on Chrome's V8 engine and `libuv` for event-driven, non-blocking I/O.
2. **Why is it needed?** Executes the Express API server, Socket.IO server, BullMQ scan/repair/publish workers, and isolated test scripts.
3. **What problem does it solve?** Enables high-concurrency handling of slow I/O (PostgreSQL queries, GitHub REST API calls, LLM HTTP calls, Redis pub/sub) on a lightweight runtime without spawning an OS thread per HTTP connection.
4. **How is it used in RepoDoctor?** Runs as three distinct processes: API (`server.ts`), scan worker (`scan.worker.ts`), and repair+publish worker (`repair.worker.ts`), plus native `fetch`, `node:crypto`, `node:child_process` (`execFile`), and `node:test`.
5. **Which files implement it?** `server/src/server.ts`, `server/src/workers/*.ts`, `server/Dockerfile` (`node:22-bookworm-slim`), `server/src/execution/docker.runner.ts`.
6. **How does it work internally?** V8 executes JS on a single main thread; asynchronous I/O (network sockets, filesystem ops, child processes) is delegated to the OS kernel or `libuv`'s thread pool, queueing completion callbacks through the event loop phases (timers, I/O callbacks, poll, check, close) plus microtask queues (`Promise.then`).
7. **Advantages:** Built-in `fetch`, `node:test`, `node:crypto` (AES-256-GCM, HMAC, `timingSafeEqual`), `execFile` without shell injection, fast I/O multiplexing, unified language with React.
8. **Disadvantages:** Single JS thread per process means CPU-heavy loops (e.g., scanning huge files or computing embeddings over thousands of chunks) can block the event loop; weaker CPU concurrency than Go/Rust.
9. **Alternatives:** Python (FastAPI + Celery), Go, Java (Spring Boot).
10. **Why chosen here:** BullMQ + Socket.IO + Prisma + React/TypeScript ecosystem is first-class in Node 22, and native `node:test` + `fetch` eliminate extra dependencies.
11. **Common Interview Questions:** _Explain the Node.js event loop and microtasks vs macrotasks. Why run `scan-worker` and `repair-worker` as separate Node processes? Why use `execFile` instead of `exec`?_

#### 3. Express.js (v5.2.1)

1. **What is it?** A minimal, unopinionated HTTP web framework for Node.js built around middleware pipelines and route handlers.
2. **Why is it needed?** Exposes REST endpoints for authentication, GitHub OAuth/webhooks, repositories, analyses, privacy settings, and repairs.
3. **What problem does it solve?** Handles routing, middleware composition (security headers, logging, CORS, rate limiting, raw-body JSON parsing), and standardized HTTP status/JSON responses.
4. **How is it used in RepoDoctor?** Configures security headers, request IDs, conditional CORS, `/api` rate limiting, JSON parsing with raw buffer capture for webhook HMAC verification, and mounts 5 route modules.
5. **Which files implement it?** `server/src/app.ts`, `server/src/health.ts`, `server/src/routes/*.ts`, `server/src/controllers/*.ts`, `server/src/middleware/*.ts`.
6. **How does it work internally?** Maintains a stack of middleware layers (`app.use`, `router.get/post/put/delete`). Each incoming HTTP request passes sequentially through matching middleware until a handler sends a response or calls `next(err)`. Express 5 natively catches rejected promises in async route handlers!
7. **Advantages:** Simple, predictable middleware order; native async error handling in Express 5; tiny footprint; huge middleware ecosystem (`cors`, `express-rate-limit`).
8. **Disadvantages:** No built-in schema validation (RepoDoctor writes manual checks in controllers); less opinionated structure than NestJS.
9. **Alternatives:** Fastify (faster JSON serialization, built-in schema validation), NestJS (heavy DI), Hono.
10. **Why chosen here:** Express 5 gives straightforward control over middleware order (e.g., CORS before rate limiter, `rawBody` capture in `express.json` `verify` hook) with minimal boilerplate.
11. **Common Interview Questions:** _Why does middleware order in `app.ts` matter? How do you capture `rawBody` for webhook signatures without breaking `express.json()`? What changed in Express 5 for async errors?_

#### 4. React (v19.2.8)

1. **What is it?** A declarative, component-based UI library for building interactive browser interfaces using a Virtual DOM and hooks.
2. **Why is it needed?** Provides the developer dashboard for login, privacy consent, GitHub connection, scan triggering, live progress bars, diff inspection, and PR approval.
3. **What problem does it solve?** Keeps complex asynchronous UI states (session checking, Socket.IO progress maps, polling states, before/after diffs, confirmation flows) synchronized with backend state safely and XSS-escaped by default.
4. **How is it used in RepoDoctor?** Uses functional components with `useState`, `useEffect`, `useCallback`, and `useId` (no global store or router library). Conditional rendering in `App.tsx` switches among `AuthForm`, `Repositories`, `PrivacySettings`, and `Activity`.
5. **Which files implement it?** `client/src/App.tsx`, `client/src/main.tsx`, `client/src/components/*.tsx`, `client/src/pages/*.tsx`.
6. **How does it work internally?** React builds a lightweight tree of React elements (Virtual DOM). When `setState` runs, React schedules a re-render, diffs the new tree against the previous one (reconciliation), and commits minimal real DOM mutations. `StrictMode` in `main.tsx` double-invokes effects in dev to expose missing cleanups.
7. **Advantages:** Escapes JSX text by default (helps prevent XSS); clean hook composition; huge testing ecosystem (`@testing-library/react`).
8. **Disadvantages:** Without a router (`react-router-dom`), browser URL does not reflect deep pages or selected repositories; without React Query/Redux, remounting a view re-fetches data.
9. **Alternatives:** Next.js, Vue 3, Svelte.
10. **Why chosen here:** Standard SPA paired cleanly with Vite and Express REST/Socket.IO without adding SSR complexity.
11. **Common Interview Questions:** _How do `useEffect` cleanup functions (`cancelled = true`, `socket.disconnect()`, `clearInterval`) prevent memory leaks and race conditions? Why use `useCallback` for `refreshStatus` / `load`?_

#### 5. Vite (v8.3.0)

1. **What is it?** A modern frontend build tool and development server using native ES modules in dev and Rollup/Rolldown bundling for production.
2. **Why is it needed?** Serves the React TypeScript frontend rapidly on `http://localhost:8080` during development and compiles optimized static assets (`client/dist/`) for nginx in Docker.
3. **What problem does it solve?** Eliminates slow bundler rebuilds in dev and solves same-origin local proxying (`/api` and `/socket.io` -> `http://127.0.0.1:4000`) so local dev behaves identically to Docker nginx.
4. **How is it used in RepoDoctor?** Configured with `strictPort: true` on port `8080` (`server` & `preview`), proxying `/api` and WebSocket `/socket.io` to `API_PROXY_TARGET` (default `http://127.0.0.1:4000`). Embeds build-time `VITE_API_URL` (default `/api`).
5. **Which files implement it?** `client/vite.config.ts`, `client/package.json`, `client/Dockerfile`, `client/src/lib/api.ts`.
6. **How does it work internally?** In dev, Vite serves source files over native browser ESM, transforming TSX/TS on demand with esbuild/Oxc. For production (`vite build`), it bundles, tree-shakes, minifies, and content-hashes JS/CSS into `dist/`.
7. **Advantages:** Near-instant HMR; identical `8080` origin behavior between Vite dev and Docker nginx; zero cross-origin cookie issues locally.
8. **Disadvantages:** `VITE_*` env vars are baked in at build time (requiring rebuild if API host changes); `strictPort: true` fails if Docker Compose is already running on 8080 (intentional guard).
9. **Alternatives:** Webpack, Next.js compiler, Parcel.
10. **Why chosen here:** Fastest React + TypeScript DX and trivial HTTP+WebSocket proxy configuration matching `client/nginx.conf`.
11. **Common Interview Questions:** _Why is `VITE_API_URL` available only at build time? Why proxy `/api` and `/socket.io` on port 8080 instead of calling `:4000` directly?_

#### 6. PostgreSQL (v16)

1. **What is it?** An ACID-compliant, open-source object-relational database management system (ORDBMS) supporting SQL, foreign keys, JSONB, triggers, and transactional DDL.
2. **Why is it needed?** Acts as the durable system of record for users, encrypted GitHub tokens, repositories, analyses, findings, risk scores, repair state machines, webhook outbox, notifications, and immutable audit logs.
3. **What problem does it solve?** Guarantees atomic state transitions (compare-and-set on `RepairJob` and `WebhookDelivery`), referential integrity (`ON DELETE CASCADE`), uniqueness guarantees (`PullRequest(analysisId, findingId)`), and crash recovery independent of Redis.
4. **How is it used in RepoDoctor?** Hosted externally (e.g., Neon direct endpoint) or via `--profile bundled-db` (`postgres:16-alpine`). Uses relational foreign keys plus `Json` columns for snapshots, patch changes, pre-image hashes, and lexical embeddings, plus a custom PL/pgSQL trigger `repodoctor_audit_append_only()`.
5. **Which files implement it?** `server/prisma/schema.prisma`, `server/prisma/migrations/*/migration.sql`, `docker-compose.yml`, `server/scripts/*.sql`.
6. **How does it work internally?** Uses MVCC (Multi-Version Concurrency Control) so readers never block writers; WAL (Write-Ahead Logging) ensures durability and atomic transactions (including atomic DDL inside Prisma migration transactions).
7. **Advantages:** Strong ACID transactions; atomic conditional `UPDATE`s (CAS); native PL/pgSQL triggers for audit immutability; hybrid relational + JSONB support.
8. **Disadvantages:** Requires migrations for schema changes; connection limits require careful pooling (e.g., Neon pooled vs direct endpoints); vector similarity search without `pgvector` requires loading vectors into app memory.
9. **Alternatives:** MongoDB (planned initially per README, rejected), MySQL, CockroachDB.
10. **Why chosen here:** Repair publication, outbox durability, and cascading user deletion require multi-table ACID transactions, strict unique constraints, and compare-and-set updates.
11. **Common Interview Questions:** _Why did RepoDoctor switch from MongoDB (mentioned in early plan) to PostgreSQL? How does PostgreSQL enforce the append-only audit log? Why must `prisma migrate deploy` use Neon's direct URL instead of `-pooler`?_

#### 7. Prisma ORM (v6.19.3)

1. **What is it?** A next-generation TypeScript ORM consisting of a declarative schema (`schema.prisma`), migration CLI (`prisma migrate`), and auto-generated type-safe query client (`@prisma/client`).
2. **Why is it needed?** Maps PostgreSQL tables to TypeScript types, manages 19 sequential SQL migrations, and provides safe parameterized queries.
3. **What problem does it solve?** Eliminates manual SQL string concatenation (preventing SQL injection on standard CRUD), prevents schema/code drift (verified in CI with `prisma migrate diff`), and makes transactional operations (`prisma.$transaction`) ergonomic.
4. **How is it used in RepoDoctor?** Singleton `prisma` instance in `server/src/config/prisma.ts`, supporting either native query engine or pure-JS `@prisma/adapter-pg` (`PRISMA_DRIVER_ADAPTER=pg`) for air-gapped integration tests. Uses `updateMany` with status predicates for atomic CAS, `createMany({ skipDuplicates: true })` for outbox/findings, cursor pagination (`cursor`, `take: limit + 1`), and `$queryRaw` for `/api/ready`.
5. **Which files implement it?** `server/prisma/schema.prisma`, `server/src/config/prisma.ts`, `server/scripts/generate-engine-free-client.sh`, `server/src/services/*.ts`.
6. **How does it work internally?** `prisma generate` compiles TypeScript types and runtime metadata from `schema.prisma` into `node_modules/.prisma/client`. Queries serialize to an internal query engine (or JS PG driver adapter) that binds parameters via prepared statements (`$1, $2...`).
7. **Advantages:** End-to-end TypeScript safety; declarative relations and cascade deletes; clean cursor pagination and `groupBy` aggregations; CI drift checks.
8. **Disadvantages:** Requires native engine binary download during `npm install` (requiring `openssl` in Docker slim images and the `generate-engine-free-client.sh` workaround in restricted sandboxes); cannot express PL/pgSQL triggers directly in `schema.prisma` (must write custom SQL in migrations); lacks multi-row atomic `RETURNING` on `updateMany` (hence `updateMany` + `findUnique`).
9. **Alternatives:** Drizzle ORM, TypeORM, Knex.js, raw `pg`.
10. **Why chosen here:** Strong schema readability, fast prototyping across 21 models, and reliable SQL migration history tracking (`_prisma_migrations`).
11. **Common Interview Questions:** _How does `updateMany` implement compare-and-set in Prisma? Why does `server/Dockerfile` install `openssl` before `npx prisma generate`? What is the difference between `prisma migrate dev` and `prisma migrate deploy`?_

#### 8. Redis (v7)

1. **What is it?** An in-memory key-value and data-structure store supporting strings, hashes, lists, sorted sets, streams, and Lua scripting.
2. **Why is it needed?** Serves as the fast message broker and pub/sub event backbone required by BullMQ queues and Socket.IO `QueueEvents`.
3. **What problem does it solve?** Decouples fast HTTP responses (`202 Accepted`) from slow background jobs, coordinates worker job locks/leases, and streams live job progress events across processes.
4. **How is it used in RepoDoctor?** Runs `redis:7-alpine` with `--appendonly yes` (AOF persistence), `--maxmemory-policy noeviction`, and `--requirepass`. Configured via `REDIS_HOST`, `REDIS_PORT`, `REDIS_USERNAME`, `REDIS_PASSWORD` (not `REDIS_URL`), with `maxRetriesPerRequest: null` for BullMQ blocking connections.
5. **Which files implement it?** `docker-compose.yml`, `server/src/queue/scan.queue.ts`, `server/src/queue/repair.queue.ts`, `server/src/realtime/socket.ts`, `server/scripts/check-redis.mjs`.
6. **How does it work internally?** Single-threaded event loop processing commands atomically in RAM using structures like Sorted Sets (for delayed/waiting jobs) and Streams/PubSub (for `QueueEvents`). AOF logs every write to disk for restart recovery.
7. **Advantages:** Sub-millisecond queue operations; atomic Lua script execution for BullMQ state transitions; built-in Pub/Sub and Streams for live progress.
8. **Disadvantages:** Memory-bound; requires `noeviction` so queue metadata is never silently dropped; in RepoDoctor, Redis is NOT yet used for `express-rate-limit` (still in-memory) or caching repo lists.
9. **Alternatives:** RabbitMQ, Amazon SQS, PostgreSQL-backed queues (`pg-boss`).
10. **Why chosen here:** BullMQ requires Redis, and Redis Streams/PubSub naturally power the worker-to-API `QueueEvents` bridge for Socket.IO.
11. **Common Interview Questions:** _Why must BullMQ's Redis use `maxmemory-policy noeviction` instead of `allkeys-lru`? Why does RepoDoctor still keep a PostgreSQL outbox if Redis has `appendonly yes`?_

#### 9. BullMQ (v5.58.5)

1. **What is it?** A Redis-backed distributed job queue and worker library for Node.js.
2. **Why is it needed?** Executes long-running repository clones, AI analyses, Docker repairs, and GitHub PR publications asynchronously outside HTTP request lifecycles.
3. **What problem does it solve?** Prevents HTTP timeouts, supports controlled concurrency (`SCAN_WORKER_CONCURRENCY=2`, `REPAIR_WORKER_CONCURRENCY=1`), provides job-ID deduplication, automatic retries/backoff for scans, and real-time progress reporting.
4. **How is it used in RepoDoctor?** Defines **3 queues** across 2 worker processes:
   - `repository-scan`: `attempts: 3`, exponential backoff (`2000ms`), `scan.worker.ts`.
   - `autonomous-repair`: `attempts: 1` (retries happen inside `runRepairRetryLoop`), `repair.worker.ts`.
   - `repair-publish`: `attempts: 1` (crash recovery via `recoverStaleRepairJobs`), `repair.worker.ts`.
5. **Which files implement it?** `server/src/queue/scan.queue.ts`, `server/src/queue/repair.queue.ts`, `server/src/workers/scan.worker.ts`, `server/src/workers/repair.worker.ts`, `server/src/realtime/socket.ts`.
6. **How does it work internally?** BullMQ executes atomic Lua scripts in Redis to move job IDs across `wait`, `active`, `delayed`, `completed`, and `failed` lists/sets, uses stalled-job lock intervals, and emits lifecycle/progress events to Redis Streams consumed by `QueueEvents`. Adding a job with an existing `jobId` is a no-op (idempotent).
7. **Advantages:** Deterministic `jobId` deduplication; `UnrecoverableError` to halt retries on privacy blocks; clean `QueueEvents` listener separation; isolated test prefixes (`createScanQueue({ prefix })`).
8. **Disadvantages:** At-least-once delivery semantics (requires idempotent handlers/CAS); Redis outage blocks enqueueing (solved here via PostgreSQL outbox + `repair-recovery.service.ts`).
9. **Alternatives:** Celery (Python), RabbitMQ + custom consumer, Temporal, `pg-boss`.
10. **Why chosen here:** Native TypeScript support, lightweight setup with Redis, and built-in `jobId` deduplication and progress streaming.
11. **Common Interview Questions:** _Why is `attempts: 1` on `autonomous-repair` while `attempts: 3` on `repository-scan`? How does `UnrecoverableError` prevent retry storms? What is the difference between `Worker` and `QueueEvents`?_

#### 10. Docker & Docker Compose

1. **What is it?** OS-level containerization (`Docker`) using Linux namespaces and cgroups, plus multi-container local orchestration (`Docker Compose`).
2. **Why is it needed?** Serves **two completely distinct roles**: (1) packaging and running the RepoDoctor stack (`client`, `server`, `scan-worker`, `migrate`, `redis`, optional `postgres`) with container hardening, and (2) running untrusted repository dependency installation and tests in an isolated ephemeral sandbox (`docker.runner.ts`).
3. **What problem does it solve?** Reproducible environments across Windows/Linux, isolation of untrusted repository code from the host network, filesystem, capabilities, and secrets, and safe separation of the public zone from the repair sandbox host.
4. **How is it used in RepoDoctor?**
   - **Deployment stack (`docker-compose.yml`):** Multi-stage Dockerfiles (`server/Dockerfile`, `client/Dockerfile`) run as non-root (`USER node` / `USER nginx`) with `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges:true`, and `tmpfs: ["/tmp"]`. `repair-worker` is excluded from `docker-compose.yml` to avoid mounting `/var/run/docker.sock` into the public zone.
   - **Sandbox execution:** Repair worker invokes `docker run` via `execFile` using `node:22-bookworm-slim`, passing hardened flags from `buildInstallRunArgs` and `buildSandboxRunArgs`.
5. **Which files implement it?** `docker-compose.yml`, `server/Dockerfile`, `client/Dockerfile`, `server/src/execution/docker.args.ts`, `docker.runner.ts`, `docker.dependencies.ts`, `sandbox-config.ts`.
6. **How does it work internally?** Docker creates isolated Linux namespaces (`net`, `pid`, `mnt`, `ipc`, `uts`) and resource limits via `cgroups` (`--memory`, `--memory-swap`, `--cpus`, `--pids-limit`), drops Linux kernel capabilities (`--cap-drop ALL`), sets `PR_SET_NO_NEW_PRIVS`, mounts rootfs read-only, and optionally switches the OCI runtime (`--runtime runsc` for gVisor).
7. **Advantages:** Millisecond-to-second container startup; strict resource/network caps; easy verification of flags via pure functions (`buildSandboxRunArgs`).
8. **Disadvantages:** Shares the host Linux kernel under default `runc` (not VM-level hardware isolation); cannot run `repair-worker` inside Compose cleanly without Docker socket exposure; Windows bind mounts break npm symlinks (requiring Docker named volumes for `node_modules`).
9. **Alternatives:** Firecracker microVMs, Kata Containers, gVisor (`runsc`, supported optionally), cloud Sandboxes (E2B).
10. **Why chosen here:** Practically available on developer laptops (Docker Desktop) and standard Linux CI runners (`ubuntu-latest`) with zero external VM orchestrator.
11. **Common Interview Questions:** _Why is `repair-worker` excluded from `docker-compose.yml`? Why use named Docker volumes for `node_modules`? What does `--memory-swap` equal to `--memory` enforce?_

#### 11. GitHub OAuth 2.0

1. **What is it?** An open authorization standard allowing users to grant third-party apps scoped access to their GitHub account without sharing their password.
2. **Why is it needed?** Grants RepoDoctor permission to clone private/public repos and push fix branches / open Pull Requests on behalf of the logged-in user.
3. **What problem does it solve?** Eliminates manual PAT pasting and enables least-privilege scope selection (`public_repo` vs `repo`).
4. **How is it used in RepoDoctor?** Authorization Code Grant flow with signed JWT `state` bound to a path-scoped `HttpOnly`, `SameSite=Lax` cookie (`github_oauth_state`) to block login CSRF.
5. **Which files implement it?** `server/src/controllers/github.controller.ts`, `server/src/services/github.service.ts`, `client/src/App.tsx`.
6. **How does it work internally?** Client fetches `/api/github/connect?access=public|private` with Bearer JWT -> Server sets `github_oauth_state` cookie and returns `https://github.com/login/oauth/authorize?...` -> Browser authorizes on GitHub -> GitHub redirects to `/api/github/callback?code=...&state=...` -> Server verifies `cookie === state` & `jwt.verify(state)` -> Server POSTs `code + client_id + client_secret` to `https://github.com/login/oauth/access_token` -> Encrypts token and updates `User`.
7. **Advantages:** No user password exposure; user can revoke app grant anytime on GitHub; scope differentiation (`public_repo` vs `repo`).
8. **Disadvantages:** Classic GitHub OAuth App `repo` scope grants access to _all_ private repos (unlike GitHub Apps with per-repo permissions); `SameSite=Lax` breaks if API and UI are hosted on completely different eTLD+1 sites.
9. **Alternatives:** GitHub App installation tokens, user-supplied Personal Access Tokens (PATs).
10. **Why chosen here:** Much simpler UX and zero per-installation app setup compared to a GitHub App, while protecting tokens via AES-256-GCM.
11. **Common Interview Questions:** _Explain why RepoDoctor needs BOTH the `state` JWT and the `github_oauth_state` cookie. What attack happens without the cookie check?_

#### 12. GitHub REST API & Git CLI Integration

1. **What is it?** HTTP REST endpoints on `api.github.com` (plus `git` CLI over HTTPS) for repo sync, branch checks, pushing, and PR creation/lookup.
2. **Why is it needed?** Synchronizes user repositories, clones branches shallowly, checks remote branch trees, pushes verified fix branches, and opens/checks Pull Requests.
3. **What problem does it solve?** Bridges RepoDoctor's local analysis/repair workspaces with remote GitHub repositories safely without putting tokens into `.git/config` or process `argv`.
4. **How is it used in RepoDoctor?** Uses `axios` in `github.service.ts` (OAuth + `/user` + `/user/repos`) and native `fetch` in `github.client.ts` (`getRepositoryAccess`, `findPullRequestByHead`, `createPullRequest` with `X-GitHub-Api-Version: 2026-03-10` and `maintainer_can_modify: false`). `git` CLI (`clone --depth 1`, `ls-remote`, `fetch`, `push`) receives credentials via `GIT_CONFIG_COUNT=1` / `http.<host>/.extraheader` env vars (`git-env.ts`, `publication.ts`, `ingestion.service.ts`).
5. **Which files implement it?** `server/src/github/github.client.ts`, `git-env.ts`, `github.pr.service.ts`, `github.pr-body.ts`, `server/src/services/github.service.ts`, `server/src/repair/publication.ts`.
6. **How does it work internally?** `githubRequest` sets `Authorization: Bearer <token>`, parses text safely, and throws `GitHubApiError(status, message)` where `.transient` flags `5xx` and `429` as retryable while treating `4xx` as decisions (e.g., `422` triggers `findPullRequestByHead` to recover an already-created PR).
7. **Advantages:** Configurable `GITHUB_API_URL` and `GITHUB_GIT_BASE_URL` allow full local integration testing with fake HTTP + bare git repos; `extraheader` keeps secrets out of `ps` output and logs.
8. **Disadvantages:** OAuth repository fetch only grabs page 1 (`per_page: 100`); Axios error logging must always pass through `describeError()` (`safe-error.ts`) because Axios embeds request `Authorization` headers in raw error objects.
9. **Alternatives:** `@octokit/rest` SDK, SSH deploy keys, GraphQL API.
10. **Why chosen here:** Native `fetch` + `execFile("git", ...)` avoids heavy Octokit dependencies and gives exact control over git tree inspection (`rev-parse HEAD^{tree}`) and error classification.
11. **Common Interview Questions:** _Why pass the GitHub token via `GIT_CONFIG_VALUE_0` instead of `https://<token>@github.com/...`? Why must you never `console.error(axiosError)` directly?_

#### 13. JWT Authentication & Password Hashing (`jsonwebtoken` + `bcryptjs`)

1. **What is it?** Stateless HMAC-SHA256 signed JSON Web Tokens (`jsonwebtoken` `^9.0.3`) combined with adaptive salted password hashing (`bcryptjs` `^3.0.3`).
2. **Why is it needed?** Protects API endpoints and Socket.IO connections while keeping user passwords irreversible at rest.
3. **What problem does it solve?** Prevents rainbow-table/brute-force password cracking on DB leaks (bcrypt cost 10 = $2^{10}$ key-stretching rounds + unique salt) and avoids hitting PostgreSQL on every request just to validate a session token.
4. **How is it used in RepoDoctor?** Passwords are hashed via `bcrypt.hash(password, 10)` and compared via `bcrypt.compare`. Login/register sign `{ userId }` with `JWT_SECRET` and validated `JWT_EXPIRES_IN` (default `"1d"`). A separate JWT with `{ userId, purpose: "github_oauth", nonce }` (`10m`) protects OAuth callbacks.
5. **Which files implement it?** `server/src/services/auth.service.ts`, `server/src/middleware/auth.middleware.ts`, `server/src/controllers/auth.controller.ts`, `server/src/controllers/github.controller.ts`, `server/src/realtime/socket.ts`.
6. **How does it work internally?** A JWT has `header.payload.signature` (base64url). `jwt.sign` computes HMAC-SHA256 using `JWT_SECRET`. `jwt.verify` checks signature using constant-time comparison and validates `exp`. `protect` rejects missing/malformed tokens with `401`.
7. **Advantages:** Stateless verification across API and Socket.IO; `resolveTokenExpiry` guards against invalid env typos; `bcryptjs` is pure JS (zero native C++ build headaches across Windows/Alpine/Debian).
8. **Disadvantages:** Cannot revoke a leaked JWT before `exp`; stored in browser `localStorage` (vulnerable to XSS); `bcryptjs` is slightly slower than native C++ `bcrypt` or Argon2id.
9. **Alternatives:** `HttpOnly` cookie sessions in Redis, PASETO, `argon2` + refresh token rotation.
10. **Why chosen here:** Fastest pure-JS setup that works identically on Windows local dev and `node:22-bookworm-slim` containers while keeping APIs stateless.
11. **Common Interview Questions:** _Why use `bcryptjs` instead of `crypto.createHash('sha256')` for passwords? What happens if someone logs out in RepoDoctor—is their JWT invalidated on the server?_

#### 14. Socket.IO (v4.8.1)

1. **What is it?** A bidirectional real-time communication library built on WebSockets with automatic HTTP long-polling fallback.
2. **Why is it needed?** Streams scan and repair progress percentages and terminal events immediately to the user's browser without hammering REST endpoints.
3. **What problem does it solve?** Gives responsive feedback during multi-minute clones, LLM calls, and Docker builds while enforcing strict per-user tenant isolation.
4. **How is it used in RepoDoctor?** Initialized inside the API HTTP server (`server.ts` -> `initRealtime`), authenticating the JWT in `socket.handshake.auth.token` (or `Authorization` header), joining `socket.join("user:" + userId)`, and listening to Redis via BullMQ `QueueEvents` for `repository-scan` and `autonomous-repair` (`progress`, `completed`, `failed`).
5. **Which files implement it?** `server/src/realtime/socket.ts`, `client/src/pages/Repositories.tsx`, `client/src/pages/RepositoryAnalysis.tsx`, `client/src/lib/api.ts`, `client/nginx.conf`.
6. **How does it work internally?** Handshake starts over HTTP/polling and upgrades to WebSocket (`Upgrade: websocket`, proxied by nginx `/socket.io/` and Vite `ws: true`). Workers never hold WebSocket connections; they call `job.updateProgress(...)`, BullMQ writes to Redis Streams, the API's `QueueEvents` reads those streams, and Socket.IO emits only to `io.to("user:" + userId)`.
7. **Advantages:** Automatic reconnection and HTTP polling fallback; room isolation prevents cross-user eavesdropping; decoupled from worker processes via Redis.
8. **Disadvantages:** Requires sticky sessions or Socket.IO Redis adapter if scaling API to multiple replicas (not currently wired); transient pub/sub delivery can miss events during page refresh (solved on scan page via 5s polling fallback).
9. **Alternatives:** Server-Sent Events (SSE), raw `ws` WebSockets, pure REST polling.
10. **Why chosen here:** Built-in JWT handshake middleware, room routing (`user:<id>`), and reliable upgrade fallback behind reverse proxies.
11. **Common Interview Questions:** _How does progress get from `repair.worker.ts` to the browser when workers don't run a WebSocket server? Why is `proxy_read_timeout 86400s` and `Upgrade` needed in `client/nginx.conf`?_

#### 15. AI Model Providers (`openai` SDK + `@google/genai` SDK)

1. **What is it?** Official client SDKs (`openai` `^7.23.0` and `@google/genai` `^2.24.0`) used to invoke hosted or self-hosted LLMs through a unified `AIProvider` interface.
2. **Why is it needed?** Powers static code reasoning (bug detection, security analysis, test generation, fix generation, and verification evidence explanation) without locking the system to one vendor.
3. **What problem does it solve?** Free/rate-limited cloud tiers (`OpenRouter`, `Groq`, `Gemini`) frequently return `429`, `503`, or context-limit `413` errors; a unified abstraction lets RepoDoctor transparently fail over across cloud providers or isolate traffic to a local Ollama/vLLM server.
4. **How is it used in RepoDoctor?** `OpenRouterProvider` and `GroqProvider` use the `OpenAI` client with custom `baseURL` (`https://openrouter.ai/api/v1`, `https://api.groq.com/openai/v1`). `LocalProvider` uses `OpenAI` with `LOCAL_AI_BASE_URL` and `timeout: 600_000`. `GeminiProvider` uses `GoogleGenAI` (`gemini-2.5-flash` default). `AIProviderManager` orchestrates retries and fallback.
5. **Which files implement it?** `server/src/ai/*.ts`.
6. **How does it work internally?** Agents call `generateStructured(system, user, schema)`. `OpenRouterProvider` passes `response_format: { type: "json_schema", strict: true }` + `provider: { require_parameters: true }` and falls back to JSON-prompting + brace extraction on `400`/`404`. `GroqProvider` caps `maxInputTokens = 6500` to avoid `413` errors. `GeminiProvider` uses `responseMimeType: "application/json"` + `responseSchema`. All pass `AbortSignal` from `GuardedAIProvider`.
7. **Advantages:** Zero vendor lock-in; resilient to single-provider outages; strict `LOCAL` vs `CLOUD` isolation.
8. **Disadvantages:** Different providers honor JSON schemas differently (hence fallback parsers); cloud APIs introduce latency, non-determinism, and data privacy obligations.
9. **Alternatives:** LangChain / Vercel AI SDK, single-vendor SDK.
10. **Why chosen here:** A tiny 25-line `AIProvider` interface gives full control over `GuardedAIProvider` security enforcement, `AbortSignal` watchdog behavior, and OpenRouter/Groq quirks without bloated framework abstractions.
11. **Common Interview Questions:** _How do OpenRouter and Groq work with the `openai` npm package? Why does `LocalProvider` never fall back to `GeminiProvider`?_

#### 16. Prompt Engineering & Structured Outputs

1. **What is it?** Designing explicit system prompts, untrusted-data boundaries, JSON Schemas, and post-generation validators to constrain LLM output.
2. **Why is it needed?** Unconstrained LLMs hallucinate files, wrap JSON in markdown fences, return CommonJS in ESM projects, or obey prompt injections hidden in repo comments.
3. **What problem does it solve?** Forces machine-parseable JSON conforming to strict schemas (`additionalProperties: false`), injects repository module-system rules (`"type": "module"` -> ESM syntax), and prevents prompt-injected code from bypassing security rules.
4. **How is it used in RepoDoctor?** 5 system prompt templates (`server/src/prompts/*.ts`), 5 strict JSON schemas (`server/src/agents/*.schema.ts`), `UNTRUSTED_DATA_PREAMBLE` appended by `GuardedAIProvider`, nonce-delimited `wrapUntrustedContext` (`BEGIN/END UNTRUSTED REPOSITORY DATA: <16-hex-nonce>`), and ESM diagnostic replanning (`retry.replanner.ts`).
5. **Which files implement it?** `server/src/prompts/*.ts`, `server/src/agents/*.schema.ts`, `server/src/security/untrusted-context.ts`, `server/src/context/context.formatter.ts`, `server/src/repair/retry/retry.replanner.ts`.
6. **How does it work internally?** Random 8-byte hex nonce per prompt prevents repo comments containing literal `END UNTRUSTED REPOSITORY DATA` from closing the block early (and literal occurrences are rewritten to `UNTRUSTED-REPOSITORY-DATA (quoted)`). Then agents validate returned JSON paths and line bounds against `context.files`.
7. **Advantages:** Predictable typed responses; explicit grounding rules; strong mitigation against naive delimiter-escape prompt injections.
8. **Disadvantages:** Prompt rules are probabilistic—LLMs can still ignore instructions, requiring deterministic enforcement downstream (`patch-policy.ts`, `verification-gate.ts`).
9. **Alternatives:** Free-text markdown parsing, regex extraction, fine-tuned local models.
10. **Why chosen here:** Structured JSON schemas paired with deterministic post-validation cleanly bridge probabilistic LLMs and deterministic DB/Git/Docker pipelines.
11. **Common Interview Questions:** _Why generate a fresh random nonce in `wrapUntrustedContext`? What happens if an LLM ignores `UNTRUSTED_DATA_PREAMBLE` anyway?_

#### 17. Automated Testing Tools (`node:test`, Vitest, Playwright)

1. **What is it?** Node.js native test runner (`node:test` + `tsx`), Vitest + React Testing Library for UI component unit tests, and Playwright for browser end-to-end tests.
2. **Why is it needed?** Verifies security boundaries, database migrations, crash recovery, Docker isolation, React error/approval UI, and full browser auth flows automatically.
3. **What problem does it solve?** Prevents regressions in critical security invariants (consent gate, redaction, symlink escape, duplicate PR prevention, webhook outbox, schema drift) before code merges.
4. **How is it used in RepoDoctor?** `server/src/tests/*.test.ts` runs unit tests everywhere and real PostgreSQL/Redis/Docker integration tests when `TEST_DATABASE_ADMIN_URL`, `TEST_REDIS_URL`, and Docker are available (failing instead of skipping in CI via `REQUIRE_INTEGRATION_TESTS=true` and `REQUIRE_DOCKER_TESTS=true`). Client runs Vitest (`jsdom`) + Playwright Chromium.
5. **Which files implement it?** `server/src/tests/*.test.ts`, `server/src/tests/db.ts`, `client/src/__tests__/*.test.tsx`, `client/e2e/*.spec.ts`, `client/vitest.config.ts`, `client/playwright.config.ts`.
6. **How does it work internally?** `db.ts` creates an isolated temporary PostgreSQL database per test file (`CREATE DATABASE rd_<label>_<hex>`), applies all 19 SQL migrations transactionally, points `process.env.DATABASE_URL` to it via `@prisma/adapter-pg`, and drops it (`WITH (FORCE)`) in `test.after`.
7. **Advantages:** Zero Jest/Babel config on server (`node:test` + `tsx`); real DB/Redis/Docker integration fidelity; fast mocked Playwright UI tests in CI.
8. **Disadvantages:** Older `server/src/test-*.ts` scripts still exist alongside `src/tests/*.test.ts` (technical debt); no live GitHub OAuth E2E test (uses fake HTTP server + bare git repo in `publication.test.ts`).
9. **Alternatives:** Jest, Mocha, Supertest, Cypress.
10. **Why chosen here:** Built-in `node:test` runs native ESM + TypeScript smoothly via `tsx`, Vitest shares Vite's exact config, and Playwright automates headless Chromium cleanly in CI.
11. **Common Interview Questions:** _How do integration tests avoid colliding with your dev database or Redis? Why set `REQUIRE_INTEGRATION_TESTS=true` in CI?_

#### 18. CI/CD & Security Supply Chain (GitHub Actions, Trivy, `npm audit`, Dependabot, Nginx)

1. **What is it?** Automated build, test, security scanning, reverse proxy, and release pipelines.
2. **Why is it needed?** Enforces tests, migration integrity, dependency security, and container scanning on every PR and release, and serves the React SPA safely behind one port.
3. **What problem does it solve?** Stops broken migrations, leaked secrets, vulnerable packages, or unpinned supply-chain actions from shipping.
4. **How is it used in RepoDoctor?**
   - `ci.yml`: 7 jobs (`server`, `integration` with Postgres 16 + Redis 7 + Docker, `migrations` with `prisma migrate diff`, `client` with ESLint + Vitest + Vite build + Playwright, `dependency-audit` running `npm audit --omit=dev --audit-level=high`, `trivy-fs`, and `images` scanning both Docker images).
   - `deploy.yml`: manual `workflow_dispatch` validating SemVer input safely through `env` (preventing script injection), running all tests first, scanning images with Trivy before login/push to `ghcr.io`, requiring `production` GitHub environment approval.
   - All third-party GitHub Actions are pinned to 40-char commit SHAs verified in `docs/ACTIONS_PINS.md` (enforced by `workflows.test.ts`!).
   - `client/nginx.conf` serves static files on unprivileged port `8080`, proxies `/api/` and `/socket.io/` (`Upgrade`), and rewrites unknown paths to `/index.html`.
5. **Which files implement it?** `.github/workflows/ci.yml`, `.github/workflows/deploy.yml`, `.github/dependabot.yml`, `docs/ACTIONS_PINS.md`, `server/src/tests/workflows.test.ts`, `client/nginx.conf`.
6. **How does it work internally?** GitHub Actions provisions `ubuntu-latest` / `ubuntu-24.04` runners and service containers; Trivy scans filesystems/images for `HIGH`/`CRITICAL` CVEs with fixes (`exit-code: "1"`).
7. **Advantages:** Full commit-SHA action pinning prevents tag-hijack supply-chain attacks; schema drift check catches unmigrated edits; release pipeline never auto-deploys blindly.
8. **Disadvantages:** `deploy.yml` stops at pushing images to GHCR (host rollout is manual); `nginx.conf` lacks TLS and Content-Security-Policy headers (expects an upstream TLS proxy in production).
9. **Alternatives:** GitLab CI, Jenkins, Caddy/Traefik instead of Nginx.
10. **Why chosen here:** Native integration with GitHub repos, free Linux+Docker runners, and industry-standard Trivy + Dependabot security posture.
11. **Common Interview Questions:** _Why pin GitHub Actions to a 40-character SHA instead of `@v4`? How does `deploy.yml` prevent GitHub Actions script injection on `inputs.version`?_

---

### 2.3 Key Technology Comparisons for Interviews

| Comparison                                       | Concept Difference                                                                                                                                                                  | RepoDoctor's Choice & Actual Justification                                                                                                                                                                                                                                           |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **SQL vs NoSQL**                                 | SQL uses fixed schemas, foreign keys, joins, and multi-row ACID transactions. NoSQL stores schema-less documents/key-values optimized for horizontal sharding or flexible payloads. | **SQL (PostgreSQL)** with JSON columns where shapes vary (`snapshot`, `changes`, `embedding`). User -> Repo -> Analysis -> Findings -> RepairJob requires strict foreign keys, cascade deletes, and unique constraints (`PullRequest(analysisId, findingId)`).                       |
| **PostgreSQL vs MongoDB**                        | PostgreSQL enforces relational integrity, CAS updates, and PL/pgSQL triggers alongside `JSONB`. MongoDB is document-first.                                                          | **PostgreSQL** (`README.md` explicitly notes MongoDB was in an early plan and was NOT used). Needed transactional outbox (`WebhookDelivery` + `WebhookScanOutbox`), atomic approval transitions, and append-only audit triggers.                                                     |
| **Prisma vs Raw SQL**                            | Prisma provides typed models and declarative migrations. Raw SQL offers full query power and zero abstraction overhead.                                                             | **Prisma ORM** for 99% of CRUD/transactions/cursor pagination, paired with **hand-authored SQL migrations** for PL/pgSQL triggers (`repodoctor_audit_append_only`) and `$queryRaw` for readiness ping (`SELECT 1`).                                                                  |
| **Redis vs PostgreSQL**                          | Redis is an in-memory data-structure store (fast volatile/AOF state, Pub/Sub, Streams). PostgreSQL is durable relational disk storage.                                              | **Both, with clear roles:** Redis powers BullMQ job queues and real-time `QueueEvents`. PostgreSQL is the durable source of truth (if Redis is wiped, webhook outbox and `recoverStaleRepairJobs` rebuild queue work).                                                               |
| **BullMQ vs Synchronous Execution**              | Synchronous execution blocks the HTTP request until completion. BullMQ enqueues jobs and returns `202` immediately to background workers.                                           | **BullMQ** (`repository-scan`, `autonomous-repair`, `repair-publish`). Cloning, 3 LLM calls, `npm ci`, and Docker tests take minutes and would time out HTTP proxies/browsers.                                                                                                       |
| **REST API vs WebSocket**                        | REST is stateless request/response. WebSocket maintains a persistent full-duplex connection.                                                                                        | **Hybrid:** REST for mutations/queries/fallback job status (`GET /jobs/:jobId`), **Socket.IO** for live push (`scan:*`, `repair:*` scoped to `user:<id>` rooms).                                                                                                                     |
| **JWT vs Session-Based Auth**                    | JWT is self-contained and verified cryptographically via secret. Sessions store an opaque ID in Redis/DB looked up on every request.                                                | **JWT** (`Authorization: Bearer`) for API and Socket.IO handshake (stateless, easy across services). Trade-off: no instant server-side logout/revocation before `exp`. Note: GitHub OAuth state uses a signed **cookie** to bind browser redirects.                                  |
| **Docker Container vs VM**                       | Containers share the host OS kernel via namespaces/cgroups. VMs emulate hardware and run a full guest OS kernel.                                                                    | **Docker containers** (`node:22-bookworm-slim`) for sub-second ephemeral test sandboxes with strict flags + optional `runsc` (gVisor). Because containers share the host kernel, `repair-worker` is isolated onto its own dedicated VM host in production (`docs/DEPLOYMENT.md`).    |
| **OAuth vs API Tokens (PATs)**                   | OAuth uses delegated redirect consent with app-managed client secrets and revocable tokens. PATs are manually pasted user secrets.                                                  | **GitHub OAuth** (`public_repo` or `repo`) so users never paste raw PATs into UI forms; tokens are encrypted at rest with AES-256-GCM.                                                                                                                                               |
| **Unit Testing vs Integration Testing**          | Unit tests isolate pure functions with in-memory fakes/mocks. Integration tests exercise real PostgreSQL, Redis, git, and Docker containers.                                        | **Both in `server/src/tests/`:** Pure policy tests (`consent`, `redaction`, `patch-command`, `verification-gate`) run anywhere; `db-lifecycle`, `migration-upgrade`, `publication`, `webhook-integration`, and `docker-isolation` run against real services and are mandatory in CI. |
| **AI Analysis vs Deterministic Static Analysis** | AI models reason semantically across code and draft patches, but hallucinate and vary across runs. Static analyzers follow fixed rules with predictable output.                     | **Hybrid:** Bug/Security agents provide LLM semantic reasoning; `static-security-scanner.ts` adds 6 deterministic rules; `risk.calculator.ts` computes risk deterministically; `verification-gate.ts` enforces Docker `exitCode === 0` deterministically.                            |

---
