---
name: triage-ai-review
description: Triage an existing AI code review against the real codebase and cleanup goals, sorting suggestions into real bugs, clarity refactors, dead code, or scope creep to discard.
disable-model-invocation: true
argument-hint: "<path to review markdown file or pasted review text>"
---

# Triage an Existing AI Code Review

Use this skill **after** establishing baseline tests and running `/dead-code-audit` so you never waste time polishing dead code or accepting unverified AI review advice.

## Rules
- **Verify every claim against actual source files.** Prior AI reviews frequently hallucinate issues, misread framework wiring, or suggest unnecessary rewrites.
- **Enforce the project's cleanup-only mandate:** no new features, no UI/UX changes, no speculative architecture overhauls.

## Procedure
For every suggestion in the provided review:
1. Open the referenced file and line range to confirm whether the issue actually exists today.
2. Check whether the code was already flagged for deletion by `/dead-code-audit`.
3. Assign each item to exactly **one** bucket:
   - **`A — BUG / SECURITY / AUDIT RISK`** (Fix first, with a Red/Green test): e.g., SQL injection, missing Keycloak role guard, broken audit-trail write, data-loss bug, race condition.
   - **`B — CLARITY / BEST-PRACTICE REFACTOR`** (Fold into scoped `/code-simplifier` MRs): genuinely improves human readability, typing, error handling, or separation of concerns without altering behavior.
   - **`C — DEAD CODE`** (Skip): code will be deleted in the dead-code sweep.
   - **`D — DISCARD / SCOPE CREEP / FALSE POSITIVE`**: suggests new features, changes UI/UX, introduces premature abstraction, or is factually wrong about the codebase.
4. Output a single prioritized triage table (`# | Source File | Review Suggestion | Verified? | Bucket | Recommended Next Action`) so the developer can approve Buckets A & B and cleanly close out C & D.
