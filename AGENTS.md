# AGENTS.md — OtoGPT AI Handbook

This is the single source of truth for every AI coding tool working on OtoGPT
(Claude Code, Codex, Cursor, Copilot, Gemini/Antigravity). `CLAUDE.md`,
`.cursor/rules/otogpt.mdc` and `.github/copilot-instructions.md` only point here.
Read this file fully before any task. If something here conflicts with a task prompt,
**this file wins** — stop and ask a human.

## 1. Product in one paragraph

OtoGPT is an automotive super-app, **live on the App Store and Google Play with real
users**. One app bundles car wash, tires, maintenance/service, insurance, roadside
assistance, expertise (pre-purchase inspection), vehicle inspection (muayene), UTTS
installation and car rental. Users find a nearby **station** (service point), use a
**right** (prepaid entitlement, e.g. "100/100 washes") or book/pay, and check in with a
**QR code**. An in-app AI assistant (robot icon) exists. See `docs/app-map.md`.

**User types**
| Type | Login | Notes |
| --- | --- | --- |
| B2C — individual owner | Supabase Auth session | Owns and edits their own vehicles |
| B2B — fleet driver | **Plate + password** | Vehicle data comes from the fleet; driver cannot edit it ("report to your fleet manager"). Rights (wash, maintenance) are granted by the fleet manager |
| Station — service point | Station account | Receives bookings / scans QR |

## 2. Stack and the one architecture rule

| Layer | Tech |
| --- | --- |
| Mobile | Flutter, Riverpod (state), go_router (navigation + deep links), Firebase Cloud Messaging (push) |
| Backend API | .NET 9, Clean Architecture, CQRS with MediatR, EF Core |
| DB & identity | Supabase: PostgreSQL, Auth, Storage, Edge Functions |
| Admin panel | React 19 + TypeScript |
| AI | OpenRouter (server-side only) |
| CI & quality | GitHub Actions, SonarQube Cloud, Sentry |

> **THE RULE: all business data flows through the .NET API.**
> Flutter and the admin panel never query Supabase tables, Storage or Edge Functions for
> business data. Supabase Auth is used **only for the session** (the API validates the
> Supabase JWT). The API is the only writer to PostgreSQL, through EF Core migrations.

Consequences you must respect:
- New data → new EF Core entity + migration in the API, exposed by an API endpoint.
- Scheduled/background work (e.g. reminders) runs in the .NET API host, not in Edge Functions.
- Push notifications are sent by the API through an `INotificationSender` (FCM) abstraction.
- OpenRouter keys live only on the server. Never call an LLM from Flutter or React.

## 3. Where code goes (assumed layout — source repos are not in this workspace)

This workspace holds the **product + AI operating system** (docs, specs, agent setup).
Product code lives in the existing OtoGPT repos.

**Set-up for building:** clone this workspace **next to** the product repos, open your AI
tool **in this workspace** (so this file loads) and add the product repo you are changing
as an extra working folder (Claude Code: `claude --add-dir ../api`; Cursor/VS Code:
multi-root workspace). Branches and PRs are created in the product repo:

```
otogpt/
  otogpt-ai-workspace/   ← this repo (rules, specs, tasks)
  api/  mobile/  admin/  ← product repos (code, PRs)
```

Task dependencies ("is MR-01 merged?") are checked against merged PRs in the **product**
repo, not this one. When you work in the product repos, follow this layout:

```
api/  (.NET 9, Clean Architecture)
  src/OtoGpt.Domain/           entities, value objects, domain events — no dependencies
  src/OtoGpt.Application/      MediatR commands/queries + handlers, validators (FluentValidation), interfaces
    Features/<Feature>/Commands|Queries/
  src/OtoGpt.Infrastructure/   EF Core DbContext, configurations, migrations, FCM, OpenRouter, jobs
  src/OtoGpt.Api/              controllers/minimal endpoints, auth (Supabase JWT), DI wiring
  tests/OtoGpt.*.Tests/        xUnit; Application tests mock interfaces; integration tests use Testcontainers Postgres
mobile/ (Flutter)
  lib/features/<feature>/{data,domain,presentation}/   Riverpod providers in presentation or application layer
  lib/core/router/             go_router routes; every push deep link is a named route here
  test/features/<feature>/     widget + provider tests
admin/ (React 19 + TS)
  src/features/<feature>/      pages, hooks (API client only), components
```

If the real repo differs, **follow the real repo** and note the difference in your PR.

## 4. Working rules for AI agents

1. **One task = one branch = one PR.** Tasks come from `docs/features/<feature>/tasks.md`.
   Do not start a task whose dependencies are not merged.
2. **Read before writing:** the task, the feature spec, `docs/guardrails.md`, and the
   nearest existing feature in the same layer. Copy its patterns; don't invent new ones.
3. **Tests come with the code.** Every handler, job and provider you add has tests.
   A task is not done until the task's acceptance checks pass locally and in CI.
4. **Minimal change.** Touch only what the task needs. No drive-by refactors.
5. **Ask, don't guess** on product questions (scope, copy, pricing, legal). Record open
   questions in the PR description under "Open questions".
6. **Never** touch production data, secrets, or store releases — see `docs/guardrails.md`.
7. **End every task with an Evidence block** in the PR: commands run + results.
8. Docs are written in **English**. User-facing app copy is **Turkish** (add English too if
   the app has i18n files).

## 5. Feature work index

| Feature | Spec | Tasks | Status |
| --- | --- | --- | --- |
| Maintenance reminders (Bakım hatırlatmaları) | `docs/features/maintenance-reminders/spec.md` | `docs/features/maintenance-reminders/tasks.md` | Ready to build — spec and task plan approved by PO (15 Dec 2026) |
| Grounded OtoGPT Asistan (proposed) | `docs/features/grounded-assistant/spec.md` | — | Proposed — not in the brief |

## 6. Map of this repo

| Need | File |
| --- | --- |
| Terms (Turkish ↔ English) | `docs/glossary.md` |
| Screens and user flows | `docs/app-map.md` |
| Architecture details | `docs/architecture.md` |
| Who does what (agents, humans, approvals) | `docs/orchestration.md` + `.claude/agents/` + `prompts/` |
| MCP/tool connections | `docs/tools.md` + `.mcp.json.example` |
| Safety rules | `docs/guardrails.md` |
| Decisions (ADRs) | `docs/decisions/` |
