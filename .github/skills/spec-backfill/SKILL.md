---
name: spec-backfill
description: Extract a clean EARS specification from ONE hopelessly tangled module (Session A read-only) so it can be cleanly regenerated in a fresh chat (Session B) against locked tests.
disable-model-invocation: true
argument-hint: "<bounded module path, e.g. backend/services/excel_export.py>"
---

# Selective Spec-Backfill (Only for Tangled "Black-Box" Modules)

Use this skill **only** when a single bounded module is too tangled for `/code-simplifier` to untangle cleanly (e.g., an overgrown Excel exporter, a complex calculation service, or a monolithic Vue view). **Do not use for whole-repo rewrites.**

## Strict Two-Session Guardrail
- **Session A (this skill — Read-Only):** Reads the legacy module + project docs and writes `docs/specs/modules/<module>/spec.md`. **Do NOT rewrite code in Session A.**
- **Session B (Brand-New Chat):** Reads **only** `AGENTS.md`, the human-approved `spec.md`, external OpenAPI/DB types, and locked tests — **excluding the old messy implementation file** — and writes a clean replacement behind the same interface.

## Session A Extraction Checklist
Inspect the target module and draft `docs/specs/modules/<module>/spec.md` with:
1. **Boundary & Interface Contract:** Exact function signatures, route paths, Pydantic/TS schemas, and DB tables touched (these stay 100% unchanged).
2. **Behavioral Requirements (EARS Format):**
   - `WHEN <event/condition>, THE SYSTEM SHALL <observable behavior>.`
   - Capture every business formula (totals, variances, rounding, null/zero handling), role/permission guard, and audit-log write.
3. **Discrepancies & Prototype Hacks List:** Flag places where the current code contradicts project docs or looks like an accidental workaround so a human can decide whether to preserve or fix it.
4. **Required Behavioral Lock Tests:** Exact pytest / `openpyxl` golden-master / Vitest / Playwright tests that must pass against the *old* module and be committed **before** Session B begins.

Stop after writing `spec.md` and ask the human to review and approve it before locking tests or starting Session B.
