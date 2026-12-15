# OtoGPT AI Workspace

The operating system for building OtoGPT features with AI coding agents: product
context, architecture rules, a ready-to-build feature (**maintenance reminders**), agent
roles and prompts, tool connections and safety guardrails.

There is no product code here. The OtoGPT source lives in its own repos (Flutter app,
.NET 9 API, React admin). You use this workspace **alongside** them: your AI tool reads
these files, then works in the product repo.

## Start in 5 minutes

1. **Clone** this repo next to the product repos (`otogpt/otogpt-ai-workspace`,
   `otogpt/api`, `otogpt/mobile`, `otogpt/admin`).
2. **Open your AI tool in this repo** and add the product repo you are changing as an
   extra working folder (Claude Code: `claude --add-dir ../api`; Cursor/VS Code: multi-root
   workspace), so it loads these rules and can edit the code. The instruction file is
   picked up automatically:
   | Tool | Reads |
   | --- | --- |
   | Codex, Gemini/Antigravity, most agents | `AGENTS.md` |
   | Claude Code | `CLAUDE.md` → imports `AGENTS.md`; subagents in `.claude/agents/`, skill `start-task` |
   | Cursor | `.cursor/rules/otogpt.mdc` → `AGENTS.md` |
   | GitHub Copilot | `.github/copilot-instructions.md` → `AGENTS.md` |
3. **Connect tools (optional):** `cp .mcp.json.example .mcp.json` (Cursor:
   `.cursor/mcp.json`; both gitignored). Credentials are **never** written to files: export
   the variable names listed in `.env.example` from your secret manager into the shell that
   starts the AI tool, **dev** project only. See `docs/tools.md`.
4. **Install the secret scanner:** `brew install pre-commit` (or `pipx install pre-commit`),
   then `pre-commit install` (runs gitleaks on every commit).
5. **Start the first task** (the task plan is approved; tasks start in dependency order):
   - Claude Code: `/start-task MR-01`
   - Any other tool: paste `prompts/build-task.md` with `{TASK_ID}` = `MR-01`.

## What's inside

| # | Deliverable | Where |
| --- | --- | --- |
| 1 | This README | `README.md` |
| 2 | AI handbook (product, architecture, rules, terms) | `AGENTS.md`, `docs/glossary.md`, `docs/architecture.md` |
| 3 | App map (screens + flows from the demo account) | `docs/app-map.md` |
| 4 | Feature spec: maintenance reminders | `docs/features/maintenance-reminders/spec.md` |
| 5 | Task breakdown (ordered, AI-sized tasks MR-01…) | `docs/features/maintenance-reminders/tasks.md` |
| 6 | Orchestration (roles, pipeline, human approval gates) | `docs/orchestration.md`, `.claude/agents/`, `.claude/skills/`, `prompts/` |
| 7 | Tool connections (MCP: GitHub, Supabase, Sentry) | `docs/tools.md`, `.mcp.json.example`, `.codex/config.toml.example`, `.env.example` |
| 8 | Guardrails (secrets, live data, tests, review) | `docs/guardrails.md`, `.gitleaks.toml`, `.pre-commit-config.yaml`, `.github/` |
| 9 | The first thing I would fix | `docs/first-fix.md` |

## Key decisions (short)

- **All business data through the .NET API.** Clients never query Supabase; Supabase Auth
  is session-only. Reminders are computed and scheduled in the API host.
- **Insurance renewal reminders ship first:** the policy end date already exists in the
  app and the quote flow is online — no station needed.
- **Never send a user to an empty list:** Bakım and Lastik showed no stations in the demo
  account, so station CTAs are shown only when supply exists; otherwise "notify me" is
  stored as demand data for the partnerships team.
- **Humans own facts, AI doesn't invent them:** service intervals are admin-set defaults;
  the assistant fix in `docs/first-fix.md` grounds the AI in verified facts.
- **Humans approve** specs, task plans, DB migrations, anything touching auth/PII/push to
  real users, merges and releases (`docs/orchestration.md`).

## How this was built

Built in the 2-hour window; the commit history shows each step.

1. **Explored the live demo app** (B2B fleet account) and captured screens → `docs/app-map.md`.
2. **Tested hypotheses on the app, not in the doc:** map filters (Bakım/Lastik empty),
   policy form (end date exists), and the AI assistant with 4 real questions — it gave wrong
   legal advice on muayene, invented urgency, and did not save the mileage → `docs/first-fix.md`.
   TÜVTÜRK rules were checked against tuvturk.com.tr.
3. **Asked the team two questions by e-mail**; both answers changed the spec (soft launch →
   supply rule stays; fleet mileage is per company → per-fleet setting, pilot fleet).
4. **Split the writing across AI agents** with one shared core (`AGENTS.md`, glossary) so
   they stayed consistent: Claude Code as lead (spec, decisions), Codex (guardrails, tools),
   Antigravity/Gemini (orchestration), Claude workers (task breakdown, building, review).
5. **Reviewed five times and fixed after each:** Claude reviewer, a "fresh developer"
   cold-clone test, Codex (technical) and Antigravity (product) reviews, then independent
   Codex 6.3 Astra + Gemini Neon-high scoring.
6. **A human approved every commit and push**; agents never committed on their own.

## Not finished / next

- Two questions were e-mailed to the team and **answered during the challenge**
  (Bakım/Lastik soft launch; fleet mileage is per-company) — folded into the spec (§9).
- `docs/architecture.md` describes an **assumed** product-repo layout (no source access);
  real repos win where they differ.
- MCP configs are examples; not tested against live OtoGPT accounts.
- Extras: own feature spec → `docs/features/grounded-assistant/spec.md`; automation idea → `docs/automation-idea.md`; screen recording → link below if added.
