# Automation idea — Weekly partnerships demand report (n8n)

**Problem.** Maintenance reminders store a demand signal every time a user taps "Yakınımda
istasyon açılınca haber ver" (no station within 25 km). That data only helps if the
partnerships team sees it every week and acts on it.

**Why n8n:** no product code change, and the ops team owns and edits the workflow.

## Flow

```mermaid
flowchart LR
  T["Cron: Monday 08:00 Europe/Istanbul"] --> A["HTTP: .NET API<br/>GET /admin/demand-signals?from&to<br/>GET /admin/reminder-stats?from&to"]
  A -->|ok| C["Code node: week-over-week change,<br/>top 10 districts per service"]
  A -->|error| X["Alert #ops — no partial post"]
  C --> L[".NET API summary endpoint<br/>(OpenRouter server-side):<br/>5 Turkish bullets from aggregates"]
  L --> P["Post to partnerships Slack/Teams"]
  C --> S["Append rows to Google Sheet"]
  P --> H["Human review — nobody is contacted automatically"]
```

1. **Trigger:** every Monday 08:00 Europe/Istanbul.
2. **Fetch:** the n8n HTTP node calls the internal .NET API with a service-account token
   kept in n8n credentials (never in this doc or in the workflow JSON):
   `GET /admin/demand-signals` (service × district counts, last week and the week before)
   and `GET /admin/reminder-stats` (funnel: sent → opened → CTA tapped → converted).
   Both endpoints come from task MR-10 in `docs/features/maintenance-reminders/tasks.md`.
3. **Compute:** a code node calculates the week-over-week change and the top 10 districts
   per service (Bakım, Lastik, …).
4. **Summarize:** n8n calls an internal .NET API endpoint that makes one OpenRouter call
   (OpenRouter stays server-side in the API, per the guardrails) and returns a 5-bullet
   Turkish summary — "where to sign stations next" — from the aggregate table only.
5. **Deliver:** post the summary + table to the partnerships Slack/Teams channel and append
   the rows to a Google Sheet (history for trends).
6. **Human decides.** The report is advice; no station, user or partner is contacted by
   the automation.

## Data and privacy rules

- **Aggregates only:** service × district × week counts and funnel totals. No user, vehicle,
  plate, phone or device identifiers exist in these endpoints (spec §4, task MR-01).
- **API, not the database:** n8n calls the .NET API only — no direct PostgreSQL and no
  Supabase access (AGENTS.md §2).
- **The LLM gets no PII** — only the aggregate table — and its text is labelled
  "AI summary" with the source numbers posted beside it.
- Service-account token: read-only admin scope, rotated by ops, stored only in n8n.

## Failure handling

- API down, non-200 or empty response → alert to #ops, **post nothing** (no partial report).
- LLM call fails → post the table without the summary, marked "summary unavailable".
- Sheet append fails → retry once, then alert #ops; the Slack/Teams post still goes out.

## Cost

One LLM call per week (a few thousand tokens), one n8n workflow, no new infrastructure.

## Success measure

- Stations signed in the top-demand districts (per quarter, per service).
- Time from a demand spike (district enters the top 10) to first partnership outreach.
