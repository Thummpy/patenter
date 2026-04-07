# Handoff — 2026-04-06

## Goal

GitHub Issue #5: Research, design, and plan the optimal SDLC and CI/CD workflow for Databricks projects built on this template.

## What Was Done

1. Extensive web research on: Databricks AI Dev Kit, DABs CI/CD, MCP servers, Genie Code, testing strategies, GitHub Actions integration, EDA workflows with Claude Code
2. Iterative design discussion with operator — resolved all ambiguities about deployment model, auth, EDA workflow, tool selection, template architecture
3. Posted comprehensive research summary + design decisions to [issue #5 comment](https://github.com/Thummpy/ai_code_template/issues/5#issuecomment-4191308312)
4. Posted addendum with template context, implementation details, and gap closures to [issue #5 comment](https://github.com/Thummpy/ai_code_template/issues/5#issuecomment-4191337603)
5. Created PRP at `.claude/prps/databricks-sdlc.md` — 16 tasks across 6 phases, confidence 9/10

## Key Decisions

| Decision | Why |
|----------|-----|
| Deploy FROM GitHub TO Databricks via DABs, not Git Folders clone | Single source of truth in repo, no untracked assets |
| GitHub Actions for deployment, MCP for interactive dev only | Deterministic CI/CD, no ad-hoc deploys |
| Cherry-pick AI Dev Kit content into our rules, don't install 29 skills | 29 skills + 50+ MCP tools overloads context; our path-scoped rules only load when relevant |
| Use their MCP server as-is with `defer_loading: true` | Avoid maintaining a fork; guide tool selection to ~12 core tools via documentation |
| Profile-based auth (`~/.databrickscfg`), not env vars | Supports multiple concurrent projects in parallel |
| Databricks-format notebooks (`.py`), not Jupyter `.ipynb` | Clean diffs, readable Python in git |
| Two EDA tracks: autopilot (Claude+MCP, text-only) and manual (Genie Code, visual) | Covers both AI-driven and human-driven exploration |
| DABs for Databricks internals, Terraform for AWS infra | Right tool for each layer |
| New `.claude/templates/` directory for conditional init files | Template files with `{{PLACEHOLDER}}` markers shouldn't be in project root |
| Existing databricks-*.md files NOT battle-tested | Refresh against current best practices, don't trust as authority |

## Current State

- **Branch:** `feat/databricks-sdlc` (created from `feat/add-research-verb` which also contains prior issue #3/#4 work)
- **Untracked:** `.claude/prps/databricks-sdlc.md` (the PRP)
- **No code changes yet** — PRP written, not executed
- **Validation:** N/A (template repo, no source code)
- **Issue #5:** Two research comments posted, PRP ready for `/execute`

## Next Steps

1. **Read issue #5 comments** — both the research summary and addendum contain full design context and references
2. **Read the PRP** at `.claude/prps/databricks-sdlc.md`
3. **Run `/execute .claude/prps/databricks-sdlc.md`** to implement all 16 tasks
4. After execution, run `/review` then `/commit`

## Files to Pay Attention To

| File | Why |
|------|-----|
| `.claude/prps/databricks-sdlc.md` | The implementation plan — 16 tasks, 6 phases |
| `.claude/rules/databricks-notebooks.md` | Existing file to UPDATE (task 1) |
| `.claude/examples/patterns/databricks-cli.md` | Existing file to MODIFY/slim (task 4) |
| `.claude/commands/init.md` | Add conditional Step 3o for Databricks (task 12) |
| `.claude/scripts/init-project.sh` | Add templates/ exclusion and REQUIRED_DIRS entry (task 13) |
| `.claude/CLAUDE.md` | Add Databricks lifecycle reference (task 15) |

## Issue Tracker Status

| Issue | Title | Status |
|-------|-------|--------|
| #5 | Figure out and document optimal SDLC and CI/CD with Databricks | PRP ready, awaiting `/execute` |
