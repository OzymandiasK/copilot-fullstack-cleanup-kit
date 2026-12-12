# Copy-Paste Copilot Prompts (Work Computer Kickoff Guide)

Use these exact prompts in **VS Code GitHub Copilot Chat** in order. Start a **brand-new chat session** for each prompt so the context window stays crisp and focused.

---

## Prompt 0 — Very First Prompt After Installing (Read-Only Sanity Check)

> **Select agent:** `auditor` (read-only)

```text
Inspect this repository's directory structure, existing documentation, package.json / pyproject.toml / requirements files, and existing test suites. Do NOT edit any files.

1. Confirm whether the folder layout matches our AGENTS.md paths (`backend/`, `frontend/`, `airflow/`) and list exact adjustments needed if our folder names differ.
2. List the exact test, lint, and build commands currently configured in this repo.
3. Identify the 4 main subsystems we should walk through first (ETL/Airflow, backend API & audit logic, Excel export, frontend views/stores) with their exact entry-point file paths.
4. Confirm whether any `.git/info/exclude` entries need adjusting so our local cleanup bundle stays completely invisible to `git status`.
```

---

## Prompt 1 — Cognitive Debt Audit (Linear Walkthroughs)

> **Select agent:** `auditor` (read-only). Run **one fresh chat per subsystem** using the entry points from Prompt 0.

```text
/linear-walkthrough <subsystem-name, e.g. excel-export>

Focus strictly on `<entry-point-path>`. Do not edit any files. Cite exact file paths and line ranges for every step, score each file (`CLEAR`, `CLUTTERED`, or `BLACK_BOX`), and list the top 3 behavior-preserving cleanup targets plus any missing test coverage we must lock first.
```

---

## Prompt 2 — Lock Existing Behavior (Phase 0 Safety Net)

> **Select agent:** Default Copilot Agent. Run on a clean feature branch (`chore/behavioral-lock-tests`).

```text
First run the existing tests and build checks to verify our current baseline.

We are strictly preserving 100% of existing behavior and UI/UX (zero new features). Help me build our Phase 0 behavioral lock before any dead-code removal or refactoring:
1. Export FastAPI `app.openapi()` to `docs/contracts/openapi-baseline.json` and show the `oasdiff breaking` command to lock our API contract.
2. Run `/xlsx-report-parity <path-to-excel-export-module>` to create a deterministic `pytest` + `syrupy` + `openpyxl` golden-master test for our Excel export.
3. Add characterization tests for role/permission guards, audit-trail rows in PostgreSQL, and Airflow `DagBag` zero-import-errors.
4. Verify `vue-tsc --noEmit`, `eslint` (with `eslint-plugin-vue`), and `npm run build` pass cleanly.

Apply Red/Green verification to every new test (prove it fails when an invariant breaks before trusting it). Keep changes strictly to test/contract files — do not refactor application code yet.
```

---

## Prompt 3 — Deterministic Dead-Code Sweep

> **Select agent:** Default Copilot Agent. Run **one fresh chat per scope** (`frontend`, `backend`, `airflow`, `infra`).

```text
First run the tests.

Now run `/dead-code-audit <frontend|backend|airflow|infra>`.

Stop after producing the triage table (`SAFE_DELETE` / `NEEDS_RUNTIME_PROOF` / `FALSE_POSITIVE (WHITELIST)`) and wait for my approval before deleting any code. Do not touch applied database migrations, and double-check all FastAPI/Pydantic/Airflow/Vue/Pinia/Keycloak dynamic references.
```

---

## Prompt 4 — Triage Your Existing AI Code Review

> **Select agent:** `auditor` (read-only). Run **after** Prompt 3 (dead-code removal) so you don't waste time reviewing dead code.

```text
/triage-ai-review <path-to-your-existing-review.md>

Verify every single review item against the actual current codebase (after our dead-code sweep). Sort every item into Bucket A (`BUG / SECURITY / AUDIT RISK`), Bucket B (`CLARITY / BEST-PRACTICE`), Bucket C (`DEAD CODE`), or Bucket D (`DISCARD / SCOPE CREEP / FALSE POSITIVE`). Do not edit any files.
```

*(Then fix **Bucket A** items first in small Red/Green MRs before starting Prompt 5.)*

---

## Prompt 5 — Module-by-Module Simplification (90% of Cleanup)

> **Select agent:** Default Copilot Agent. **One bounded module per fresh chat and GitLab MR.**

```text
First run the tests.

Now run `/code-simplifier <path-to-one-module-or-component>`.

Also apply these approved Bucket B clarity items for this module (if any):
- <paste 1–3 approved items or write "None">

Hard constraints: zero new features, 100% identical API/Excel/audit behavior and UI/UX, small human-readable diff I can review line-by-line in 5 minutes. Re-run all tests, linters, and build checks when done.
```

---

## Prompt 6 — Selective Clean-Room Module Rewrite (Only for 1–2 Hopelessly Tangled Files)

Only use this if a single `BLACK_BOX` file is too messy for Prompt 5. **Strictly split into two separate chats.**

### Session A — Read-Only Spec Extraction (`auditor` agent)
```text
/spec-backfill <path-to-tangled-module>

Draft `docs/specs/modules/<module-name>/spec.md` using EARS requirements, list any code-vs-doc discrepancies, and verify whether our existing Phase 0 tests cover every invariant. Do NOT edit implementation code.
```

### Session B — Brand-New Chat Window (Default Copilot Agent — Exclude Old Code)
```text
First run the tests.

Using ONLY `AGENTS.md`, `docs/specs/modules/<module-name>/spec.md`, our OpenAPI/DB schema types, and the existing characterization tests — and WITHOUT reading or copying the old messy implementation — write a clean, idiomatic, human-interpretable replacement for `<module-name>` behind the exact same public interface.

Re-run the full test suite (including golden-master / `oasdiff` checks) and keep the diff clean and well-structured.
```
