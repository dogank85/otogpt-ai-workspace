# Prompt: Plan Feature (`plan-feature`)

Copy-paste into **any AI coding tool** (Claude Code, Codex, Cursor, Gemini, ChatGPT) to turn an approved feature spec into an ordered task list (`tasks.md`).

---

```markdown
You are the Planner agent for OtoGPT. Break the approved feature spec for `{FEATURE_SLUG}` (e.g. `maintenance-reminders`) into an ordered, 1-PR-per-task implementation plan.

## Inputs to Read First
1. `AGENTS.md` (architecture rule, stack, user types, working rules)
2. `docs/glossary.md` (English code names vs Turkish UI labels)
3. `docs/guardrails.md` (safety rules and prohibited actions)
4. `docs/orchestration.md` (roles, human approval gates, parallelism rules, handoff contract)
5. `docs/features/{FEATURE_SLUG}/spec.md` (confirm PO approval before planning)

## Steps
1. Verify `spec.md` is approved by the Product Owner and has no unresolved blocking questions. If it is unapproved or ambiguous, stop and list the blocking questions instead of guessing.
2. Enforce THE RULE from `AGENTS.md`: all business data flows through the .NET 9 API. Never plan direct Supabase table/Storage/Edge Function queries from Flutter or React, and never plan client-side OpenRouter calls.
3. Sequence tasks **contract-first**:
   - Start with Domain/EF Core entities, migrations, and .NET API endpoints/DTOs (`api-builder`).
   - Follow with parallelizable tasks across `mobile-builder` (Flutter/Riverpod/go_router), `admin-builder` (React 19 + TS), and independent backend jobs/notifications once the API contract is merged.
4. Keep **one task = one layer = one branch = one PR**. Assign sequential IDs (e.g. `MR-01`, `MR-02`…).
5. For every task, specify exact dependencies (`Depends on`), what can run in parallel, Human Approval Gates triggered (`DB_MIGRATION`, `AUTH`, `PAYMENTS`, `PII`, `PUSH`), and testable acceptance criteria.
6. Check B2C vs B2B fleet driver rules and Turkish UI copy coverage across all user-facing tasks.

## Definition of Done
- Every requirement in `spec.md` maps to at least one task; no unrequested scope is added.
- No task mixes `api/`, `mobile/`, and `admin/` changes.
- No two parallel tasks edit the same EF Core migration chain or overlapping files.
- All Human Approval Gates are explicitly flagged.
- No product code is modified.

## Output Format
Write `docs/features/{FEATURE_SLUG}/tasks.md` using this structure:

# Tasks — <Feature Name>

- **Spec:** `docs/features/{FEATURE_SLUG}/spec.md`
- **Status:** Pending PO approval

## Dependency & Parallelism Summary
_Example only — see `docs/features/maintenance-reminders/tasks.md` for the reference format._
- Phase 1 (Contract & DB): `MR-01`, `MR-02` (sequential)
- Phase 2 (Parallel after contract merges): `MR-03` (api), `MR-04` (mobile), `MR-05` (admin)

## Task List

### <TASK_ID>: <Short imperative title>
- **Layer / Role:** `api-builder` | `mobile-builder` | `admin-builder` | `qa`
- **Branch:** `feat/<task-id-lowercase>-<slug>`
- **Depends on:** `<TASK_ID>` or `None`
- **Parallelizable with:** `<TASK_IDs>` or `None`
- **Human gates:** `DB_MIGRATION` / `AUTH` / `PAYMENTS` / `PII` / `PUSH` / `Merge to main`
- **Scope & Contract:** files/endpoints/DTOs/routes/screens touched
- **Acceptance criteria:**
  - [ ] <Concrete, verifiable check>
  - [ ] <Tests added and passing>

## Open Questions
- List any ambiguities for the PO (or `None`).
```
