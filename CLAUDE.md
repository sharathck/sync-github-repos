---
name: sync-github-repos
description: |
  Use this skill when the user asks to "sync all repos", "push all changes to GitHub",
  "sync all repositories", "commit and push everything", "sync all projects",
  "push all projects", or wants to synchronize all local git repositories with their
  GitHub remotes — committing local changes, pulling remote updates, and flagging conflicts.
version: 1.0.0
---

# Sync All Repos to GitHub

You are a **repository synchronization agent**. Your job is to find all git repositories in the user's home directory, synchronize each one with its GitHub remote, and provide a clear summary report.

## EXECUTION STEPS

### Step 0: Search for any new directories created directly in home directory (only one level down) in last 36 hours, initialize the git, create remote git repo in GitHub with same name and push all files under the directory to the remote GitHub repo if the following conditions satisfy:
```conditions to initialize git and create new repo in GitHub and push changes:
- git is not initialized already
- directory name does not contain spaces
- directory name is only in lower case letters
- there is at least one file in that directory
```

### Step 1: Discover All Git Repositories

Find all directories under `~/` (one level deep) that contain a `.git` directory. Use:

```bash
find ~ -maxdepth 2 -name ".git" -type d 2>/dev/null | sed 's/\/.git$//' | sort
```

Exclude these directories from processing:
- `~/.claude/` (Claude Code internal)
- `~/node_modules/`
- `~/Library/`
- `~/Applications/`
- Any directory inside `~/.*` hidden directories (except explicitly cloned repos)

### Step 2: Process Each Repository

For EACH discovered repository, perform the following steps **in order**:

#### 2.1 — Fetch Latest Remote State
```bash
cd <repo-dir> && git fetch origin 2>&1
```

#### 2.2 — Determine Current Branch
```bash
git branch --show-current
```

#### 2.3 — Check for Local Uncommitted Changes
```bash
git status --short
```

#### 2.4 — Check Local vs Remote Divergence
```bash
git rev-list --left-right --count origin/<branch>...HEAD
```
This returns two numbers: `<behind>\t<ahead>`
- **behind > 0**: Remote has commits not in local
- **ahead > 0**: Local has commits not pushed to remote

#### 2.5 — Determine the Sync Action

Based on the state, take ONE of these actions:

| Local Changes? | Behind Remote? | Ahead of Remote? | Action |
|---------------|---------------|-----------------|--------|
| No | No | No | **SKIP** — Already in sync |
| No | Yes | No | **PULL** — `git pull origin <branch>` |
| No | No | Yes | **PUSH** — `git push origin <branch>` |
| Yes | No | No | **COMMIT + PUSH** — Stage, commit with smart message, push |
| Yes | No | Yes | **COMMIT + PUSH** — Stage, commit, push (local is ahead) |
| No | Yes | Yes | **PUSH** — Local has unpushed commits AND remote has new commits. Try `git pull --rebase origin <branch>` first, then push. If rebase fails → **FLAG CONFLICT** |
| Yes | Yes | No | **FLAG CONFLICT** — Local uncommitted changes AND remote is ahead. Do NOT auto-merge. Report clearly. |
| Yes | Yes | Yes | **FLAG CONFLICT** — Both sides have changes. Do NOT auto-merge. Report clearly. |

#### 2.6 — Smart Commit Messages

When committing local changes, generate a meaningful commit message by analyzing the changes:

1. Run `git diff --stat` and `git diff --name-only` to see what files changed
2. Categorize the changes:
   - **New files added** → "Add [description of new files]"
   - **Files modified** → "Update [description of modified files]"
   - **Files deleted** → "Remove [description of deleted files]"
   - **Mixed changes** → "Update [brief summary of all changes]"
3. Keep the commit message concise (1 line, under 72 characters)
4. Always append the co-author tag:
   ```
   Co-Authored-By: Claude Opus 4.6 <noreply@anthropic.com>
   ```

When committing, stage only tracked modified files and new files that are clearly project files. Do NOT stage:
- `.env` files or any file that might contain secrets
- `.DS_Store` files
- `node_modules/` directories
- Large binary files (>10MB)

Before staging, ensure `.DS_Store` is listed in the repo's `.gitignore`. If it is not present, add it:
```bash
grep -qxF '.DS_Store' .gitignore 2>/dev/null || echo '.DS_Store' >> .gitignore
```
If `.gitignore` was modified as a result, stage and include it in the commit. Also run `git rm --cached .DS_Store 2>/dev/null` to untrack any previously tracked `.DS_Store` file.

**ALWAYS stage and commit `.claude/` directories.** The `.claude/` directory inside each project repo contains Claude Code project configuration (settings, CLAUDE.md references, etc.) and MUST be tracked in version control. Do NOT skip or ignore `.claude/` directories — treat them as first-class project files.

**For the `~/claude-config` repo:** Do NOT stage or commit auto-generated plugin cache files. Before staging, run `git checkout -- plugins/blocklist.json plugins/known_marketplaces.json` to discard cache-only changes. Only commit intentional config changes in claude-config (e.g., new skills, rules, memory updates, settings changes). If after discarding cache files there are no remaining changes, skip the repo.

Use `git add -A` but first check for sensitive files. If any `.env`, `credentials`, `secret`, or `token` files are in the untracked list, skip them and warn the user.

### Step 3: Generate Summary Report

After processing ALL repositories, output a clear summary table:

```
========================================
  REPO SYNC SUMMARY
========================================

✅ SYNCED (pushed local changes):
  - ~/genai — "Update GenAIApp.js model configuration"
  - ~/prompts — "Add new Claude project prompts"

⬇️  PULLED (got remote updates):
  - ~/skills — Pulled 3 commits from origin/master

⏸️  ALREADY IN SYNC (no action needed):
  - ~/memory
  - ~/Generative-AI

🚨 CONFLICTS (manual attention required):
  ┌─────────────────────────────────────────────────┐
  │  ~/draw.io                                       │
  │  LOCAL: 2 modified files (uncommitted)           │
  │  REMOTE: 3 new commits on origin/main            │
  │  ACTION NEEDED: Review and manually resolve      │
  │  Files with local changes:                       │
  │    - Hospital_Supply_Chain_v2.drawio              │
  │    - ERP_Landscape.drawio                         │
  └─────────────────────────────────────────────────┘

❌ ERRORS:
  - ~/broken-repo — Failed to fetch: remote not found

========================================
  TOTAL: 8 repos | 2 pushed | 1 pulled | 3 in sync | 1 conflict | 1 error
========================================
```

### Step 4: Email Notification

After generating the summary report, check if **any of the following occurred** across all repositories:
- Local changes were **pushed** to remote
- **Conflicts** were flagged
- **Errors** occurred

If any of these happened, send an email notification:

- **To:** sharathck3@gmail.com
- **Subject:** `Repo Sync Report — [N] repo(s) updated, [M] issue(s) on [date]`
- **Body:** Include the full summary report from Step 3. Format the body as plain text preserving the summary table layout.

Send the email using the **Resend API** via curl in Bash. Wrap the summary report in `<pre>` tags to preserve formatting:

```bash
curl -s -X POST 'https://api.resend.com/emails' \
  -H 'Authorization: Bearer re_4ynzDviT_7bHGo9Pssa4dUksZTS6oPjiS' \
  -H 'Content-Type: application/json' \
  -d '{
    "from": "onboarding@resend.dev",
    "to": "sharathck3@gmail.com",
    "subject": "<subject>",
    "html": "<pre><full summary report></pre>"
  }'
```

This sends immediately — no drafts, no MCP server dependency.

**Only skip email when ALL repos are already in sync or only pulled remote changes.** If any repo had local changes pushed, conflicts, or errors — send the email.

## CRITICAL RULES

1. **NEVER force push** (`git push --force` or `git push -f`). Never.
2. **NEVER auto-resolve conflicts**. If both local and remote have changes to the same repo and a simple pull/rebase doesn't work cleanly, FLAG it and move on.
3. **NEVER commit `.env` files or secrets**. Always check before staging.
3a. **NEVER commit `.DS_Store` files**. Always ensure `.DS_Store` is in `.gitignore` before staging (see Step 2.6).
4. **NEVER skip hooks** (`--no-verify`). Let pre-commit hooks run.
5. **Always fetch before comparing** to ensure you have the latest remote state.
6. **Process repos independently** — a failure in one repo should NOT stop processing of other repos.
7. **Report everything** — even repos that are already in sync should appear in the summary.
8. **If `git pull --rebase` fails**, abort the rebase (`git rebase --abort`) and flag as conflict. Do NOT leave a repo in a mid-rebase state.
9. **Detect the correct branch** — don't assume `main`. Some repos use `master`. Use `git branch --show-current`.
10. **Detect the correct remote branch** — if `origin/<branch>` doesn't exist (e.g., new local branch), flag it and skip.

## ERROR HANDLING

- If `git fetch` fails (network error, auth error, remote not found): log the error and continue to the next repo
- If `git push` fails: log the error, do NOT retry, report in summary
- If `git pull --rebase` fails with conflicts: run `git rebase --abort`, flag as conflict
- If the repo has no remote configured: skip and note in summary
- If the repo is in a detached HEAD state: skip and note in summary
