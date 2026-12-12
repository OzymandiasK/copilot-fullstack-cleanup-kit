---
name: linear-walkthrough
description: Produce an evidence-backed, sequential file-by-file walkthrough of a subsystem to pay down cognitive debt and identify black-box cleanup targets before editing code.
disable-model-invocation: true
argument-hint: "<subsystem, e.g. excel-export | adjustments | airflow-etl | frontend-views>"
---

# Linear Walkthrough (Cognitive Debt Audit)

Inspired by Simon Willison's *Agentic Engineering Patterns*: never refactor code you cannot explain cleanly in two minutes.

## Rules
- **Read-only.** Do not modify any code during this skill.
- **Cite exact file paths, function names, and line ranges** for every step. Never narrate from memory.
- **Keep it linear.** Follow the actual runtime execution path from entry point to final output/storage.

## Procedure
1. **Locate the Entry Point** for the requested subsystem (HTTP route, Vue router view, Airflow DAG, or CLI entrypoint).
2. **Trace Step-by-Step:**
   - Inputs, authentication/role checks, and validation schemas.
   - Core business calculations, state transitions, and rounding/null edge cases.
   - Database reads/writes, audit-trail entries, and side effects (Excel export, API responses).
3. **Score Human Interpretability** for each file touched:
   - `CLEAR` — a new teammate can understand it in <2 minutes.
   - `CLUTTERED` — understandable, but noisy (dead helpers, long functions, weak types, redundant comments).
   - `BLACK_BOX` — hard to follow, deeply nested, mixed concerns (SQL + HTTP + formatting in one file), or fragile implicit coupling.
4. **Output a Concise Markdown Report** with:
   - End-to-end flow diagram (Mermaid `flowchart LR`).
   - Step-by-step trace table (`Step | File:Lines | Responsibility | Clarity Score`).
   - **Top 3 Cleanup Targets** (strictly behavior-preserving — no new features) and any **existing test coverage gaps** to lock before refactoring.
