# Full-Stack AI Cleanup Reference Playbook (VS Code + GitHub Copilot + GitLab)

> Sanitized reference companion to `README_START_HERE.md` covering verified 2025–2026 Agent Skills, dead-code ("doctor") tooling, Simon Willison's Agentic Engineering Patterns, and VS Code Copilot harness mechanics.

---

## 1. Late-2026 VS Code + GitHub Copilot Harness Essentials

- **Copilot Harness vs. Legacy Local Harness:** VS Code is deprecating the Local harness (removal scheduled Feb 2027). Do **not** create new `.github/prompts/*.prompt.md` files or `.vscode/mcp.json` (`"servers"` + `${input:...}`). Use **Agent Skills** (`.github/skills/<name>/SKILL.md` with `disable-model-invocation: true` for explicit `/cmd` slash workflows), **Custom Agents** (`.github/agents/*.agent.md` with `target: github-copilot`), and **`AGENTS.md`** (root + nested subfolders).
- **GitLab Compatibility:** VS Code Copilot discovers `AGENTS.md`, `.github/skills/`, and `.github/agents/` purely from the local filesystem even when your remote is GitLab. GitLab ignores `.github/`, and GitLab Duo also reads `AGENTS.md`.
- **Official Docs:**
  - https://code.visualstudio.com/docs/agent-customization/agent-skills
  - https://code.visualstudio.com/docs/agents/reference/agent-skills-reference
  - https://code.visualstudio.com/docs/agent-customization/custom-agents
  - https://docs.github.com/en/copilot/concepts/customizations/agent-skills
  - https://agentskills.io/specification

---

## 2. Verified Public Skills Catalog (Anthropic, GitHub, Vendor)

### Anthropic Portable Skills (`https://github.com/anthropics/skills`)
- **`xlsx`** (`skills/xlsx/SKILL.md`): `openpyxl`/`pandas` formula & workbook verification (uses LibreOffice `soffice` in `recalc.py`; run inside local Podman if LibreOffice is unavailable on the workstation).
- **`webapp-testing`** (`skills/webapp-testing/SKILL.md`): Playwright E2E test authoring + local server lifecycle patterns.
- **`doc-coauthoring`** (`skills/doc-coauthoring/SKILL.md`): Structured spec & architecture doc authoring (100% pure Markdown).
- **`frontend-design`** (`skills/frontend-design/SKILL.md`): Clean UI/hierarchy rules (100% pure Markdown).
- **`skill-creator`** (`skills/skill-creator/SKILL.md`): Meta-skill for writing and tuning new `SKILL.md` files.

### Anthropic Official Claude Code Plugins (`https://github.com/anthropics/claude-plugins-official`)
- **`code-simplifier`** (`plugins/code-simplifier/agents/code-simplifier.md`): Behavior-preserving simplification (already adapted into this bundle's `.github/skills/code-simplifier/SKILL.md`, with `model: opus` and `CLAUDE.md` removed).
- **`claude-md-management`** (`plugins/claude-md-management/skills/claude-md-improver/SKILL.md`): Instruction freshness auditing (point to `AGENTS.md`).
- **`pr-review-toolkit`** & **`security-guidance`**: Extract Markdown review/security checklists; do not blind-copy Claude `hooks/hooks.json`.

### GitHub Official Copilot Catalog (`https://github.com/github/awesome-copilot`)
- Cleanup: `skills/refactor/SKILL.md`, `skills/ruff-recursive-fix/SKILL.md`, `skills/lean-comments/SKILL.md`
- Specs & Architecture: `skills/architecture-blueprint-generator/SKILL.md`, `skills/create-specification/SKILL.md`
- PostgreSQL & Review: `skills/postgresql-optimization/SKILL.md`, `skills/postgresql-code-review/SKILL.md`, `skills/code-review/SKILL.md`, `skills/security-review/SKILL.md`

### Vendor Stack Skills
- **FastAPI:** `https://github.com/fastapi/fastapi/tree/master/fastapi/.agents/skills/fastapi` *(Move to `.github/skills/fastapi/SKILL.md` and remove FastAPI Cloud + `app.frontend()` lines for Nginx/OpenShift setups.)*
- **Vue 3 / TS / Pinia:** `https://github.com/vuejs-ai/skills` (`vue-best-practices`, `vue-pinia-best-practices`, `vue-router-best-practices`, `vue-testing-best-practices`)
- **PostgreSQL:** `https://github.com/supabase/agent-skills` (`supabase-postgres-best-practices`, ignore Supabase RLS lines) or `https://github.com/microsoft/postgres-skills` (ignore Azure/MCP lines)
- **Airflow:** `https://github.com/astronomer/agents` (`skills/airflow/SKILL.md`, keep DAG authoring/testing, ignore `af` CLI ops)

---

## 3. "Doctor" Tools Reality Check vs. Enterprise Dead-Code Stack

- **`react-doctor` (`millionco/react-doctor`):** The viral 2026 tool (~15k stars), but **React-only** — does not support Vue 3 or Python.
- **`vue-doctor` (`geoql/doctor` / `healerlab/vue-doctor`), `python-doctor`, `fastapi-doctor`, `RepoDoctor`:** Early community/indie wrappers. Fine for quick local inspiration, **not** recommended as enterprise CI gates.
- **Claude Code `/doctor`:** Only diagnoses Claude Code's own CLI setup — not a repository dead-code cleaner.
- **Recommended Mature Analyzers (Use Directly):**
  - **Vue 3 / TS / Vite / Tailwind / Pinia:** [Knip](https://github.com/webpro-nl/knip) (`v5.67+` supports Vue SFCs + Tailwind v4), [`eslint-plugin-vue`](https://eslint.vuejs.org/) (mandatory — Oxlint skips Vue `<template>` cross-analysis for unused vars), `vue-tsc --noEmit`, `rollup-plugin-visualizer` (catch non-tree-shaken ECharts imports).
  - **Python / FastAPI / Airflow:** [Ruff](https://github.com/astral-sh/ruff) (`F401,F841,ARG,ERA`), [Deptry](https://github.com/fpgmaas/deptry), [Vulture](https://github.com/jendrikseipp/vulture) (`--min-confidence 80` + checked-in whitelist) or [`deadcode`](https://github.com/albertas/deadcode) (TOML decorator ignores), [Skylos](https://github.com/duriantaco/skylos) (optional local trial for FastAPI/Pydantic).
  - **Contracts & Snapshots:** [`oasdiff`](https://github.com/oasdiff/oasdiff) (OpenAPI breaking-change lock), [`syrupy`](https://github.com/syrupy-project/syrupy) + `openpyxl` (Excel export golden master).
  - **Infra:** [Hadolint](https://github.com/hadolint/hadolint) (Containerfiles), [KubeLinter](https://github.com/stackrox/kube-linter) (OpenShift YAML), `nginx -t`, [dotenv-linter](https://github.com/dotenv-linter/dotenv-linter).

---

## 4. Simon Willison's Agentic Engineering Patterns & Selective Regeneration

Key patterns from `https://simonwillison.net/guides/agentic-engineering-patterns/` applied directly to a cleanup-only, zero-new-features workflow:
1. **Pay down cognitive debt:** Use **Linear Walkthroughs** (grounded in real file lines and command output) and throwaway **Interactive Explanations** so humans truly understand every layer before editing.
2. **First run the tests + Red/Green TDD:** Begin every agent session by running tests; prove every new characterization test can fail before trusting a green pass.
3. **AI should help us produce better code:** Mechanize tedious cleanup (splitting god-files, renaming consistently, tightening types, eliminating duplication) behind locked tests.
4. **Agentic manual testing:** Combine automated tests with Playwright/browser verification to guarantee zero visual/UX drift.
5. **Anti-pattern — never inflict unreviewed code:** Keep GitLab MRs small, single-purpose, and personally read line-by-line before merging.
6. **Selective Spec-Backfill (Phoenix Architecture / [OpenSpec 2.0](https://github.com/Fission-AI/OpenSpec) / [GitHub Spec Kit](https://github.com/github/spec-kit)):** Skip a full-repo rewrite when architecture and UI/UX already work; reserve clean-room two-session regeneration strictly for 1–2 hopelessly tangled modules behind locked contracts.
