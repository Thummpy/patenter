# Commit $ARGUMENTS

Review changes, run validation, and create an enriched conventional commit.

Accepts `--skip-validate` to bypass the validation gate (use for WIP commits, documentation-only changes, or when validation is not yet configured).

## Instructions

### Step 1 — Review Changes

Run these commands to understand what will be committed:

1. `git status` — see staged, unstaged, and untracked files.
2. `git diff --cached` — review staged changes in detail.
3. `git diff` — review unstaged changes that may also need staging.
4. `git ls-files --others --exclude-standard` — check for new untracked files.

If there are unstaged changes that belong in this commit, stage them. If there are changes that belong in a separate commit, leave them unstaged and note this.

**Do NOT stage:**
- `.env` or credential files
- Large binary files
- Files unrelated to the current task

### Step 2 — Run Validation

Unless `$ARGUMENTS` contains `--skip-validate`:

1. Run `.claude/scripts/validate.sh --skip-integration` (lint, type check, unit tests, build — no integration tests).
2. If validation **fails**: **stop**. Show the failure output. Do not proceed to commit message generation. Tell the developer to fix the failures or re-run with `--skip-validate` if this is intentional.
3. If validation **passes** (including graceful skips for unconfigured steps or missing directories): proceed to the next step.

If `--skip-validate` is present, note it in the commit flow and proceed directly.

### Step 3 — Generate Commit Message

Create a conventional commit message with these components:

**Subject line** (required):
- Format: `type(scope): concise description`
- Types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `ci`
- Scope is the primary module, directory, or component affected (e.g., `feat(api): add rate limiting`)
- Omit scope if the change is truly cross-cutting
- Under 72 characters
- Imperative mood ("add", not "added" or "adds")

**Body** (required for non-trivial changes):
- Blank line after subject
- Explain WHY the change was made, not just what changed
- Reference the motivation: what problem does this solve, what feature does this enable

**Context footer** (if `.claude/` files were modified):
- List each AI context file that changed and what changed
- This matters because the git log is long-term memory — future sessions use it to understand when and why rules, commands, or docs evolved

```
Context:
- Updated .claude/rules/testing.md with new assertion patterns
- Added .claude/commands/prime-api.md for API subsystem context
```

**What counts as AI context changes:**
- `.claude/rules/` — conventions added, updated, or removed
- `.claude/commands/` — slash commands created or modified
- `.claude/docs/` — reference docs added or updated
- `.claude/CLAUDE.md` — global rules changes

**Refs footer** (if a ticket exists):
- `Refs: #123` or similar GitHub Issue reference

### Step 4 — Preview Message

Log the generated commit message so the developer can see it in the output, then proceed directly to execution.

```
type(scope): subject line

Body explaining why.

Context:
- .claude/ changes listed here

Refs: ticket-number
```

### Step 5 — Handoff

Write `.claude/HANDOFF.md` to capture session state for the next session. Follow the same process as `/handoff`:

1. Run `git diff --stat`, `git log --oneline -20`, and `git ls-files --others --exclude-standard` to gather context.
2. Write a concise handoff document covering: Goal, What Was Done, Key Decisions, Current State, Next Steps, and Issue Tracker Status.
3. Stage `.claude/HANDOFF.md` so it is included in the commit.

Keep the handoff under 100 lines. Omit empty sections.

### Step 6 — Clean Up PRP

If a PRP file was used for this work, remove it before committing:

1. Check `.claude/prps/` for a `.md` file matching the feature or branch name (exclude `templates/`).
2. If found, run `git rm <prp-file>` to stage the removal.
3. PRPs are working documents — git history preserves them if ever needed.
4. If no PRP is found, skip this step silently.

### Step 7 — Execute Commit

Run `SKIP_VALIDATE=1 git commit` with the generated message. The `SKIP_VALIDATE=1` prefix bypasses the pre-commit hook since validation already ran in Step 2. This single commit includes feature changes, the handoff, and the PRP removal. Record the commit hash for use in later steps.

### Step 8 — Push

Push the current branch to the remote:

1. `git branch --show-current` — get the branch name.
2. If the branch is `main` or `master`, **warn the developer** and ask for confirmation before pushing.
3. Otherwise, run `git push -u origin <branch>`.
4. Report the push result.

### Step 9 — Close Issue

If a GitHub issue is associated with this work, close it:

1. **Detection** — check these sources in order:
   a. `$ARGUMENTS` — if a number was passed (e.g., `/commit 4`), use that.
   b. The `Refs:` footer in the commit message (e.g., `Refs: #4` means issue 4).
   c. The current branch name — if it matches a pattern like `feat/issue-4` or `fix/4-description`, extract the number.
2. If an issue number is found, run `gh issue close <number> --comment "Closed by commit <hash>"` where `<hash>` is the commit hash from Step 7.
3. If no issue number is detected, skip this step silently.
