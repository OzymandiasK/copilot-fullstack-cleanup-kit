# Start Here: Exact Step-by-Step Cleanup Walkthrough (VS Code + GitHub Copilot + GitLab)

This bundle is designed for a **pre-production, local + GitLab** full-stack app (Snowflake, Airflow, PostgreSQL, FastAPI, Vue 3/TS/Pinia/ECharts, Keycloak, Nginx, Podman/OpenShift) where the goal is strictly:
- **Zero new features**
- **Identical infrastructure, tech stack, and end-result UI/UX**
- **Zero dead code + clean, human-interpretable, best-practice code**

> **Copy-paste prompts for every step live in [`STARTER_PROMPTS.md`](./STARTER_PROMPTS.md).**

---

## Before You Touch Code: What to Do with the Existing AI Code Review?

**Do NOT apply the existing AI review before installing this bundle — and do NOT throw it away either.**

1. **Why not apply it first?** Without your baseline tests (Phase 0) and deterministic dead-code scan, applying review edits first risks silently breaking working behavior, spending time refactoring code that is actually **dead**, or accepting unverified AI suggestions.
2. **How to use it properly:** Treat the old review as a **candidate backlog**. Once Steps 1–4 below are complete (bundle installed -> cognitive-debt walkthrough -> tests locked -> dead code removed), run `/triage-ai-review` (**Prompt 4** in `STARTER_PROMPTS.md`). It verifies every review point against real code and sorts it into:
   - **Bucket A (`BUG / SECURITY / AUDIT RISK`):** Fix first with a Red/Green test.
   - **Bucket B (`CLARITY / BEST-PRACTICE`):** Fold into Step 6 (`/code-simplifier`) micro-MRs.
   - **Bucket C (`DEAD CODE`):** Already deleted — skip.
   - **Bucket D (`SCOPE CREEP / FALSE POSITIVE`):** Discard.

---

## Step 1: Install the Bundle Privately First (Zero Git Noise)

You can test the entire bundle **100% privately on your workstation** (invisible to `git status`, never touching `.gitignore`, never pushed to GitLab) while getting full VS Code + GitHub Copilot discovery:

1. Copy the kit files into the **root** of your repository (keep a backup copy outside the repo):
   ```text
   AGENTS.md                                  # Root repo rules (read by VS Code Copilot & GitLab Duo)
   backend/AGENTS.md                          # Backend FastAPI/psycopg/Pydantic rules
   frontend/AGENTS.md                         # Frontend Vue 3/TS/Pinia/ECharts rules
   airflow/AGENTS.md                          # Airflow DAG & pandas rules
   .github/agents/auditor.agent.md            # Read-only auditor agent
   .github/skills/linear-walkthrough/SKILL.md # /linear-walkthrough
   .github/skills/dead-code-audit/SKILL.md    # /dead-code-audit
   .github/skills/code-simplifier/SKILL.md    # /code-simplifier
   .github/skills/triage-ai-review/SKILL.md   # /triage-ai-review
   .github/skills/spec-backfill/SKILL.md      # /spec-backfill (only for hopelessly tangled modules)
   .github/skills/xlsx-report-parity/SKILL.md # /xlsx-report-parity
   .gitlab-ci.cleanup.yml                     # Starter jobs to merge into .gitlab-ci.yml later
   README_START_HERE.md                       # This guide
   STARTER_PROMPTS.md                         # Exact copy-paste Copilot prompts
   CLEANUP_PLAYBOOK.md                        # Reference catalog & tooling guide
   ```
2. **Option A — Private per-repo testing (Recommended):** Append these lines to **`.git/info/exclude`** (lives strictly inside local `.git/`, never committed or shared; adjust `backend/`/`frontend/`/`airflow/` if your folder names differ):
   ```text
   # Local-only Copilot cleanup bundle (private, never pushed)
   AGENTS.md
   backend/AGENTS.md
   frontend/AGENTS.md
   airflow/AGENTS.md
   .github/agents/auditor.agent.md
   .github/skills/
   .gitlab-ci.cleanup.yml
   README_START_HERE.md
   STARTER_PROMPTS.md
   CLEANUP_PLAYBOOK.md
   ```
   Run `git status` — it should report **`nothing to commit, working tree clean`**.
   *(Guardrail: avoid `git clean -fdx` while using `.git/info/exclude` since it removes ignored files. When you're happy with the workflow later, simply delete those lines from `.git/info/exclude` to commit the setup for your team.)*
   - *Option B (Zero `.github/` files in the repo):* Copy `.github/skills/*` into `~/.copilot/skills/` (Windows: `%USERPROFILE%\.copilot\skills\`) and `auditor.agent.md` into `~/.copilot/agents/` (Windows: `%USERPROFILE%\.copilot\agents\`), keeping only `AGENTS.md` files hidden via `.git/info/exclude`.
3. In VS Code, run **Command Palette → `Chat: Open Customizations`** and type `/` in Copilot Chat to verify all 6 skills and `auditor` load.
4. **Run Prompt 0 from `STARTER_PROMPTS.md`** (with the read-only `auditor` agent) to confirm your repo's real paths, test commands, and `.git/info/exclude` alignment.

---

## Step 2: Pay Down Cognitive Debt First — Linear Walkthroughs (Day 1)

Use **Prompt 1** (`auditor` agent + `/linear-walkthrough`) once per core slice in **separate fresh chat sessions**:
1. Airflow ETL
2. Backend domain services & approval/audit flows
3. Excel export
4. Frontend views & Pinia stores

Save the ranked list of `BLACK_BOX` and `CLUTTERED` files — that is your exact cleanup roadmap.

---

## Step 3: Lock Behavior Before Deleting Anything — Phase 0 Safety Net (Days 2–3)

Create branch `chore/behavioral-lock-tests` and run **Prompt 2** from `STARTER_PROMPTS.md`:
1. **API Contract Lock:** Export `app.openapi()` to `docs/contracts/openapi-baseline.json` + `oasdiff breaking`.
2. **Excel Export Golden Master:** Run `/xlsx-report-parity <path-to-excel-module>` (`pytest` + `syrupy` + `openpyxl`, Red/Green verified).
3. **Auth, Audit Trail & Airflow Lock:** Role permissions (401/403/200), PostgreSQL audit-trail rows, `DagBag` zero-import-errors, and pure pandas transform fixtures.
4. **Frontend Smoke Lock:** `vue-tsc --noEmit`, `eslint` (`eslint-plugin-vue`), `npm run build`, and basic Playwright smoke checks.

Commit and merge this branch. **From this point on, open every Copilot session with: `"First run the tests."`**

---

## Step 4: Deterministic Dead-Code Sweep (Days 4–5)

Install mature static analyzers (`knip`, `eslint-plugin-vue`, `vue-tsc`; `ruff`, `deptry`, `vulture`), then run **Prompt 3** (`/dead-code-audit`) separately for `frontend`, `backend`, `airflow`, and `infra`:
1. Review the triage table (`SAFE_DELETE` / `NEEDS_RUNTIME_PROOF` / `FALSE_POSITIVE (WHITELIST)`).
2. Add false positives to `vulture_whitelist.py` / `knip.json`.
3. Delete dead code in small, risk-ordered GitLab MRs (imports -> unused deps -> dead Vue files/exports -> dead Python helpers -> confirmed orphaned routes/env vars), re-running Step 3 tests after every MR.

---

## Step 5: Triage the Existing AI Review (Day 6)

Run **Prompt 4** (`auditor` agent + `/triage-ai-review <path-to-review.md>`):
1. **Fix Bucket A (`BUG / SECURITY / AUDIT RISK`) immediately** in small focused MRs with a Red/Green test for each fix.
2. **Add Bucket B (`CLARITY / BEST-PRACTICE`)** to your Step 6 module list.
3. **Archive Buckets C & D** (dead code / scope creep).

---

## Step 6: Module-by-Module Simplification & Best Practices (Week 2+)

Work through your `CLUTTERED` and `BLACK_BOX` files **one bounded module per branch/MR**:
- **90% of modules:** Run **Prompt 5** (`"First run the tests."` + `/code-simplifier <module-path>` + approved Bucket B items).
- **Only 1–2 hopelessly tangled files:** Run **Prompt 6** — strict **Session A** (read-only `/spec-backfill`) followed by a **brand-new Session B** (clean-room rebuild from `AGENTS.md` + `spec.md` + contracts without showing it the old spaghetti).
- **Golden Merge Rule:** Keep every GitLab MR small enough that you personally read and understand every changed line before merging.

---

## Step 7: Lock the Ratchet in `.gitlab-ci.yml` (When Ready to Share with Team)

Remove the bundle paths from `.git/info/exclude`, commit `AGENTS.md` and `.github/` if you want the team to share them, and merge `.gitlab-ci.cleanup.yml` into `.gitlab-ci.yml` so every future Merge Request automatically blocks dead code and regressions.
