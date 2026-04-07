# PRP: Databricks SDLC and CI/CD Support

## Objective

Add comprehensive Databricks development lifecycle support to the AI code template as an optional, additive layer. This includes: rules for DAB configuration, notebook conventions, and testing strategy; reference patterns for MCP and CLI usage; documentation for the full lifecycle and project initialization; GitHub Actions workflow templates for three-tier deployment (dev/staging/prod); and modifications to the `/init` command to conditionally set up Databricks when a project's seed specifies it. The implementation must not affect non-Databricks projects.

## Ticket Reference

GitHub Issue #5

## MUST READ

- `file: .claude/PLANNING.md` — `why: architecture and constraints for this project`
- `file: .claude/CLAUDE.md` — `why: coding standards, DLC definition, command table, template structure`
- `file: .claude/commands/init.md` — `why: the init flow structure (Steps 3a–3n) where Databricks step 3o will be inserted`
- `file: .claude/rules/databricks-notebooks.md` — `why: existing Databricks notebook conventions to refresh and update`
- `file: .claude/examples/patterns/databricks-cli.md` — `why: existing CLI patterns to slim down for CI/debug focus`
- `file: .claude/scripts/validate.sh` — `why: validation pipeline structure — no changes needed but must understand how integration tests are skipped`
- `file: .claude/scripts/init-project.sh` — `why: placeholder validation — new template files must not leave unresolved placeholders`
- `file: .claude/rules/_README.md` — `why: rule file format conventions (frontmatter, path scoping)`
- `file: .claude/docs/_README.md` — `why: doc file format conventions (YAML header block, scout pattern)`
- `file: .claude/examples/_README.md` — `why: pattern file format conventions`
- `file: .claude/settings.local.json` — `why: permissions structure — Databricks CLI permissions already exist`
- `url: https://github.com/databricks-solutions/ai-dev-kit` — `why: source for cherry-picked content (bundles, unity-catalog, jobs skills)`
- `url: https://docs.databricks.com/aws/en/dev-tools/ci-cd/github` — `why: GitHub Actions integration reference`
- `url: https://docs.databricks.com/aws/en/dev-tools/ci-cd/best-practices` — `why: official CI/CD best practices`
- `url: https://pypi.org/project/databricks-mcp-server/` — `why: MCP server package for .mcp.json config`

## CRITICAL

- **This is a TEMPLATE repo.** Not all projects use Databricks. Every Databricks-related addition must be either: (a) a rule/pattern/doc that sits inert when no matching files exist, or (b) a template file created conditionally during `/init` only when the seed mentions Databricks. Non-Databricks projects must be completely unaffected.
- **Do NOT install the Databricks AI Dev Kit skills wholesale.** 29 skills + 50+ MCP tools overloads agent context. Cherry-pick only essential content into our rules format (path-scoped, auto-loaded only when relevant).
- **Existing `databricks-notebooks.md` and `databricks-cli.md` are NOT battle-tested.** They were assembled from online sources and ad-hoc debugging. Refresh them against current best practices — keep patterns that are correct, discard or fix ones that aren't. Validate all code examples.
- **The `init-project.sh` placeholder scanner will flag `{{PLACEHOLDER}}` markers.** Any new template files (`databricks.yml`, `.mcp.json`, workflow YAMLs) that contain `{{PLACEHOLDER}}` markers must be excluded from the scanner OR be populated during init step 3o so no placeholders remain.
- **Profile-based auth, not environment variables.** Users may run multiple projects in parallel. The `.mcp.json` references a named Databricks CLI profile. The `databricks-init.md` guide documents the convention: profile name = `<project-name>-dev`.
- **GitHub Actions workflows need path filters.** Deploy workflows must not trigger on documentation-only changes. Use `paths:` filters for `src/**`, `resources/**`, `databricks.yml`, `tests/**`.
- **Rule file `databricks-testing.md` is scoped to `tests/**` which matches ALL projects.** The rule content must self-gate: open with "These conventions apply when the project uses Databricks (indicated by `databricks.yml` in the project root)."
- **MCP `defer_loading: true` is essential.** Without it, 50+ tool definitions flood Claude's context at startup.
- **DAB `python_file` paths are relative to the YAML file location**, not the bundle root. When job definitions are in `resources/`, paths must navigate up (e.g., `../../src/my_script.py`).
- **Notebooks committed to repo must use Databricks format** (`.py` with `# Databricks notebook source` header and `# COMMAND ----------` separators), NOT Jupyter `.ipynb` format. This produces clean diffs in git.
- **The `databricks.yml` template file goes in the project root**, not under `.claude/`. It is a first-class project config file like `pyproject.toml` or `Dockerfile`. But it only exists in Databricks projects — created during `/init` step 3o.
- **The `.mcp.json` template file also goes in the project root.** Same conditional creation during `/init`.

## Security Considerations

- No Databricks tokens, secrets, or workspace URLs in committed files. The `.mcp.json` references a profile name only — credentials live in `~/.databrickscfg` (gitignored by default).
- GitHub Actions use service principal auth. Secrets (`DATABRICKS_HOST`, `DATABRICKS_TOKEN` or `DATABRICKS_CLIENT_ID`/`DATABRICKS_CLIENT_SECRET`) are stored as GitHub repository/environment secrets, never in workflow files.
- OIDC federation is the recommended auth method for GitHub Actions (avoids storing tokens). Document as preferred, with PAT/service principal as fallback.
- Unity Catalog enforces data governance. The MCP server respects existing UC permissions — the AI agent can only access what the user's identity allows.

## External Constraints

- Databricks CLI v0.280+ required (supports DABs GA features).
- MCP server package `databricks-mcp-server` available via PyPI/uvx.
- GitHub Actions uses `databricks/setup-cli@main` for CLI installation.
- `mode: development` on dev targets auto-prefixes resource names with `[dev username]` and pauses cron schedules.
- `source: WORKSPACE` is required on all spark_python_task entries or Databricks looks for files on DBFS.

## Data Models

No data model changes. This PRP modifies only documentation, rules, patterns, templates, and CI/CD configuration.

## Implementation Tasks

### Phase 1: Rules (auto-loaded by path)

1. MODIFY — `.claude/rules/databricks-notebooks.md`. Refresh the entire file against current Databricks best practices. Keep the sys.path dual-context pattern (validate it still works), the Delta concurrent write pattern, and the ruff/mypy config. Add: EDA workflow conventions (autopilot via MCP text-only iteration then compile to notebook; manual via Genie Code then commit notebook to repo; handoff between modes). Add: notebook origination convention (notebooks originate in repo, deploy to workspace via DAB, user edits in Databricks UI, exports back, commits). Update the `paths:` frontmatter — keep `src/eda/**` and `notebooks/**` as-is.

2. CREATE — `.claude/rules/databricks-bundles.md`. New rule file with frontmatter `paths: ["databricks.yml", "resources/**", "bundle.*.yml"]`. Content cherry-picked from the AI Dev Kit `databricks-bundles` and `databricks-jobs` skills, adapted to our format. Must cover: `databricks.yml` structure (bundle, workspace, variables, targets, sync, include sections); multi-target setup (dev with `mode: development`, staging with shared root_path, prod with `run_as` service principal); resource definitions for jobs (spark_python_task, notebook_task, `source: WORKSPACE`, `existing_cluster_id` at task level); `sync.include` for notebooks and utility scripts; variable substitution patterns (`${var.catalog}`, `${bundle.name}`, `${bundle.target}`); `presets.name_prefix` behavior; common validation errors and fixes.

3. CREATE — `.claude/rules/databricks-testing.md`. New rule file with frontmatter `paths: ["tests/**"]`. Opens with self-gate: "These conventions apply when the project uses Databricks (indicated by `databricks.yml` in the project root)." Content covers the layered testing strategy: Layer 1 — local unit tests (pytest, pure Python, no Spark, test transforms/validation/parsing); Layer 2 — MCP quick-test during development (`execute_code`/`execute_sql` for fast feedback, no commit needed); Layer 3 — CI integration tests as DAB test jobs (triggered by GitHub Actions after deploy, run pytest on cluster against test fixtures in test catalog/schema); Layer 4 — DLT expectations for runtime data quality. Includes: what to mock (external APIs) vs what not to mock (Spark, Delta, UC); test isolation patterns (dedicated test catalog/schema, cleanup fixtures); chispa for DataFrame assertions.

### Phase 2: Patterns (reference, not auto-loaded)

4. MODIFY — `.claude/examples/patterns/databricks-cli.md`. Slim down to focus on CI/debug usage since MCP replaces interactive CLI use. Keep: authentication/profile setup, bundle commands (validate, deploy, destroy, summary), job run inspection (get-run, get-run-output for debugging CI failures), cluster management (start, list), workspace operations (import, export for manual troubleshooting), common errors table. Remove: the "Running Notebooks and Scripts via CLI" section (replaced by MCP), the "Iterative Development on Databricks" section (moving to lifecycle doc), polling loops (MCP has `wait_for_run`). Add a note at the top: "For interactive development, use the Databricks MCP server. This reference covers CLI usage for CI/CD scripts and manual debugging."

5. CREATE — `.claude/examples/patterns/databricks-mcp.md`. New pattern file. Covers: the core 12 MCP tools to prefer (`execute_code`, `execute_sql`, `get_table_stats_and_schema`, `manage_cluster`, `list_compute`, `create_job`, `run_job_now`, `get_run`, `get_run_output`, `wait_for_run`, `upload_to_workspace`, `list_warehouses`); common workflows with step-by-step tool sequences (inspect a table: `get_table_stats_and_schema` → `execute_sql` for sample; test a transform: `execute_code` with the function; submit and monitor a job: `run_job_now` → `wait_for_run` → `get_run_output`); the visualization gap (text/numeric results only — save plots as workspace files or defer to final notebook); explicit guidance: "Prefer these tools. Avoid dashboard, Genie, model serving, and pipeline tools unless specifically asked. The MCP server exposes 50+ tools but most are unnecessary for standard development."

### Phase 3: Documentation (on-demand, scout-compatible)

6. CREATE — `.claude/docs/databricks-lifecycle.md`. New doc with YAML header block (`title`, `purpose`, `when_to_consult`). Comprehensive lifecycle guide covering: project structure for Databricks (where ETL code goes in `src/`, where notebooks go in `src/eda/`, where DAB resources go in `resources/`, where tests split between `tests/unit/` and `tests/integration/`); the three-tier deploy flow (feature branch → dev via GitHub Actions, merge to main → staging + integration tests, release → prod); EDA workflows (autopilot: Claude Code + MCP `execute_code`/`execute_sql` → text results → iterate → compile to Databricks-format notebook in `src/eda/`; manual: user in Databricks UI + Genie Code → commit notebook to repo → Claude reads it); how MCP, DABs, and GitHub Actions interact (MCP for interactive dev scratchpad, GitHub Actions for deterministic deployment, DABs as the deployment unit); the development loop (code locally → test via MCP on dev cluster → push → CI deploys to dev → formal tests run → PR → staging → prod); when to use Genie Code vs Claude Code (Genie for visual/interactive EDA in the Databricks UI; Claude Code for everything else from the terminal); notebook sync convention (originate in repo → deploy to workspace → edit in UI → export back → commit); infrastructure separation (DABs for resources inside Databricks, Terraform for AWS infra and Databricks-as-a-service).

7. CREATE — `.claude/docs/databricks-init.md`. New doc with YAML header block. Step-by-step initialization checklist for Databricks projects. Prerequisites: Databricks workspace provisioned, Unity Catalog enabled, Databricks CLI v0.280+ installed, `uv` installed (for MCP server). Steps: (1) Configure Databricks CLI profile — create named profile `<project-name>-dev` in `~/.databrickscfg` with workspace URL and PAT or OAuth; (2) Verify auth — `databricks current-user me --profile <project>-dev`; (3) Configure `.mcp.json` — replace `{{DATABRICKS_PROFILE}}` placeholder with profile name; (4) Configure `databricks.yml` — replace placeholder markers with actual workspace host, bundle name, service principal; (5) Configure GitHub Actions secrets — set `DATABRICKS_HOST`, `DATABRICKS_TOKEN` (or client ID/secret for OAuth) as GitHub repository secrets, one set per environment; (6) Create Unity Catalog structure — `CREATE CATALOG IF NOT EXISTS dev_<project>`, staging, prod catalogs with appropriate grants; (7) Verify setup — `databricks bundle validate -t dev`, `databricks bundle deploy -t dev`, run a test `execute_code` via MCP. Infrastructure note: "If the Databricks workspace itself needs provisioning (along with S3, Kinesis, IAM, etc.), that is Terraform — separate from this guide."

### Phase 4: Templates (conditional, created during /init)

8. CREATE — `.claude/templates/databricks.yml`. Template file (stored in `.claude/templates/`, NOT in project root — it gets copied to project root during init step 3o). Contains the full DAB skeleton with `{{BUNDLE_NAME}}`, `{{DATABRICKS_HOST}}`, `{{PROJECT_NAME_SNAKE}}`, `{{SERVICE_PRINCIPAL}}` placeholders. Structure: bundle name, workspace host, variables (catalog, schema), three targets (dev with `mode: development`, staging with shared root_path and `run_as`, prod with shared root_path and `run_as`), `sync.include` for `src/**/*.py`, `include` for `resources/*.yml`.

9. CREATE — `.claude/templates/mcp.json`. Template file for `.mcp.json`. Contains MCP server config with `uvx` command, `databricks-mcp-server@latest` args, `DATABRICKS_CONFIG_PROFILE` set to `{{DATABRICKS_PROFILE}}`, and `defer_loading: true`.

10. CREATE — `.claude/templates/databricks-ci.yml`. Template GitHub Actions workflow for feature branch CI. Triggers on push to non-main branches with path filters (`src/**`, `resources/**`, `databricks.yml`, `tests/**`). Steps: checkout, install Databricks CLI via `databricks/setup-cli@main`, validate bundle (`databricks bundle validate -t dev`), deploy to dev (`databricks bundle deploy -t dev`). Auth via `DATABRICKS_HOST` and `DATABRICKS_TOKEN` from GitHub secrets.

11. CREATE — `.claude/templates/databricks-deploy.yml`. Template GitHub Actions workflow for staging/prod deployment. Two jobs: (1) `staging` — triggers on push to main, deploys to staging target, optionally runs integration test job; (2) `prod` — triggers on release published, deploys to prod target. Both use service principal auth. Includes concurrency controls to prevent parallel deploys.

### Phase 5: Init command update

12. MODIFY — `.claude/commands/init.md`. Add Step 3o after Step 3n and before Step 4. Step 3o is conditional: "If the seed's Tech Stack includes Databricks, perform these additional steps." Sub-steps: (a) Copy `.claude/templates/databricks.yml` to project root as `databricks.yml`, populate placeholders from seed (bundle name from project name, workspace host from seed's Databricks config, project name snake_case for catalog names, service principal if specified or `{{SERVICE_PRINCIPAL}}` as TBD marker); (b) Copy `.claude/templates/mcp.json` to project root as `.mcp.json`, populate profile name placeholder; (c) Copy `.claude/templates/databricks-ci.yml` to `.github/workflows/databricks-ci.yml`; (d) Copy `.claude/templates/databricks-deploy.yml` to `.github/workflows/databricks-deploy.yml`; (e) Tell the user: "Databricks detected in tech stack. Follow `.claude/docs/databricks-init.md` to complete workspace setup, authentication, and Unity Catalog configuration." Note: `Bash(databricks *)` permission already exists in `settings.local.json` — no permission changes needed. Also update the Step 3o placeholder table to show what gets populated from where.

13. MODIFY — `.claude/scripts/init-project.sh`. Two changes: (a) Add `.claude/templates/` to the exclusion list in the placeholder scanner (line ~53-66). Template files legitimately contain `{{PLACEHOLDER}}` markers — they are source templates, not output files. Add to the `grep -v` chain: `| grep -v '.claude/templates/'`. (b) Add `".claude/templates"` to the `REQUIRED_DIRS` array (line ~172-182) so the init validator confirms the templates directory exists.

14. MODIFY — `.claude/commands/init.md` Step 3i (`.github/workflows/validate.yml`). Add a note: "If Databricks is in the tech stack, the Databricks-specific workflows (`databricks-ci.yml`, `databricks-deploy.yml`) are created separately in Step 3o. The `validate.yml` workflow remains for standard code validation (lint, type check, unit tests)."

### Phase 6: Template metadata updates

15. ADD — to `.claude/CLAUDE.md` Available Commands table: add a row for the `databricks-init.md` doc reference. In the DLC section, add a note after the OPTIONAL items: "For Databricks projects, see `.claude/docs/databricks-init.md` for workspace setup after `/init`."

16. VERIFY — run `.claude/scripts/init-project.sh` to confirm no placeholders leaked into non-template files. Verify that all new files follow the size constraints (rules under 200 lines where possible, docs with YAML headers, patterns following the examples README conventions).

## Validation Commands

```bash
# Verify no unresolved placeholders leaked into non-template files
./.claude/scripts/init-project.sh

# Verify all new files exist
ls -la .claude/rules/databricks-bundles.md .claude/rules/databricks-testing.md
ls -la .claude/examples/patterns/databricks-mcp.md
ls -la .claude/docs/databricks-lifecycle.md .claude/docs/databricks-init.md
ls -la .claude/templates/databricks.yml .claude/templates/mcp.json
ls -la .claude/templates/databricks-ci.yml .claude/templates/databricks-deploy.yml

# Verify rule files have valid YAML frontmatter
head -5 .claude/rules/databricks-bundles.md
head -5 .claude/rules/databricks-testing.md

# Verify doc files have YAML header blocks
head -6 .claude/docs/databricks-lifecycle.md
head -6 .claude/docs/databricks-init.md

# Verify template files contain expected placeholders
grep -c '{{' .claude/templates/databricks.yml
grep -c '{{' .claude/templates/mcp.json

# Verify init-project.sh excludes templates directory
grep 'templates' .claude/scripts/init-project.sh

# Verify init.md contains Step 3o
grep -c '3o' .claude/commands/init.md

# Check file line counts (rules should be under 200 lines ideally)
wc -l .claude/rules/databricks-*.md
wc -l .claude/examples/patterns/databricks-*.md
wc -l .claude/docs/databricks-*.md
```

## Acceptance Criteria

- [ ] Three new/updated rules exist: `databricks-notebooks.md` (updated), `databricks-bundles.md` (new), `databricks-testing.md` (new) — all with valid `paths:` frontmatter
- [ ] Two pattern files exist: `databricks-cli.md` (slimmed), `databricks-mcp.md` (new) — following pattern file conventions
- [ ] Two doc files exist: `databricks-lifecycle.md`, `databricks-init.md` — both with YAML header blocks
- [ ] Four template files exist in `.claude/templates/`: `databricks.yml`, `mcp.json`, `databricks-ci.yml`, `databricks-deploy.yml`
- [ ] `/init` command (init.md) contains conditional Step 3o for Databricks setup
- [ ] `init-project.sh` excludes `.claude/templates/` from placeholder scanning
- [ ] No existing non-Databricks functionality is broken or modified
- [ ] Rule files are under 200 lines each (or close, with justification if over)
- [ ] All template files contain appropriate `{{PLACEHOLDER}}` markers that map to seed content
- [ ] GitHub Actions workflows include path filters to avoid deploying on doc-only changes
- [ ] `.mcp.json` template uses `defer_loading: true` and profile-based auth
- [ ] `databricks.yml` template has dev/staging/prod targets with correct structure
- [ ] No secrets, tokens, or workspace-specific values in any committed file
- [ ] `init-project.sh` passes with no errors on current template state
- [ ] CLAUDE.md updated with Databricks lifecycle reference

## Confidence Score

**Score:** 9/10

**Justification:** This PRP is backed by extensive research (issue #5 comments contain full ecosystem analysis, design decisions, and implementation specifics). All files to create/modify are well-understood. The template structure conventions are clear from reading the existing codebase. The one point deducted is for the content quality of cherry-picked AI Dev Kit material — the implementing agent will need to fetch and adapt content from external sources, which introduces some uncertainty about exact wording. However, the structure and scope are fully defined.
