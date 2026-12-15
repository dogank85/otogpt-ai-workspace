## Task ID

<!-- Link the task, e.g. MR-03 in docs/features/<feature>/tasks.md. -->

## What changed

<!-- Summarize the behavior and scope. -->

## Evidence

<!-- List each command and its result. Include CI and manual checks if relevant. -->

## Guardrails checklist

- [ ] No secrets in the change, prompts, or logs.
- [ ] No production data or PII used.
- [ ] Business data goes through the .NET API only (no client Supabase table/Storage/Edge Function calls, no client LLM calls).
- [ ] Tests added or updated for each affected layer. Explain any N/A.
- [ ] Human reviewed the EF Core migration and approved the ADR for any destructive change. Mark N/A if neither applies.
- [ ] AI review complete and human approval recorded before merge.

## Open questions

<!-- List decisions needed, or write “None.” -->
