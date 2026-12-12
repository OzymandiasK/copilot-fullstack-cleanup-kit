# Repository Guidelines (`AGENTS.md`)

> Drop this file at the root of your repository. VS Code GitHub Copilot (and GitLab Duo) loads it automatically.

## Scope & Core Mandate
This codebase is undergoing a **behavior-preserving cleanup and maintainability pass** before wider deployment.

- **No new features.** Do not add new product capabilities, new endpoints, or speculative abstractions.
- **Preserve UI/UX and outputs identically.** Existing user flows, visual layout, calculations, permissions, audit trails, and Excel export structure must remain unchanged.
- **Optimize for human interpretability.** Code must be straightforward for any team engineer to read, trace, and modify in minutes. Prefer plain, boring, idiomatic code over clever indirection.
- **First run the tests.** Start every coding session by running the existing test and lint suite to confirm the baseline before editing a single line.

## Architecture & Immutable Invariants
- **Stack:** Snowflake (source warehouse) → Apache Airflow (weekly Python/pandas/SQL ETL) → PostgreSQL → Python & FastAPI (`psycopg`, Pydantic v2) → Vue 3 (TypeScript, Vite, Tailwind CSS, Pinia, ECharts) → Keycloak (OIDC) → Nginx → Podman / OpenShift.
- **Read-only baseline snapshots:** Scheduled warehouse loads are immutable baselines; never overwrite historical source snapshots in place.
- **User overrides & calculations:** Preserve all domain formulas, rounding rules, and variance calculations verbatim.
- **Approval & audit trail:** Finalized/approved records are immutable and must preserve complete audit-trail rows in PostgreSQL.
- **Schema & deployment boundaries:** Never delete or rewrite applied database migrations. Do not alter Keycloak OIDC realm assumptions, Nginx proxy routing, or OpenShift/Podman non-root security settings unless explicitly asked.

## Working Rules for AI Coding Agents
1. **Small, single-purpose diffs only.** One cleanup concern per branch/Merge Request (e.g., unused imports, splitting one oversized module, typing one store).
2. **Never delete code from static guesses alone.** Run deterministic analyzers (`knip`, `eslint`, `vue-tsc`, `ruff`, `deptry`, `vulture`) first, then verify dynamic references before deleting.
3. **Red/Green verification for new tests.** When adding characterization tests, prove each new test fails if the invariant breaks before trusting it.
4. **Lean comments.** Remove redundant "what" comments narrating obvious code; keep concise "why" comments explaining business rules, rounding conventions, and non-obvious edge cases.
5. **Update docs as you clean.** When splitting or simplifying a module, update architecture docs and folder `AGENTS.md` files in the same MR.
