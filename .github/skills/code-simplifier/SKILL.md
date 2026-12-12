---
name: code-simplifier
description: Simplify and clarify recently touched or targeted code for maximum human interpretability and stack best practices while strictly preserving 100% of existing behavior and UI/UX.
disable-model-invocation: true
argument-hint: "<file or module path>"
---

# Behavior-Preserving Code Simplifier

Adapted from Anthropic's `code-simplifier` principles and GitHub Copilot's `refactor` + `lean-comments` guidelines for VS Code + GitHub Copilot.

## Non-Negotiable Constraints
1. **First run the tests** covering the target file/module before making any edit.
2. **Preserve 100% of observable behavior:** identical API request/response shapes, SQL results, audit-trail entries, Excel export bytes/formulas, and Vue UI/UX layout & interactions.
3. **No new features or speculative abstractions.** Do not invent factories, plugin systems, or generic base classes for one-off logic.
4. **Stay strictly within the requested scope.** Do not touch unrelated files.

## Simplification Checklist
- **Flatten control flow:** Replace deep nested `if`/`else` blocks and nested ternaries with clean guard clauses and early returns.
- **Decompose god-functions & god-components:** Extract cohesive, well-named helper functions or composables (`use*.ts`) where each function does one obvious thing and fits on one screen.
- **Clarify names & types:** Replace cryptic variable names (`d`, `tmp`, `res2`) with domain-accurate names (`baseline_snapshot`, `computed_total`, `audit_record`). Tighten Python type hints / Pydantic v2 models and TypeScript types (eliminate unnecessary `any`).
- **Remove redundant wrappers & duplication:** Consolidate repeated calculations or query boilerplate without creating opaque indirection.
- **Lean comments:** Delete noisy AI-generated comments that restate the code (`# increment counter`); preserve or add concise comments explaining *why* a business invariant, rounding rule, or quirk exists.
- **Follow folder `AGENTS.md`:** Respect `backend/AGENTS.md`, `frontend/AGENTS.md`, and `airflow/AGENTS.md`.

## Verification & Reporting
After edits:
1. Re-run tests, linters (`ruff` / `eslint` / `vue-tsc`), and build checks.
2. Summarize in <= 10 bullets what became simpler, confirm zero behavioral changes, and keep the diff small enough for a human to review line-by-line in 5 minutes.
