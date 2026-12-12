---
name: dead-code-audit
description: Run deterministic dead-code analyzers (Knip, eslint-plugin-vue, vue-tsc, Ruff, Deptry, Vulture) and safely triage and strip dead code without altering functionality.
disable-model-invocation: true
argument-hint: "[frontend|backend|airflow|infra|all]"
---

# Zero-Regression Dead-Code Audit & Cleanup

**Golden Rule:** Deterministic tools find candidates -> Copilot triages false positives -> Automated tests prove zero behavioral drift. Never guess dead code by eyeballing files alone.

## Step 1: First Run the Tests (Baseline Gate)
Run the existing test, type-check, and build suite first. **Stop immediately** if the baseline is red or if Phase 0 locks (API OpenAPI diff, Excel golden-master test, core pytest/frontend build) are not passing.

## Step 2: Run Deterministic Analyzers for the Requested Scope
- **Frontend (Vue 3 / TS / Vite / Tailwind / Pinia):**
  - `npx knip --reporter json` (unused files, exports, types, npm dependencies)
  - `npx eslint .` (must include `eslint-plugin-vue` rules for `<template>` unused components/props/refs/vars)
  - `npx vue-tsc --noEmit`
- **Backend & Airflow (Python / FastAPI / Pydantic / pandas):**
  - `ruff check --select F401,F841,ARG,ERA .`
  - `deptry .` (run separately for backend vs. Airflow if requirements differ)
  - `vulture . vulture_whitelist.py --min-confidence 80` (or `deadcode --dry`)
- **Cross-Layer / Infra:**
  - Compare exported `app.openapi()` paths against frontend API client calls, Nginx `location` blocks, and Keycloak/health endpoints.
  - Cross-check declared env vars (Podman/OpenShift manifests, `.env*`, Nginx templates) against `os.getenv`/`BaseSettings` and `import.meta.env.VITE_*`.

## Step 3: Triage Every Finding Against Dynamic-Reference Risks
Present a Markdown table classifying every candidate as:
- `SAFE_DELETE` — proven unreferenced statically and dynamically.
- `NEEDS_RUNTIME_PROOF` — e.g., potentially orphaned API route, Nginx block, or DB table (do not delete without verifying usage logs or stakeholder confirmation).
- `FALSE_POSITIVE (WHITELIST)` — add to `vulture_whitelist.py` or `knip.json`.

Explicitly protect:
- FastAPI `@router.*`/`@app.*`, `Depends(...)`, middleware, lifespan/exception handlers.
- Pydantic `BaseModel`/`BaseSettings` fields, `@field_validator`, `@model_validator`, `Field(alias=...)`.
- `psycopg` dynamic row keys and **all applied database migrations**.
- Airflow top-level `DAG` objects, `@dag`/`@task`, Jinja SQL templates, XCom keys.
- Vue `<component :is>`, lazy routes, `app.component`/`app.directive`, Pinia `storeToRefs`/`$patch`, dynamic Tailwind classes, ECharts registrations, Keycloak OIDC callbacks.

## Step 4: Risk-Ordered Micro-Batches
Only after user approval of the triage table, remove dead code in separate small commits in this exact order, re-running the full baseline gate after **every** batch:
1. Unused local imports & variables (`ruff`, `eslint`)
2. Unused dependencies (`deptry`, `knip`)
3. Dead Vue components/files/TS exports
4. Dead Python functions/helpers/modules
5. Orphaned API routes / Nginx / env vars (only after confirmation)
