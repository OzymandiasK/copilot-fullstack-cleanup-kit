# Copilot Full-Stack Cleanup Kit (VS Code + GitHub Copilot + GitLab)

Generic, behavior-preserving code cleanup kit for full-stack web apps (**Snowflake / Apache Airflow / PostgreSQL / FastAPI / Vue 3 + TypeScript + Pinia + ECharts / Keycloak / Nginx / Podman & OpenShift**) using **VS Code + GitHub Copilot** Agent Skills and `AGENTS.md`.

## What's Inside
- `README_START_HERE.md` — Exact step-by-step walkthrough (including private local-only setup via `.git/info/exclude`)
- `STARTER_PROMPTS.md` — Copy-paste Copilot prompts (Prompt 0 through Prompt 6)
- `CLEANUP_PLAYBOOK.md` — Verified 2025–2026 skills catalog, deterministic dead-code stack, and Agentic Engineering Patterns reference
- `AGENTS.md` + `backend/AGENTS.md` + `frontend/AGENTS.md` + `airflow/AGENTS.md` — Always-on & folder-scoped rules
- `.github/agents/auditor.agent.md` — Read-only architect/auditor custom agent (`target: github-copilot`)
- `.github/skills/*/SKILL.md` — 6 explicit slash skills (`disable-model-invocation: true`):
  - `/linear-walkthrough`
  - `/dead-code-audit`
  - `/code-simplifier`
  - `/triage-ai-review`
  - `/xlsx-report-parity`
  - `/spec-backfill`
- `.gitlab-ci.cleanup.yml` — Starter GitLab CI lint/dead-code/test ratchet

## Quick Start (Private Local Testing — No Commits Needed)
```bash
git clone https://github.com/OzymandiasK/copilot-fullstack-cleanup-kit.git /tmp/cleanup-kit
```
Then follow **`README_START_HERE.md`** to copy the files into your target repo and hide them privately with `.git/info/exclude`, and start with **Prompt 0** in **`STARTER_PROMPTS.md`**.
