# Orchestration — How OtoGPT Moves from Idea to Production

This document defines the human + AI operating model for shipping OtoGPT features safely on a live production app (iOS + Android). It is **tool-agnostic**: any role can be run in Claude Code, Codex, Cursor, Gemini, or ChatGPT using the prompts in `prompts/` or the Claude Code subagents in `.claude/agents/`.

Read `AGENTS.md`, `docs/glossary.md`, and `docs/guardrails.md` before starting any role.

---

## 1. Roles

| Role | Who / Tool | Inputs | Outputs | Allowed actions | Forbidden actions |
| --- | --- | --- | --- | --- | --- |
| **Product Owner (PO)** | Human | User feedback, business goals, `spec.md`, `tasks.md`, staging builds | Approved `spec.md`, approved `tasks.md`, staging sign-off, product answers | Approve specs/plans, answer Open questions, accept staging, prioritize backlog | Bypassing CI/review on live code, committing untested hotfixes directly to `main` |
| **Spec agent** | Played by the planner agent (`.claude/agents/planner.md`, `prompts/plan-feature.md`); no separate file. Any AI tool (Claude Code, Codex, Cursor, Gemini) | PO idea/brief, `AGENTS.md`, `docs/glossary.md`, `docs/app-map.md` | Draft `docs/features/<feature>/spec.md` (flows, B2C/B2B rules, copy, edge cases, open questions) | Read docs/code, draft spec, list open questions | Writing product code, inventing pricing/legal/policy decisions, approving its own spec |
| **Planner agent** | Any AI tool (`.claude/agents/planner.md`, `prompts/plan-feature.md`) | Approved `spec.md`, `AGENTS.md`, `docs/architecture.md`, `docs/guardrails.md` | `docs/features/<feature>/tasks.md` (ordered tasks `MR-01`, `MR-02`…, dependencies, contracts, acceptance checks) | Read docs/code, propose API contracts (frozen by the contract task, e.g. MR-02), split work into 1-PR tasks | Editing product code, creating migrations, starting implementation before PO approval |
| **api-builder** | Any AI tool (`.claude/agents/api-builder.md`, `prompts/build-task.md`) | Single task from `tasks.md`, `spec.md`, `AGENTS.md`, `docs/guardrails.md` | Feature branch `feat/<task-id>-<slug>`, .NET 9 code + EF Core migrations + xUnit tests, PR with Evidence | Edit `api/` files, run `dotnet build`/`dotnet test`, open Draft/Ready PR | Touching `mobile/` or `admin/`, merging PRs, applying migrations to prod, exposing secrets, bypassing Clean Architecture/CQRS |
| **mobile-builder** | Any AI tool (`.claude/agents/mobile-builder.md`, `prompts/build-task.md`) | Single task from `tasks.md`, merged API contract, `spec.md`, `docs/glossary.md` | Feature branch `feat/<task-id>-<slug>`, Flutter/Riverpod/go_router code + widget/provider tests, PR with Evidence | Edit `mobile/` files, run `flutter analyze`/`flutter test`, open PR | Querying Supabase tables/Storage/Edge Functions directly, calling OpenRouter from Flutter, editing `api/` or `admin/`, submitting to stores |
| **admin-builder** | Any AI tool (`.claude/agents/admin-builder.md`, `prompts/build-task.md`) | Single task from `tasks.md`, merged API contract, `spec.md`, `AGENTS.md` | Feature branch `feat/<task-id>-<slug>`, React 19 + TS code + tests, PR with Evidence | Edit `admin/` files, run typecheck/lint/tests, open PR | Querying Supabase directly, calling OpenRouter from React, editing `api/` or `mobile/`, merging PRs |
| **Reviewer agent** | Any AI tool (`.claude/agents/reviewer.md`, `prompts/review-pr.md`) | PR diff, `tasks.md`, `spec.md`, `AGENTS.md`, `docs/guardrails.md`, CI/Sonar results | Structured review comment (`file:line`, severity, fix) + verdict (`APPROVE_FOR_HUMAN` or `CHANGES_REQUESTED`) | Read code/diffs/logs, post review comments, flag human approval gates | Editing code directly, approving/merging PRs on GitHub, waiving failing CI/Sonar gates |
| **QA / Test agent** | Any AI tool (`.claude/agents/qa.md`, `prompts/write-tests.md`) | Task acceptance criteria, PR branch, `spec.md`, `AGENTS.md` | Unit/integration/widget tests on the branch + Evidence block (commands + pass/fail results) | Write and run tests, report defects with repro steps | Weakening/skipping tests to make CI green, changing business requirements, testing against prod data |
| **Release** | Human only (PO / Tech Lead) | Merged PRs, green staging build, Sentry health, release checklist | Production deploy (API/Admin), EF Core prod migration run, App Store / Google Play submission | Merge to `main`, run prod migrations, deploy prod, submit store builds, rollback; enable feature flags in production (e.g. MR-14 flag rollout is prepared by api-builder, enabled in production by a human) | — (must still honor CI, Sonar, and staging verification) |

---

## 2. Delivery Pipeline

```mermaid
flowchart TD
    A["Idea / Problem Statement"] --> B["Spec Agent: Draft spec.md"]
    B --> C{"PO Approval Gate: Spec Sign-Off"}
    C -- "Revisions needed" --> B
    C -- "Approved" --> D["Planner Agent: Write tasks.md"]
    D --> E{"PO Approval Gate: Task Plan Sign-Off"}
    E -- "Revisions needed" --> D
    E -- "Approved" --> F["Per Task: Builder Agent (Branch + Code + Tests + PR)"]
    F --> G["Automated Checks (GitHub Actions, Tests, SonarQube Cloud)"]
    G -- "Fail (attempt <= 3)" --> F
    G -- "Fail (> 3 attempts)" --> ESC["Escalate to Human (Draft PR + Open Questions)"]
    G -- "Pass" --> H["QA Agent: Verify Acceptance Tests & Evidence"]
    H --> I["Reviewer Agent: Code & Guardrail Review"]
    I -- "Changes requested (round <= 3)" --> F
    I -- "Unresolved after 3 rounds" --> ESC
    I -- "APPROVE_FOR_HUMAN" --> J{"Human Review & Approval Gates + Merge to main"}
    J -- "Changes requested" --> F
    J -- "Merged" --> K["Deploy to Staging + Sentry Check"]
    K --> L{"PO Staging Acceptance"}
    L -- "Bug / Gap found" --> F
    L -- "Accepted" --> M["Human Only: Production Release & Store Submission"]
```

---

## 3. Human Approval Gates

AI agents **never** self-approve or cross these gates. If a task triggers a sensitive gate, the builder and reviewer must explicitly label it in the PR description.

In `tasks.md`, "Human approval needed? = yes" means the task triggers at least one gate flag (`DB_MIGRATION`, `AUTH`, `PII`, `PUSH`); the reason in brackets names it, and the PR's **Human Gates Triggered** section must list it.

| Gate | Trigger / When | Approver | Why it exists |
| --- | --- | --- | --- |
| **Spec sign-off** | Before task breakdown begins (`docs/features/<feature>/spec.md`) | Product Owner | Prevents building the wrong product, copy, or B2C/B2B behavior. |
| **Task plan sign-off** | Before any code branch is opened (`docs/features/<feature>/tasks.md`) | Product Owner (+ Tech Lead if architectural) | Validates scope, dependency order, API contract boundaries, and parallelization safety. |
| **Any DB migration** | Any EF Core migration or PostgreSQL schema/index change | Tech Lead / Human Engineer | Live production database; bad migrations cause downtime, locks, or data loss. |
| **Auth, payments, PII, or push to real users** | Any change touching Supabase JWT validation, B2B plate auth, billing/entitlements, personal/vehicle PII, or FCM push delivery | PO + Tech Lead | High blast radius: security, KVKK/privacy compliance, financial accuracy, or spamming live users. |
| **Merge to `main`** | Every PR, even after AI `APPROVE_FOR_HUMAN` and green CI | Human Reviewer / Tech Lead | Human accountability for every line entering the release branch. |
| **Production release** | Deploying API/Admin to prod or running prod DB migrations | Release Owner (Human) | Live app with paying B2C/B2B users; requires timing, Sentry monitoring, and rollback readiness. |
| **Store submission** | App Store (iOS) and Google Play (Android) builds/releases | Release Owner / PO (Human) | Store policy compliance, review metadata, phased rollout control, and irreversible mobile binaries. |

---

## 4. Handoff Contract

Every stage must leave a self-contained artifact so the next agent (or human) can start **cold** with zero chat history.

| Stage | Required Artifact | Must Contain |
| --- | --- | --- |
| **Spec** | `docs/features/<feature>/spec.md` | Goal, user types (B2C / B2B / Station), user flows, Turkish UI copy, edge cases, non-goals, PO sign-off status/date. |
| **Plan** | `docs/features/<feature>/tasks.md` | Task IDs (e.g., `MR-01`, `MR-02`), layer (`api` / `mobile` / `admin`), dependencies, API contract summary, acceptance criteria, gate flags (`DB_MIGRATION`, `PUSH`, `AUTH`, etc.). |
| **Build** | Branch `feat/<task-id>-<slug>` + PR | PR description with: **Summary**, **Task link** (`tasks.md#<ID>`), **Changes**, **Human Gates Triggered**, **Open questions** (or `None`), and **Evidence** block (exact commands run + pass/fail output). |
| **Automated Checks** | GitHub Actions + SonarQube Cloud status on PR | Green build, passing unit/integration/widget tests, SonarQube Quality Gate passed (no new Critical/Blocker issues, coverage met). |
| **QA / Test** | Test commits on the PR branch + PR comment | Tests mapped to task acceptance criteria + **Evidence** block with commands run, test counts, and edge cases verified. |
| **AI Review** | PR review comment | Verdict (`APPROVE_FOR_HUMAN` or `CHANGES_REQUESTED`), concrete findings with `file:line` and severity, architecture & guardrail checklist confirmation. |
| **Human Merge & Release** | Merged PR + Staging deploy + Release note | Human approval on PR, staging verification note (including Sentry clean check), PO acceptance, and human-triggered prod release/store tag. |

---

## 5. Parallelism Rules

1. **One task = one branch = one PR.** Never bundle multiple task IDs into one PR.
2. **Contract-first sequencing:**
   - Tasks that define the **data model, EF Core migration, and API contract** (e.g., `MR-01`, `MR-02` in `docs/features/maintenance-reminders/tasks.md`) run first and merge to `main`.
   - Once the API contract is merged, **cross-layer tasks run in parallel**:
     - `mobile-builder` (Flutter UI, Riverpod providers, `go_router` deep links)
     - `admin-builder` (React 19 admin views)
     - Independent `api-builder` tasks (e.g., background reminder job, FCM notification integration) — provided they do not edit the same files or migrations.
3. **No overlapping file ownership:** Two builder agents must never work on the same branch or modify the same EF Core migration / DbContext snapshot concurrently. If two API tasks touch the same migration chain, serialize them via `Depends on` in `tasks.md`.
4. **Dependency check before starting:** A builder must verify every task listed in `Depends on` is merged into `main` before creating its branch.
5. **Review round cap = 3:** A PR gets at most **3 rounds** of Builder ↔ Reviewer/CI iteration. If unresolved after round 3, stop automated loops and escalate to a human.

---

## 6. Failure Handling & Escalation

- **Blocked or unsure on product behavior** (missing copy, unclear B2B fleet driver permission, ambiguous edge case):
  1. Do **not** guess or invent requirements.
  2. Write concrete questions under **Open questions** in the PR description (using a Draft PR if code is partial).
  3. Mark the PR as Draft / Blocked and **stop**.
- **Conflict between a task prompt and `AGENTS.md` / `docs/guardrails.md`** (e.g., a task asks Flutter to query Supabase directly):
  1. `AGENTS.md` and `docs/guardrails.md` win.
  2. Stop immediately and record the conflict in **Open questions** for the PO/Tech Lead.
- **Unmet dependency:** Do not mock around an unmerged prerequisite task unless `tasks.md` explicitly authorizes contract-stubbed parallel work. Otherwise stop and report which task ID is still unmerged.
- **Failing CI / tests after 3 fix attempts:** Stop, summarize the root cause and failing command output in the PR's **Evidence** block, and escalate to a human engineer. Never weaken assertions, add arbitrary sleeps, or skip tests to turn CI green.

---

## Assumptions

- Product source code (`api/`, `mobile/`, `admin/`) lives in separate OtoGPT repositories outside this workspace; agents reference this workspace for specs, tasks, and rules, and open branches/PRs in the target product repo(s).
- GitHub Actions, SonarQube Cloud, and Sentry are already configured on the product repositories and enforce required status checks on `main`.
- Branch naming uses lowercase task IDs (`feat/mr-01-<short-slug>`) for git/CI compatibility while referencing uppercase IDs (`MR-01`) in docs and PR titles.
