# ADR-0001 — All business data flows through the .NET API

Status: Accepted (given by the OtoGPT architecture) · Date: 2026-12-15

## Context
OtoGPT uses Supabase (PostgreSQL, Auth, Storage, Edge Functions) and a .NET 9 API.
Supabase makes it easy for clients to query tables directly, which would split business
rules between the API, the Flutter app and the admin panel.

## Decision
- Flutter and the React admin call **only** the .NET API for business data.
- Supabase Auth is used **only for the session**; the API validates the Supabase JWT.
- The API is the only writer to PostgreSQL, via EF Core migrations.
- Scheduled work (e.g. maintenance reminders) runs in the API host, not in Edge Functions.
- LLM calls (OpenRouter) happen only server-side.

## Consequences
- One place for authorisation, validation and audit; clients stay thin.
- Every new feature needs an API endpoint + EF Core change, even for simple reads.
- AI agents must reject any change that adds a Supabase data query to a client
  (checked in review — see `docs/guardrails.md`).
