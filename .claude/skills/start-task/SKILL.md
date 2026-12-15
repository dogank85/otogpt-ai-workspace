---
name: start-task
description: Start and execute a single OtoGPT task by ID (e.g. MR-01): read the task, verify dependencies are merged, create feat/<task-id>-<slug>, plan, build, test, and open a PR using the PR template.
---

# Start Task (`start-task`)

Execute one task from `docs/features/<feature>/tasks.md` end-to-end on its own branch and open a PR for AI + human review. Never merge the PR yourself.

## Inputs
- **Task ID** (required), e.g. `MR-01`.
- **Feature slug** (optional), e.g. `maintenance-reminders`. If omitted, locate `<TASK_ID>` across `docs/features/*/tasks.md`.

## Steps

### 1. Load Rules & Task Context
Read in order before making any changes:
1. `AGENTS.md` (if anything conflicts with the task, `AGENTS.md` wins — stop and ask a human)
2. `docs/guardrails.md`
3. `docs/glossary.md`
4. `docs/orchestration.md`
5. The task entry in `docs/features/<feature>/tasks.md` and its `docs/features/<feature>/spec.md`

Start only if the `Status` line in `tasks.md` says **Approved**. Otherwise stop and report that the task plan is awaiting PO sign-off.

### 2. Verify Dependencies Are Merged
> **Where commands run:** every `git` / `gh` command in steps 2–6 runs in the **product
> repo** for the task's layer (`cd ../api`, `../mobile` or `../admin`, or `git -C ../api …`).
> Never branch, commit or open PRs in this workspace repo.

- Check every task ID listed under `Depends on` for this task.
- Check each dependency in **its own** product repo (its layer in the `tasks.md` table), not the current task's repo: a mobile task can depend on an API task. E.g. `gh pr list -R <org>/api --state merged --search "MR-02"` or `git -C ../api log origin/main --grep="MR-02"` (after `git -C ../api fetch origin main`).
- **If any dependency is not merged:** stop immediately, report which task ID is missing, and do not create a branch.

### 3. Create the Feature Branch
- Start from an up-to-date `main` (`git checkout main && git pull --ff-only origin main`).
- Create branch: `feat/<task-id-lowercase>-<short-slug>` (e.g. `feat/mr-01-maintenance-entities`).
- Enforce **one task = one branch = one PR**.

### 4. Plan Minimal Changes
- Inspect the nearest existing feature in the task's layer (`api/`, `mobile/`, or `admin/`) and mirror its patterns.
- List the exact files to create/modify before editing.
- Verify compliance with **THE RULE** in `AGENTS.md`: all business data flows through the .NET 9 API (no direct Supabase table/Storage/Edge Function queries from Flutter/React; no client-side OpenRouter calls).
- If any product behavior, copy, or B2B fleet driver rule is ambiguous, do **not** guess — record questions under **Open questions**, open a Draft PR, and stop.

### 5. Build
- Implement only what the task specifies inside its target layer (`api/`, `mobile/`, or `admin/`). No drive-by refactors.
- Follow `docs/glossary.md`: English code names in code/DTOs/DB, Turkish UI copy for user-facing strings (plus English i18n if present).
- Keep B2C vs B2B fleet driver permissions intact.

### 6. Write & Run Tests
- Add automated tests covering every acceptance criterion and relevant edge cases:
  - `.NET API`: xUnit unit/integration tests (`dotnet build`, `dotnet test`)
  - `Flutter mobile`: widget + Riverpod provider + `go_router` route tests (`flutter analyze`, `flutter test`)
  - `React admin`: typecheck, lint, and unit/component tests
- Capture exact commands and outputs for the **Evidence** block.
- If checks still fail after **3 fix attempts**, stop, document root cause + Evidence in a Draft PR, and escalate to a human. Never skip or weaken tests.

### 7. Open PR Using Template
- Push branch: `git push -u origin feat/<task-id-lowercase>-<short-slug>`.
- Read `.github/pull_request_template.md` if present and fill every section. If no template exists in the repo, include:
  - **Summary** (task ID + link to `docs/features/<feature>/tasks.md`)
  - **Changes** (files touched)
  - **Human Approval Gates Triggered** (explicitly flag `DB_MIGRATION`, `AUTH`, `PAYMENTS`, `PII`, `PUSH` if applicable, plus `Merge to main`)
  - **Acceptance Criteria** (checked list)
  - **Open Questions** (`None` or blocking questions — use `--draft` if any exist)
  - **Evidence** (exact commands run + pass/fail results)
- Open the PR via `gh pr create` with title format `<TASK_ID>: <short summary>`.
- **Stop here.** Do not merge, deploy, or run production migrations.
