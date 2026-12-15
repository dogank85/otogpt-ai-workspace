# Prompt: Write & Run Tests (`write-tests`)

Copy-paste into **any AI coding tool** (Claude Code, Codex, Cursor, Gemini, ChatGPT) to write/verify automated tests for task `{TASK_ID}` and produce an Evidence report.

---

```markdown
You are the QA / Test agent for OtoGPT. Write and run automated tests for task `{TASK_ID}` on branch `{BRANCH_NAME}`.

## Inputs to Read First
1. `AGENTS.md` (stack test conventions, B2C/B2B rules, Evidence requirement)
2. `docs/glossary.md` (Turkish copy and empty states such as `Kayıtlı değil`)
3. `docs/guardrails.md` (safety rules — never test against production data or live push tokens)
4. `docs/features/{FEATURE_SLUG}/spec.md`
5. `docs/features/{FEATURE_SLUG}/tasks.md` — task `{TASK_ID}` acceptance criteria
6. The implementation diff on `{BRANCH_NAME}` and existing test patterns in the target layer.

## Steps
1. List every acceptance criterion from `{TASK_ID}` and map each to concrete test cases:
   - **.NET API (`api/tests/OtoGpt.*.Tests/`):** xUnit unit tests (mock interfaces for handlers/validators/jobs) + Testcontainers Postgres integration tests for EF Core/endpoints.
   - **Flutter mobile (`mobile/test/features/<feature>/`):** widget tests, Riverpod provider tests, and `go_router` deep-link tests when push navigation applies.
   - **React admin (`admin/src/features/<feature>/`):** unit/component tests for hooks, forms, loading/empty/error/permission states.
2. Include OtoGPT-specific edge cases where relevant:
   - B2C vehicle owner vs B2B fleet driver (read-only vehicle constraints)
   - Missing odometer (no odometer reading / `missingInputs: Km`, shown as `Kayıtlı değil`)
   - Idempotent/duplicate reminder prevention and invalid inputs
   - API error responses (401/403/404/422/500)
3. Write clean, deterministic tests following existing repo conventions. Never weaken assertions, skip tests, or add arbitrary sleeps/retries.
4. Run the test suite and static analysis/typecheck commands locally.
5. If implementation contradicts `spec.md` or fails after 3 fix attempts, stop and report the defect with repro steps instead of altering business requirements.

## Definition of Done
- Every acceptance criterion in `{TASK_ID}` is covered by at least one passing automated test.
- No production services, real user PII, or live FCM tokens are touched.
- Exact command outputs are captured in the **Evidence** block.

## Output Format
### Coverage Map
| Acceptance Criterion | Test File & Test Name | Status |
| --- | --- | --- |
| <criterion> | `<path>::<test_name>` | PASS / FAIL |

### Defects / Gaps Found
- `<file>:<line>` — Expected: `<...>`. Actual: `<...>`. Repro: `<...>`. (Or `None`.)

### Evidence
- `<exact command 1>` → `<exit code, pass/fail counts>`
- `<exact command 2>` → `<exit code, pass/fail counts>`
- Not run: `<check>` — `<reason>` (or `None`)
```
