# RepoDoctor Product Direction & Engineering Roadmap

> **Purpose:** This document is the durable product and engineering brief for future work on RepoDoctor. Read it before proposing architecture changes, writing implementation prompts, or expanding scope. It records the agreed direction and the decisions that should remain stable unless the owner explicitly changes them.

**Repository:** `Amiya-Krishna/RepoDoctor`  
**Product direction:** GitHub-native, event-driven, continuously operating security remediation  
**Document status:** Product direction and roadmap; not a claim that every capability below is already implemented.

---

## 1. Executive decision

RepoDoctor should evolve from a primarily user-initiated repository analysis experience into a **GitHub-native security remediation engine**.

A developer should not need to repeatedly open a separate website, fetch a repository, click Scan, inspect findings, and manually initiate every repair. The normal developer workflow should remain inside GitHub:

1. A developer pushes code or opens/updates a pull request.
2. GitHub sends an authenticated event to RepoDoctor.
3. RepoDoctor schedules the appropriate scan automatically, subject to repository-owner configuration and privacy consent.
4. Security scanners run concurrently and produce normalized findings.
5. A risk engine prioritizes actionable issues.
6. AI may propose a patch in an isolated workspace.
7. Independent tests and security rescanning validate the proposed change.
8. Only a verified, policy-compliant patch may be published to a dedicated bot branch and opened as a pull request.
9. A human reviews and merges through the repository's normal protection rules. RepoDoctor does not merge.

**Core product promise:** continuously detect selected security risks, safely remediate eligible findings, independently verify the result, and present an evidence-backed PR with minimal developer intervention.

This is not a promise to fix every vulnerability or to guarantee that passing tests proves correctness.

## 2. Product positioning and user experience

### Primary experience: GitHub-native automation

GitHub is the primary entry point and action surface. RepoDoctor should integrate with repository events and PR workflows instead of requiring developers to initiate every scan from its dashboard.

### Secondary experience: RepoDoctor dashboard

Keep the dashboard, but position it as the control center for:

- Connecting and configuring repositories and scan policies.
- Explicitly enabling/disabling automatic scans and AI processing.
- Reviewing findings, severity, evidence, history, and remediation status.
- Viewing scan/repair progress, failed verification, and generated PRs.
- Running a one-time baseline audit or targeted manual rescan.
- Managing privacy, retention, approvals, and audit history.
- Understanding repository-level trends and benchmark metrics.

The dashboard is useful; it should not be the required trigger for routine scans.

### User-configurable automation

Automatic processing must be opt-in per repository and respect the owner's AI/data-processing consent and privacy mode. A repository with automatic scanning disabled, or AI processing disallowed, must not silently enter an AI remediation workflow.

## 3. Target event-driven workflow

### Event sources

| Trigger | Expected behavior |
|---|---|
| Push to a branch | Queue an incremental scan for the exact pushed commit; use changed files and dependency impact to prioritize work. |
| Pull request opened or synchronized | Analyze the PR diff and relevant surrounding context; publish findings/check status and consider safe remediation. |
| Scheduled scan | Run a full repository baseline/deep scan to catch issues outside recent diffs. |
| New relevant vulnerability advisory | Re-evaluate affected dependency manifests/lockfiles and repositories where feasible. |
| Manual dashboard request | Support full baseline audits and targeted rescans without making this the normal workflow. |

Avoid running an expensive full scan for every small push when an incremental scan is sufficient. Define clear fallback rules: if changed-file/dependency impact cannot be resolved safely, run a broader scan or mark the result inconclusive rather than silently skipping relevant coverage.

### Event and job correctness

- Verify webhook signatures and reject replays.
- Treat the delivery ID and repository/commit/event identity as idempotency inputs.
- Bind every scan, finding snapshot, repair attempt, verification result, and PR to immutable commit SHA values.
- Prevent stale jobs from publishing after a newer commit supersedes their source.
- Coalesce or cancel superseded queued work where safe.
- Apply per-repository concurrency limits and global worker limits.
- Make queue recovery durable; Redis/BullMQ is orchestration, not the sole source of truth.
- Make retries bounded, observable, and safe to repeat.

## 4. Security detection strategy

Use deterministic, purpose-built scanners as the evidence source. Use AI for contextual explanation and remediation assistance, not as the only authority that a vulnerability exists.

Initial scanner set:

| Area | Candidate tool | Responsibility |
|---|---|---|
| SAST / source-code patterns | Semgrep | Detect supported insecure code patterns and rule-based weaknesses. |
| SCA / dependencies | OSV-Scanner | Identify known vulnerabilities in supported dependency manifests and lockfiles. |
| Secrets | Gitleaks | Detect likely credentials and secrets committed to repository history/content according to configured scope. |

These are proposed integrations, not a statement that all three are currently wired into the product. Confirm license, supported languages, execution model, version pinning, resource limits, and output formats before implementation.

### Unified finding model

Normalize scanner output into a stable internal schema. At minimum consider:

- Repository identity and immutable commit SHA.
- Scanner name, scanner version, rule/advisory ID.
- Finding type/category, severity, confidence, and risk score.
- File path and line/range where applicable.
- Package name, installed version, fixed version, and manifest/lockfile where applicable.
- CWE/CVE/OSV identifiers where available.
- Sanitized evidence and concise explanation.
- Stable fingerprint for deduplication across scans.
- First-seen, last-seen, and lifecycle status.
- Whether the finding is scanner-confirmed, AI-suggested, suppressed, accepted, fixed, or regressed.

Do not mix AI-generated hypotheses with deterministic scanner-confirmed findings. Preserve provenance so users can see exactly why an item exists.

### Finding intelligence

- Deduplicate equivalent findings across scanners and repeated scans.
- Preserve per-scanner evidence under a canonical finding.
- Track finding lifecycle across commits.
- Distinguish new, existing, fixed, regressed, suppressed, and accepted-risk findings.
- Prioritize by severity plus context (reachability/exploitability where evidence exists, asset criticality, exposure, and fix availability). Do not invent exploitability evidence.
- Make suppression explicit, scoped, attributable, and auditable.

## 5. Autonomous remediation workflow

Only eligible findings should enter automatic remediation. Some findings (for example leaked credentials) may require secret rotation and human action rather than an automated code patch.

For an eligible finding:

1. Create a disposable workspace from the exact source commit.
2. Re-check repository ownership, policy, permissions, and the source SHA.
3. Supply the AI with minimal relevant context and clearly delimited untrusted repository content.
4. Generate a proposed patch; never trust model output directly.
5. Validate patch paths, size, file types, secrets, dangerous changes, and allowed commands.
6. Apply the patch only inside the disposable workspace.
7. Install dependencies only under a strict registry/lockfile policy and resource limits.
8. Run allow-listed tests and relevant checks in an isolated sandbox.
9. Run the relevant deterministic security scanners again against the patched snapshot.
10. Compare before/after findings and detect regressions or newly introduced issues.
11. Persist evidence and a clear pass/fail/inconclusive reason.
12. Re-check that the base/source commit is still current before publication.
13. Publish only to a dedicated RepoDoctor branch and open a PR if every mandatory gate passes.

Never modify the developer's local working tree. Never execute repository scripts with ambient credentials or unrestricted network access.

## 6. Independent verification and PR publication contract

**This is the core trust differentiator.** An AI statement that a fix is complete is not sufficient evidence.

A PR may be created only if all applicable hard gates pass:

- The repair is based on the recorded source commit and expected base.
- Patch policy and path/secret checks pass.
- Required sandbox execution completed without timeout or infrastructure error.
- Required test command(s) exit successfully (exit code 0).
- Required regression checks pass.
- The original targeted finding is absent in the post-fix scan, or an explicit, reviewable rule explains why that check is not applicable.
- No disallowed new security finding is introduced; policy defines how unrelated pre-existing findings are treated.
- Verification evidence is persisted and linked to the exact resulting commit/patch.
- The source/base has not become stale; if it has, rebase/re-run verification or stop.
- Repository permissions and owner policy permit PR creation.

AI confidence may be retained as supporting metadata, but it must never override a failed hard gate. A timeout, missing evidence, scanner failure, or ambiguous result must be FAILED/INCONCLUSIVE, not VERIFIED.

### PR safety rules

- Create a separate bot-owned branch with a predictable, collision-safe name.
- Never push directly to the default branch or the developer's source branch.
- Never force-push, merge, or bypass branch protection.
- Open a PR only after verification and any configured owner approval requirements.
- Include the finding(s), root cause, files changed, scanner evidence, tests run, post-fix scan result, limitations, and exact source/base/result SHAs in the PR description or linked evidence.
- Make publication idempotent; retries must not create duplicate PRs.
- If the source changes after verification, do not publish a stale patch.
- Human review and merge remain with the repository owner and GitHub branch-protection rules.

The current repository documentation describes owner approval before publication and a fresh-clone re-test before PR creation. Preserve and strengthen this safety model; do not silently remove the approval step in pursuit of full autonomy. Any future unattended-publication mode must be an explicit per-repository opt-in with strict policy gates and auditability.

## 7. Differentiation versus Codex and native GitHub security

Do not position RepoDoctor as a generic AI coding assistant or claim that Codex/GitHub cannot review code, detect vulnerabilities, suggest fixes, or create PRs. Those capabilities exist in the ecosystem and will continue to evolve.

RepoDoctor's intended differentiation is the **integrated, policy-driven security remediation lifecycle**:

1. Multi-scanner orchestration across source code, dependencies, and secrets.
2. A normalized, deduplicated, provenance-preserving finding model.
3. Commit-aware incremental and scheduled scanning with durable event processing.
4. Risk-based remediation prioritization across a repository.
5. Isolated, policy-constrained repair execution.
6. Independent post-fix security rescanning and regression verification.
7. Evidence-bound PR publication with stale-commit and duplicate-publication protection.
8. Repository-level audit history, configurable policies, and measurable remediation outcomes.

The differentiator is not “AI writes a patch.” It is “the system can explain what it detected, show evidence, constrain how it changes code, independently test whether the issue is gone, and refuse publication when it cannot prove the required conditions.”

Keep this positioning honest. Validate actual competitive capabilities before making comparative marketing claims.

## 8. Existing architecture: preserve and verify before rewriting

Repository documentation currently describes these building blocks:

- React/TypeScript dashboard.
- Node.js/Express API.
- PostgreSQL/Prisma persistence.
- Redis/BullMQ queues and workers.
- GitHub OAuth, REST integration, and signed webhook handling.
- Repository ingestion and analysis.
- AI provider abstraction and guarded model calls.
- Deterministic risk scoring and static security checks.
- Disposable repair workspaces and Docker-based test execution.
- Verification gate, owner approval, and PR publication flow.
- Audit events, privacy/consent controls, and operational lifecycle handling.

Treat this as the documented architecture, not independent proof that every path works in production. Before implementing a roadmap item:

1. Inspect the current code, migrations, tests, and configuration.
2. Reconcile README, architecture, operations/security, and deployment docs.
3. Identify the existing code path and extend it rather than duplicating services.
4. Add tests for success, failure, retries, stale events, duplicate events, and permission boundaries.
5. Run relevant tests and report skipped infrastructure-dependent tests explicitly.
6. Update docs to match verified behavior.

Do not perform a broad rewrite just to match a new diagram.

## 9. Prioritized roadmap

### Phase 0 — Baseline and architecture truth

- Audit current webhook-to-queue-to-scan behavior.
- Confirm whether push and PR events already enqueue automatic scans and under what opt-in/privacy settings.
- Confirm whether scheduled scanning exists and how it is persisted/recovered.
- Confirm current scanner coverage and output persistence.
- Verify exact behavior of verification gate, owner approval, fresh-clone re-test, and PR publication.
- Reconcile documentation contradictions and publish a capability matrix: Implemented / Partial / Planned / Tested in real infrastructure.

**Exit criteria:** a reproducible map of actual behavior, gaps, and tests; no feature is called implemented based only on documentation.

### Phase 1 — Reliable detection pipeline

- Integrate and pin Semgrep, OSV-Scanner, and Gitleaks (subject to feasibility and license review).
- Run scanner jobs concurrently with bounded CPU/memory/time and isolated file access.
- Normalize outputs into the unified finding model.
- Add stable fingerprints, deduplication, lifecycle tracking, and scanner provenance.
- Add commit-aware incremental scanning with safe full-scan fallback.
- Add integration fixtures containing known positive and negative cases.

**Exit criteria:** repeatable scanner results, deduplicated findings, useful evidence, measured precision/false-positive behavior, and no silent scanner failures.

### Phase 2 — Verified remediation

- Map supported finding types to safe remediation strategies.
- Improve contextual patch generation without expanding untrusted input unnecessarily.
- Enforce isolated execution, dependency policy, patch validation, and command allow-listing.
- Require successful test exit status and no timeout.
- Run post-fix scans and compare finding fingerprints.
- Add regression detection and evidence persistence.
- Add stale-source and exact-commit publication guards.

**Exit criteria:** a repair cannot reach PR publication unless all mandatory independent gates pass; failed/inconclusive attempts never publish.

### Phase 3 — GitHub-native product experience

- Make push/PR event automation the default opt-in workflow.
- Add scheduled full scans and advisory-triggered dependency re-evaluation where supported.
- Publish actionable PR checks/status and evidence links.
- Create verified-only bot branches and PRs idempotently.
- Keep dashboard for policy, consent, findings, history, approvals, and manual audits.
- Add clear notification and failure-recovery paths.

**Exit criteria:** a developer can connect/configure a repository once, push code, and receive a useful scan result without manually initiating each scan; safe verified fixes can produce reviewable PRs.

### Phase 4 — Evidence, benchmarks, and scale

- Build a benchmark corpus of vulnerable, non-vulnerable, and regression fixtures.
- Track precision, recall where measurable, false-positive rate, fix success rate, regression rate, PR acceptance rate, and mean time to remediation.
- Track scanner latency, queue wait time, cost per scan/repair, retries, and failure reasons.
- Add repository-level trend reports and policy configuration.
- Use benchmark evidence to decide which languages and vulnerability classes to support next.

**Exit criteria:** publish reproducible benchmark methodology and measured results; do not make unsupported accuracy or “autonomous” claims.

## 10. MVP scope and non-goals

### MVP priorities

1. Reliable GitHub push/PR event ingestion and idempotent queueing.
2. Three focused scanner integrations (SAST, SCA, secrets).
3. Unified finding schema, fingerprints, and risk prioritization.
4. Isolated remediation for a deliberately limited set of supported finding types.
5. Independent tests + post-fix rescan + hard verification gates.
6. Verified-only bot branch and PR with evidence.
7. Dashboard for configuration, findings, history, approvals, and manual audits.
8. Integration tests and a small public benchmark/demo.

### Explicit non-goals until evidence justifies them

- Do not rewrite the application into microservices.
- Do not add Kubernetes merely for resume value.
- Do not build many agents or integrate a large number of scanners at once.
- Do not prioritize UI redesign over correctness and verification.
- Do not auto-merge PRs or bypass repository protections.
- Do not claim complete security coverage or guaranteed fixes.
- Do not support every language/framework in the first release.
- Do not make AI-generated findings indistinguishable from scanner-confirmed findings.
- Do not expand to broad code-quality automation before the security workflow is reliable.

## 11. Success metrics

Measure these from real runs and label the dataset and methodology:

- Scanner precision and false-positive rate by scanner/rule category.
- Recall only where the benchmark ground truth supports a meaningful calculation.
- Finding deduplication rate and duplicate-alert rate.
- Percentage of eligible findings for which a patch is proposed.
- Verified fix rate among attempted repairs.
- Regression rate and newly introduced finding rate.
- PR creation success rate and duplicate PR rate.
- PR acceptance/merge rate (as an observed user outcome, not a quality guarantee).
- Mean time from push to scan result and from finding to verified PR.
- Queue latency, worker failure rate, retry rate, and cost per scan/repair.
- Percentage of repairs blocked by hard verification gates.

A benchmark result must include fixture version, scanner versions/configuration, sample size, and failure handling. Never report only successful cases.

## 12. Engineering and security principles

- **Evidence over assertion:** scanner output, test logs, exit codes, and commit hashes are the basis for decisions.
- **Fail closed:** missing or ambiguous evidence blocks publication.
- **Least privilege:** minimum GitHub permissions; prefer a GitHub App with per-repository permissions as the product matures.
- **Privacy by design:** explicit consent, data minimization, secret redaction, retention controls, and transparent AI-processing modes.
- **Untrusted input:** repository files, scripts, issue text, dependency metadata, and model output are untrusted.
- **Sandbox isolation:** no ambient credentials in test containers; strict network, filesystem, process, and resource controls.
- **Immutable provenance:** bind findings and verification evidence to exact commits and scanner/tool versions.
- **Human control:** repository owners control automation, approvals, and merges.
- **Operational resilience:** idempotency, durable state, bounded retries, recovery loops, and actionable observability.
- **Honest status:** distinguish implemented, partially implemented, planned, and verified in real infrastructure.

## 13. Rules for future AI-assisted development sessions

When this file is supplied in a future conversation, use it as the product-direction brief. Then:

1. Inspect the current repository state and the latest main branch before writing implementation prompts.
2. Read this document plus the current README, architecture, operations/security, and deployment docs.
3. Determine the exact current phase and identify the smallest high-value next milestone.
4. Avoid re-researching the product thesis unless competitive capabilities or technology choices need fresh validation.
5. Do not assume the code still matches this document; verify implementation and tests.
6. Propose a scoped change with acceptance criteria, test plan, and rollback/security considerations.
7. Preserve the core rules: GitHub-native events, deterministic scanner evidence, isolated fixes, independent verification, and verified-only PRs.
8. Report what changed, what was tested, what was not tested, and any remaining gaps.
9. Do not merge changes unless the owner explicitly asks.

**Default next task:** audit the current implementation against Phase 0 and produce a concise, code-referenced gap matrix before making major architectural changes.

---

## 14. One-sentence product definition

**RepoDoctor is a GitHub-native security remediation platform that continuously scans repository changes, prioritizes evidence-backed risks, proposes fixes in isolated environments, independently verifies those fixes, and opens safe, reviewable pull requests only when policy gates pass.**
