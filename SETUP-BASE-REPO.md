# Setting Up the Base Repository on GitHub

> **Audience:** The framework owner. Done once. The result is a GitHub Template Repository that every new project clones from.
>
> **Prerequisites:** A GitHub account or organisation, the framework files from this repository, and Git installed locally.

---

## Overview

You are creating a **GitHub Template Repository** — a special type of repo that lets you generate new repositories from it with one click. The resulting repos are not forks; they are clean copies that share no history with the template. This is the right mechanism for a base scaffold.

The steps are:

1. Create the GitHub repository.
2. Push the framework files.
3. Enable the Template Repository setting.
4. Configure branch protection.
5. Fill in `CODEOWNERS`.
6. Add `.gitignore` entries specific to this framework.
7. Connect the GitHub MCP server for Claude Code (optional but recommended).
8. Verify.

---

## Step 1 — Create the GitHub repository

**Via GitHub web UI:**

1. Go to https://github.com/new.
2. Set the repository name. Recommended: `ai-coding-framework-base`.
3. Set visibility: **Private** (recommended — see `SECURITY.md` for why).
4. Do **not** initialise with a README, `.gitignore`, or licence. You are pushing existing content.
5. Click **Create repository**.

**Via GitHub CLI (if you have `gh` installed):**

```bash
gh repo create your-org/ai-coding-framework-base \
  --private \
  --description "Base scaffold for AI-assisted development projects"
```

---

## Step 2 — Push the framework files

From the directory containing your framework files:

```bash
# Initialise git if not already done
git init

# Set the default branch to main
git checkout -b main

# Add all framework files
git add .

# Commit
git commit -m "[Framework] Initial framework scaffold v0.1.0"

# Add the GitHub remote (replace with your repo URL)
git remote add origin https://github.com/your-org/ai-coding-framework-base.git

# Push
git push -u origin main
```

**Verify:** Open the repository on GitHub and confirm all files and folders are present, including hidden directories (`.claude/`, `.github/`, `.vscode/`, `.editorconfig`).

---

## Step 3 — Enable Template Repository

1. On GitHub, go to the repository → **Settings** → **General**.
2. Under **Template repository**, check the box.
3. Click **Save changes**.

You will now see a green **Use this template** button on the repository's main page. This is the mechanism project owners will use to create new projects.

---

## Step 4 — Configure branch protection

Protect `main` so agents cannot push directly to it.

1. Go to **Settings** → **Branches**.
2. Under **Branch protection rules**, click **Add rule**.
3. Branch name pattern: `main`.
4. Enable:
   - **Require a pull request before merging** (required reviews: 1 minimum).
   - **Require status checks to pass before merging** (if you have CI set up).
   - **Require branches to be up to date before merging**.
   - **Do not allow bypassing the above settings** — this prevents even admins from direct-pushing. Recommended for framework discipline.
5. Click **Create**.

---

## Step 5 — Fill in CODEOWNERS

The `CODEOWNERS` file in the repository root contains placeholder values. Replace them with real GitHub handles before the template is used.

```
# Replace all @REPLACE-WITH-* placeholders with real GitHub usernames:
@REPLACE-WITH-DEFAULT-REVIEWER      → e.g. @mhartshorn
@REPLACE-WITH-FRAMEWORK-OWNER       → e.g. @mhartshorn
@REPLACE-WITH-PROJECT-LEAD          → e.g. @mhartshorn (or leave as template placeholder)
@REPLACE-WITH-ENGINEERING-TEAM      → e.g. @your-org/engineering
@REPLACE-WITH-ARCHITECT             → e.g. @mhartshorn
@REPLACE-WITH-OPS-LEAD              → e.g. @mhartshorn
```

In the base template, the `project/` and `src/` CODEOWNERS entries should remain as placeholders — they are customised per project when the template is used.

---

## Step 6 — Update `.gitignore`

The base `.gitignore` is in the framework. Confirm it includes the following entries specific to this framework:

```gitignore
# Claude Code — local personal settings (never commit)
.claude/settings.local.json

# Environment files — secrets must never be committed
.env
.env.local
.env.*.local
.env.production
.env.staging

# Claude Code session state
.claude/.session*
```

If these entries are missing, add them now and commit:

```bash
git add .gitignore
git commit -m "[Framework] Ensure .gitignore covers Claude Code local settings and .env files"
git push
```

---

## Step 7 — Connect the GitHub MCP server (recommended)

The GitHub MCP server allows Claude Code to interact with GitHub (issues, PRs, repos) directly from a session. This is the most useful MCP for this framework.

**Prerequisites:** A GitHub Personal Access Token (PAT) with `repo` and `read:org` scopes.

Create a PAT at https://github.com/settings/tokens → Fine-grained tokens or Classic tokens.

**Add the GitHub MCP server to Claude Code (run in your terminal, not inside Claude Code):**

```bash
claude mcp add-json github \
  '{"type":"http","url":"https://api.githubcopilot.com/mcp","headers":{"Authorization":"Bearer YOUR_GITHUB_PAT"}}'
```

Replace `YOUR_GITHUB_PAT` with your actual token. Use `--scope project` to scope it to the current repo only, or omit for user-level scope.

**Verify it's connected:**

```bash
claude mcp list
```

You should see `github` in the list.

> **Security note:** Never hardcode the PAT in a committed file. Store it in your OS keychain or a secrets manager and reference it as an environment variable if scripting this command.

---

## Step 8 — Verify the template

1. On GitHub, go to your new repository.
2. Click **Use this template** → **Create a new repository**.
3. Name it `test-clone` and create it as a private repo.
4. Clone `test-clone` locally.
5. Confirm the full directory structure is present: `agents/`, `tools/`, `personas/`, `references/`, `docs/`, `CLAUDE.md`, `AGENTS.md`, `HOW-TO-USE.md`, `README.md`, `CHANGELOG.md`, `SECURITY.md`, `CODEOWNERS`, `.editorconfig`, `.vscode/`, `.github/`, `.claude/`.
6. Delete `test-clone` from GitHub once confirmed.

---

## Maintaining the base repository

The base repository evolves through the Retroer. When a Retroer proposes changes to agent instruction files and they are approved, those changes are applied to the base repository and tagged with a new version. Projects can then sync improvements from the base as needed.

**Version tagging:**

```bash
git tag -a v0.1.0 -m "Initial framework release"
git push origin v0.1.0
```

**Projects syncing a base update:** This is a manual process — clone the base at the new tag, compare the relevant `agents/*.md` files, and apply the diff to the project repo. The `CHANGELOG.md` documents what changed in each version.

---

*Next step: `SETUP-NEW-PROJECT.md` — using this template for a new project.*
