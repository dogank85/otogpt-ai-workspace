## Task ID

<!-- Link the task, e.g. MR-03 in docs/features/<feature>/tasks.md. -->

## What changed

<!-- Summarize the behavior and scope. -->

## Evidence

<!-- List each command and its result. Include CI and manual checks if relevant. -->

## Human approval gates triggered

<!-- Gates from docs/orchestration.md §3. Tick each one this PR triggers; a human must approve it before merge. -->

- [ ] `DB_MIGRATION` — EF Core migration or schema/index change
- [ ] `AUTH` — authentication, authorization or permission logic
- [ ] `PII` — personal or vehicle data handling
- [ ] `PUSH` — queues or sends push notifications
- [ ] None (merge to `main` approval only)

Approved by: <!-- name + date for each ticked gate -->

## Guardrails checklist

- [ ] No secrets in the change, prompts, or logs.
- [ ] No production data or PII used.
- [ ] Business data goes through the .NET API only (no client Supabase table/Storage/Edge Function calls, no client LLM calls).
- [ ] Tests added or updated for each affected layer. Explain any N/A.
- [ ] Human reviewed the EF Core migration and approved the ADR for any destructive change. Mark N/A if neither applies.
- [ ] AI review complete and human approval recorded before merge.

## Open questions

<!-- List decisions needed, or write “None.” -->
