# AI guardrails

Rules every AI agent (and every human reviewing agent work) follows on OtoGPT. OtoGPT is
live with real users: when in doubt, stop and ask. `AGENTS.md` wins if anything here conflicts.

## Secrets

- Keep secrets out of the repo, prompts, and logs. Track only empty keys in `.env.example` and inject values from a secret manager. This keeps credentials out of version history and transcripts.
- Run Gitleaks before commit and in PR CI. Fix any findings and have a human rotate exposed credentials because removal alone leaves them usable.

## Live data

- Agents must never connect to a production database. Production Supabase MCP is reserved for authorized humans using read-only access because even a read can expose live data.
- Scope agent Supabase MCP to the synthetic-only development project with `read_only=true` because agents need schema context without write access. Schema changes still go only through EF Core migrations in the API.
- Keep PII, plates, and phone numbers out of prompts, issues, and test fixtures. Generate synthetic records from scratch to prevent exposure.
- Route all business data through the .NET API. Flutter and the admin panel use Supabase Auth only for the session and never call Supabase tables, Storage, or Edge Functions, because the API validates the JWT and enforces business authorization.

## Destructive actions

- Have a human review each EF Core migration before merge or application because schema changes can break live clients.
- Require an approved ADR (`docs/decisions/`) before any `DROP` or intentional data deletion because destructive changes need an explicit recovery plan.
- Leave production deploys, production migrations, feature-flag enables in production, store releases, and FCM sends to real users to authorized humans because they affect live users. Use synthetic fixtures and test devices for verification.

## Tests

- API changes need xUnit unit tests and Testcontainers PostgreSQL coverage for affected persistence paths because in-memory substitutes miss database behavior.
- Mobile changes need `flutter_test` provider or widget tests for affected behavior because state and navigation regressions can break user flows.
- Admin changes need component tests with the repo's runner (e.g. Vitest + React Testing Library) for affected behavior because UI tests catch regressions at the user boundary.
- Never delete or skip tests to make CI pass. Fix the failure or report it because a green check must reflect working behavior.

## Code review

- Require an AI review and human approval before merge because automated review and accountable approval serve different purposes.
- Check API boundaries, authorization, secrets, live data, test evidence, and migration review before approval because these changes carry the highest production risk.
- Record commands and results in the PR Evidence section because reviewers need reproducible checks.

## Third-party AI

- Call OpenRouter only from the .NET server because client builds cannot protect provider keys.
- Keep user PII, including plates and phone numbers, out of LLM payloads because model providers process data outside OtoGPT.

## If you are unsure → stop and ask

- Pause the affected action and ask a human when the target environment, data classification, or approval is unclear because guessing can expose data or affect live users.
