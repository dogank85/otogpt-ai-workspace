# Architecture

Short map of how OtoGPT fits together. Source of truth for rules: [`AGENTS.md`](../AGENTS.md).
Items marked **(assumption)** are not confirmed from the product repos yet — verify there and
follow the real repo if it differs.

## System diagram

```mermaid
flowchart LR
  subgraph Clients
    APP["Flutter app<br/>(B2C, B2B driver, station)<br/>Riverpod · go_router"]
    ADMIN["React 19 admin panel"]
  end

  AUTH["Supabase Auth<br/>(session only)"]

  subgraph API[".NET 9 API (Clean Architecture, CQRS/MediatR)"]
    EP["Endpoints + JWT validation"]
    APPL["Application<br/>commands · queries · jobs"]
    INFRA["Infrastructure<br/>EF Core · FCM · OpenRouter"]
  end

  DB[("Supabase PostgreSQL")]
  FCM["Firebase Cloud Messaging"]
  OR["OpenRouter (LLM)"]
  SENTRY["Sentry"]

  APP -- "sign in / refresh" --> AUTH
  ADMIN -- "sign in / refresh" --> AUTH
  APP -- "HTTPS + Supabase JWT" --> EP
  ADMIN -- "HTTPS + Supabase JWT" --> EP
  EP --> APPL --> INFRA
  INFRA -- "EF Core (only writer)" --> DB
  INFRA -- "push" --> FCM
  FCM -- "notification + deep link" --> APP
  INFRA -- "server-side key" --> OR
  API -. "errors / job failures" .-> SENTRY
  APP -. "crashes" .-> SENTRY
  ADMIN -. "errors" .-> SENTRY
```

Sentry on the mobile and admin clients is an **(assumption)**; the brief lists Sentry without
naming which layers report to it. B2B drivers log in with plate + password; how that maps to a
Supabase session is an **(assumption)** to confirm in the API repo.

## The data rule

**All business data flows through the .NET API.**

| Allowed | Not allowed |
| --- | --- |
| Clients use Supabase Auth to get/refresh a session JWT | Clients reading/writing Supabase tables, Storage or Edge Functions for business data |
| API validates the Supabase JWT and authorizes every request | Business logic or entitlement decisions in Flutter or React |
| API writes PostgreSQL via EF Core migrations | Schema changes outside EF Core migrations |
| Scheduled/background work runs in the API host | Cron jobs in Edge Functions |
| API sends pushes through `INotificationSender` (FCM) | Clients or other services sending reminder pushes |
| API calls OpenRouter with a server-side key | LLM calls from Flutter or React |

## Layer conventions (matches AGENTS.md §3)

| Repo | Layer | Holds | Depends on |
| --- | --- | --- | --- |
| `api/` | `OtoGpt.Domain` | Entities, value objects, domain events | nothing |
| | `OtoGpt.Application` | MediatR commands/queries + handlers, FluentValidation, interfaces (`INotificationSender`, clock) under `Features/<Feature>/` | Domain |
| | `OtoGpt.Infrastructure` | EF Core DbContext, configurations, migrations, FCM, OpenRouter, recurring jobs | Application, Domain |
| | `OtoGpt.Api` | Endpoints, Supabase JWT auth, DI wiring | all of the above |
| | `tests/OtoGpt.*.Tests` | xUnit; Testcontainers Postgres for integration | — |
| `mobile/` | `lib/features/<feature>/{data,domain,presentation}` | API client, repositories, Riverpod providers, widgets | API only |
| | `lib/core/router/` | go_router routes; every push deep link is a named route | — |
| `admin/` | `src/features/<feature>/` | Pages, hooks (API client only), components | API only |

## How maintenance reminders fit

Spec: [`features/maintenance-reminders/spec.md`](features/maintenance-reminders/spec.md) ·
Tasks: [`features/maintenance-reminders/tasks.md`](features/maintenance-reminders/tasks.md)

```mermaid
sequenceDiagram
  participant Job as Daily job (API host, 08:00 Istanbul)
  participant Eng as IReminderEngine
  participant DB as PostgreSQL
  participant Disp as Dispatcher (every 15 min)
  participant FCM as INotificationSender (FCM)
  participant App as Flutter app
  participant Api as API endpoints

  Job->>Eng: inputs, defaults, odometer, completions, policies
  Eng-->>Job: reminders whose lead time is today
  Job->>DB: insert ReminderDispatch (Pending, ScheduledFor 09:00), unique key = idempotent
  Disp->>DB: claim due Pending rows (FOR UPDATE SKIP LOCKED)
  Disp->>Disp: apply cap 1/user/day, quiet hours 21–09, per-type opt-out
  Disp->>FCM: send 1 push {type: reminder, deepLink, dispatchId}, collapse key per reminder
  Disp->>DB: Sent / Bundled / Suppressed + bell feed entry
  FCM-->>App: push
  App->>App: go_router opens /vehicles/:vehicleId/reminders/:reminderKey
  App->>Api: GET reminder detail, POST CTA tap event
```

- **Entities (MR-01):** `VehicleReminderInput`, `OdometerReading`, `ReminderDefault`,
  `ReminderCompletion`, `ReminderPreference`, `ReminderDispatch` (outbox), `ReminderEvent`.
  Reminders themselves are **calculated, not stored**; identity is a deterministic
  `ReminderKey` (`{Type}:{cycle}`). Insurance dates are read from the existing Policy data,
  never copied.
- **Engine (MR-03):** pure Application service with an injected clock; no DB access.
- **Jobs (MR-05, MR-06):** both run in the API host. The 08:00 job only queues (it is inside
  quiet hours); the dispatcher applies the rules and sends. The scheduler library
  (Hangfire / Quartz / `BackgroundService`) is whatever the API repo already uses **(assumption)**.
- **Push + deep links (MR-02, MR-08):** payload `{ type: "reminder", deepLink, dispatchId }`;
  deep link `otogpt://vehicles/{vehicleId}/reminders/{reminderKey}?dispatchId=…`, handled by a
  named go_router route on cold and warm start. `cta.kind` and `deepLink` are decided by the API.
  Delivery is **at-most-once per reminder on our side** (the outbox row is claimed with
  `FOR UPDATE SKIP LOCKED` before send), plus an **FCM collapse key per reminder** so a rare
  duplicate replaces the earlier notification instead of stacking. FCM itself does not
  guarantee exactly-once delivery.
- **Admin (MR-10, MR-11):** edits `ReminderDefault` (audited) and reads aggregate-only stats
  through the API.
- **Observability (MR-12):** Sentry captures job failures; logs use opaque IDs, no PII.
- **Kill switch:** flag `maintenance_reminders_enabled`, default off; production enable is
  human-only (MR-14).

## Assumptions

- Product code lives in separate `api/`, `mobile/`, `admin/` repos not included in this workspace.
- Existing infrastructure (feature flags, device-token store, bell feed, admin audit log,
  recurring-job host) is assumed to exist — see the assumptions list in `tasks.md`.
- Environments: at least dev, staging and production, with separate Supabase/Firebase projects
  per environment.
