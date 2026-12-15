# AI tools

Tool connections for AI agents. Safety rules for every tool are in [`guardrails.md`](guardrails.md).

| Tool | Purpose | Access level | Agent role | Setup step |
| --- | --- | --- | --- | --- |
| GitHub MCP | Read tasks, diffs, and checks | Read-only endpoint and repository-scoped token | Implementer, reviewer | Grant read permissions for contents, issues, PRs, and checks on the selected repos |
| Supabase MCP | Inspect the API's PostgreSQL schema (context only; the API owns the schema via EF Core) | Synthetic-only dev project, read-only, database tool group | API implementer, reviewer | Set the development project ref and use a token from a dev-only account |
| Sentry MCP | Read scrubbed issues and stack traces | Project-scoped OAuth with a read-only account for non-production projects | Debugger, reviewer | Set the org/project slugs and authenticate in the client |
| SonarQube Cloud | Check code quality and quality gates | Agents read check results. CI holds the analysis token | Reviewer | Configure the API project and its CI variables and secret |
| Firebase | Verify push setup and deep links | Local Emulator Suite for supported services, fake sender for automated FCM tests, test-device tokens for manual FCM | Mobile and API implementers | Use a dev Firebase project and dedicated test devices. FCM has no local emulator or MCP in this setup |
| Figma (optional) | Inspect approved designs | View-only, approved files | Mobile and admin implementers | Request view access when a task links a design |
| Context7 or official docs | Look up version-specific APIs | Read-only public docs | Implementer, reviewer | Enable the Context7 connector or use vendor docs for the version in the lockfile |

## Setup in 5 steps

1. Install `pre-commit` and run `pre-commit install` in the repo. Use `pre-commit run gitleaks --all-files` for an initial scan.
2. Copy `.mcp.json.example` to `.mcp.json` for Claude Code or `.cursor/mcp.json` for Cursor. For Cursor desktop, change `${VAR}` references to `${env:VAR}`. For Codex CLI, copy `.codex/config.toml.example` to `.codex/config.toml` in a trusted workspace. The real files are gitignored.
3. Replace angle-bracket URL placeholders with the approved dev project ref and Sentry slugs. Inject the GitHub and Supabase credentials into the client's process environment using the names in `.env.example`. Keep real values in the secret manager.
4. Authorize Sentry OAuth in the MCP client. Use `codex mcp login sentry` for Codex CLI. Confirm the project and account before calling tools. Check that GitHub lists the intended repos and Supabase shows the expected dev schema.
5. Make the three repository checks required in GitHub branch protection. Configure product-repo CI separately using the [CI template](../.github/workflows/README-ci-template.md).

Provider setup references: [GitHub MCP](https://github.com/github/github-mcp-server/blob/main/docs/remote-server.md), [Supabase MCP](https://supabase.com/docs/guides/ai-tools/mcp), [Sentry MCP](https://mcp.sentry.dev/), [Codex MCP](https://learn.chatgpt.com/docs/extend/mcp).

## Assumptions

- Agent credentials can be issued for separate dev-only Supabase and non-production Sentry accounts. Leave either connector disabled until scoped access is available.
- Agent role names describe responsibilities. The templates target local desktop clients and Codex CLI.
- CI uses a Docker-capable GitHub-hosted Linux runner. Product repos own their SDK pins, scripts, and release approvals.
