# GitHub

## What it is

The version control, code review, and project automation platform used by this framework. All source code, governance documents, agent run outputs, and project artefacts are stored in GitHub repositories. Pull requests are the primary code review mechanism. Issues are the primary work-tracking mechanism unless a separate issue tracker is documented in `tools/`.

## Who owns it

Repository ownership and admin access are defined in the `CODEOWNERS` file at the repository root. The default code owners are the humans listed there. Repository admin access is held by the human(s) listed in the project's `tools/` setup notes or in the project specification.

## How agents interact

Agents interact with GitHub through:
- **Local git commands** — clone, fetch, branch, commit, push.
- **Pull requests** — create, comment, update; never self-approve.
- **Issues** — read, create, comment; do not close issues unilaterally.

Agents must **not**:
- Push directly to `main`.
- Force-push to any shared branch.
- Delete branches that have not been merged.
- Merge a pull request without explicit human approval.
- Modify repository settings, branch protection rules, secrets, or webhooks.
- Add, remove, or modify collaborators.

## Conventions

- **Branching:** `main` is always deployable. Work happens on feature branches.
- **Branch naming:** `<agent>/<short-description>` — e.g. `developer/add-auth-flow`, `verifier/run-2-fixes`.
- **Commit messages:** `[agent-name] short description` — e.g. `[Developer] implement user authentication flow`.
- **Pull request titles:** Mirror the commit message format.
- **Pull request body:** Must reference the milestone, the agent run, and the relevant Verifier/User PASS evidence where applicable.
- **No squash without approval.** Default merge strategy is documented per project; if unspecified, default to merge commits to preserve agent attribution.

## Read before touching

Before working on a repository, an agent must:
1. Read `AGENTS.md` (universal governance).
2. Read its own agent instruction file in `agents/`.
3. Read any relevant `project/` overlays.
4. Read `CODEOWNERS` to understand review requirements for the paths it will touch.
5. Read `CHANGELOG.md` and `variations.md` to understand recent context and any active deviations.

## Out of bounds

- Modifying `.github/workflows/` without human approval (CI changes affect every future cycle).
- Modifying `CODEOWNERS` without human approval.
- Modifying branch protection rules.
- Anything in the `Settings` tab of the GitHub repository.
- Creating or deleting repositories.
- Accessing or modifying organisation-level settings.

## References

- Official documentation: https://docs.github.com/
- Git documentation: https://git-scm.com/doc
