# Starting a New Project

> **Audience:** Anyone starting a new project using this framework. Done once per project.
>
> **Prerequisites:** The base template repository exists on GitHub (see `SETUP-BASE-REPO.md`). Node.js 18+ installed. VS Code 1.85+ installed.

---

## Overview

Starting a new project involves five parts:

1. Create the project repo from the base template.
2. Clone it locally and open in VS Code.
3. Install and configure Claude Code.
4. Configure the project-specific Claude Code settings.
5. Run your first session — the Specifier.

---

## Part 1 — Create the project repository

**Via GitHub web UI:**

1. Go to the base template repository on GitHub.
2. Click **Use this template** → **Create a new repository**.
3. Set:
   - **Owner:** your organisation or personal account.
   - **Repository name:** kebab-case, descriptive (e.g. `my-app-name`, `project-alpha`).
   - **Visibility:** Private (recommended for projects containing proprietary or organizational context).
4. Click **Create repository**.

**Via GitHub CLI:**

```bash
gh repo create your-org/project-name \
  --template your-org/ai-coding-framework-base \
  --private \
  --clone
```

If using `--clone`, skip the clone step below.

---

## Part 2 — Clone and open in VS Code

```bash
# Clone the repo (skip if you used --clone above)
git clone https://github.com/your-org/project-name.git
cd project-name

# Open in VS Code
code .
```

**On first open, VS Code will prompt:**
> "Do you want to install the recommended extensions?"

Click **Install**. This installs the extensions listed in `.vscode/extensions.json` — markdown tools, spell checker, GitLens, and others. Claude Code's VS Code extension is in the step below.

**Important VS Code setting — auto-save:** Claude Code reads and writes files on disk. If VS Code holds unsaved buffer changes, the agent operates on stale content. The workspace `.vscode/settings.json` already sets `"files.autoSave": "afterDelay"` at 1000ms — confirm this is active:

1. Open VS Code **Command Palette** (`Cmd/Ctrl + Shift + P`).
2. Type `Preferences: Open Workspace Settings`.
3. Search for `autoSave`.
4. Confirm `afterDelay` with a 1000ms delay.

---

## Part 3 — Install Claude Code

### 3a. Install the CLI

```bash
npm install -g @anthropic-ai/claude-code
```

**Minimum requirements:**
- Node.js 18 or later (`node --version` to check).
- macOS, Linux, or Windows with WSL2 (Windows without WSL2 is supported via Git Bash or PowerShell — see [Claude Code docs](https://code.claude.com/docs/en/setup)).

**Verify installation:**

```bash
claude --version
claude doctor
```

`claude doctor` runs a health check and flags missing dependencies or configuration issues.

### 3b. Authenticate

Claude Code supports two authentication methods:

**Option A — OAuth (recommended for Claude Max, Pro, Team, Enterprise subscribers):**

```bash
claude /login
```

This opens a browser window to authorise against your Anthropic account. No API key to manage.

**Option B — API key:**

Set your API key as an environment variable. Do **not** write it to your shell profile directly:

```bash
# Secure: use your OS keychain or a secrets manager
export ANTHROPIC_API_KEY=$(your-secrets-retrieval-command)
```

Then run `claude` to verify it connects.

### 3c. Install the VS Code extension

1. Open VS Code.
2. Go to the Extensions panel (`Cmd/Ctrl + Shift + X`).
3. Search for **Claude Code** (publisher: Anthropic).
4. Click **Install**.

The extension embeds Claude Code in a VS Code panel so you can run sessions without switching to a terminal window. Both the extension and the terminal `claude` command work with this framework — use whichever you prefer.

---

## Part 4 — Configure project-specific Claude Code settings

### 4a. Copy the settings example

```bash
cp .claude/settings.example.json .claude/settings.json
```

`.claude/settings.json` is checked into source control and shared with the team. It defines the base permission set for this project.

### 4b. Add stack-specific permissions

Once you know the project's tech stack (after the Specifier and Planner have run), add permissions for the specific tools used. Edit `.claude/settings.json` and add to the `allow` array:

**Node.js / npm projects:**
```json
"Bash(npm:*)",
"Bash(node:*)",
"Bash(npx:*)"
```

**Python projects:**
```json
"Bash(python:*)",
"Bash(python3:*)",
"Bash(pip:*)",
"Bash(pytest:*)"
```

**Docker-based projects:**
```json
"Bash(docker:*)",
"Bash(docker-compose:*)"
```

Add `Write` and `Edit` permissions for the paths agents will write to. The commented section in `settings.example.json` shows the recommended grants per agent role.

### 4c. Create your personal local settings (not committed)

```bash
touch .claude/settings.local.json
```

Add to `.gitignore` if not already present:
```
.claude/settings.local.json
```

Your `settings.local.json` is where you put personal preferences that shouldn't affect the whole team — for example, allowing `bypassPermissions` mode during a focused development sprint:

```json
{
  "permissions": {
    "defaultMode": "bypassPermissions"
  }
}
```

> **Warning:** `bypassPermissions` means Claude Code will not ask for confirmation before taking actions. Use only in controlled situations where you're actively watching the session.

### 4d. Configure the GitHub MCP server (if not done at base level)

If you haven't already connected the GitHub MCP at the user level, connect it for this project:

```bash
claude mcp add-json github \
  '{"type":"http","url":"https://api.githubcopilot.com/mcp","headers":{"Authorization":"Bearer YOUR_GITHUB_PAT"}}' \
  --scope project
```

This creates a `.mcp.json` in the project root — check this into source control so your team shares the same MCP configuration (PAT excluded — each team member authenticates with their own).

---

## Part 5 — First session: the Specifier

You are ready. Start Claude Code in your project directory:

**In terminal:**
```bash
cd project-name
claude
```

**In VS Code:** Click the Claude Code icon in the activity bar (side panel).

### Starting the Architect (Phase 1 — Specification)

Paste this into the Claude Code prompt:

```
You are the Architect. Read AGENTS.md and agents/ARCHITECT.md before doing anything.

I want to build: [one-sentence description of what you're building]

Run Phase 1 — specification extraction.

[Attach any: meeting notes, existing requirements, UI mockups, brand guides]
```

Claude Code will read `CLAUDE.md` at startup (automatic), then `AGENTS.md`, then `agents/ARCHITECT.md`, then begin the structured interview process.

### Checking Claude Code read the right files

After the session starts, you can verify Claude Code has the right context:

```
/files
```

This lists the files Claude Code has loaded. You should see `CLAUDE.md`, `AGENTS.md`, and any files it has read during pre-commencement.

---

## Quick reference: starting each agent

Once the Architect has produced `project/spec.md` and `project/scope.md`, use these prompts to continue the pipeline. See `HOW-TO-USE.md` for the full set.

```
# Architect Phase 2 (after spec confirmed)
You are the Architect. Read AGENTS.md and agents/ARCHITECT.md before doing anything.
The confirmed specification is in project/spec.md. Run Phase 2 — milestone decomposition.

# Planner (after scope confirmed)
You are the Planner. Read AGENTS.md and agents/PLANNER.md before doing anything.
The confirmed specification is in project/spec.md.
The confirmed scope is in project/scope.md.

# Developer
You are the Developer. Read AGENTS.md and agents/DEVELOPER.md before doing anything.
Your project-specific brief is in project/[project]-developer-brief.md.

# Auditor Phase A (test design, first run)
You are the Auditor. Read AGENTS.md and agents/AUDITOR.md before doing anything.
Your project-specific brief is in project/[project]-auditor-brief.md.
Run Phase A — test design. This is run-1.
```

---

## Project hygiene checklist

Before the first commit to `project/` or `src/`:

- [ ] `README.md` has been initialised by the Planner (project name, description, status, tech stack filled in).
- [ ] `CODEOWNERS` has been updated with the actual project team's GitHub handles.
- [ ] `.claude/settings.json` has been tuned for the project's tech stack.
- [ ] `.claude/settings.local.json` is in `.gitignore` (should be by default, verify).
- [ ] Branch protection is enabled on `main` in the new project repo.
- [ ] The GitHub MCP server is connected and `claude mcp list` shows it.
- [ ] `project/variations.md` exists (created by the Planner — if not yet, the Planner will produce it).

---

## Useful Claude Code commands

These work inside an active Claude Code session:

| Command | What it does |
|---|---|
| `/files` | List files currently in Claude's context |
| `/add-dir path/` | Add a directory to Claude's context |
| `/clear` | Clear the current conversation context |
| `/rename session-name` | Name the current session for easy resumption |
| `claude --continue` | Resume the most recent session (from terminal) |
| `claude --resume` | Pick a session to resume from a list |
| `claude doctor` | Health check — run if something isn't working |

---

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---|---|---|
| `claude: command not found` | npm global bin not in PATH | Run `npm root -g` and ensure the `../bin` path is in your `$PATH` |
| Claude Code doesn't read `CLAUDE.md` | Working directory mismatch | Ensure you launched Claude Code from the project root (`cd project-name && claude`) |
| Permission denied for a file write | `settings.json` missing Write grant | Add `Write(path/**/)` to the `allow` array in `.claude/settings.json` |
| VS Code extension not showing | Extension not installed or needs reload | Open Extensions, search Claude Code, install, then Reload Window |
| MCP tool not available | MCP server not connected | Run `claude mcp list` and re-add if missing |
| Claude ignores AGENTS.md | CLAUDE.md not in project root | Confirm `CLAUDE.md` exists at `./CLAUDE.md` — Claude Code reads from the current working directory |

---

*For the complete agent workflow and starting prompts for all 11 agents, see `HOW-TO-USE.md`.*

*For the as-built architecture and setup docs for the application you're building (as opposed to the framework itself), see `docs/setup.md` once the Documenter has run.*
