# VS Code

## What it is

The editor and development environment used by humans working with this framework. The primary surface where humans interact with AI agents during development. Agents do not run inside VS Code themselves — they may run via VS Code extensions (e.g. an AI coding assistant), via a terminal inside VS Code, or via an external session — but the editor configuration (`.editorconfig`, `.vscode/`) defines the consistent environment humans and agents share.

## Who owns it

Each human contributor owns their local VS Code installation. The committed configuration in `.editorconfig` and `.vscode/extensions.json` / `.vscode/settings.json` is owned collectively and changes through pull request.

## How agents interact

Agents do not directly use VS Code as a tool. Agents interact with the *outputs* of VS Code (committed files, formatted code, lint results) and respect its conventions:
- Files committed to the repository must conform to `.editorconfig` rules.
- Code must pass any linting/formatting rules defined in `.vscode/settings.json` and project-level config files.
- Recommended extensions in `.vscode/extensions.json` indicate the toolchain humans use; agent-produced code must work with that toolchain.

## Conventions

- **Editor config** (`.editorconfig` at repo root) defines: indentation, line endings, character encoding, trim trailing whitespace, final newline. Agents producing or modifying code must respect these rules.
- **Recommended extensions** are listed in `.vscode/extensions.json`. VS Code prompts humans to install them on first open. Agents should assume these extensions are available when reasoning about the developer environment.
- **Workspace settings** in `.vscode/settings.json` define format-on-save behaviour and language overrides. These are not optional — agent output must satisfy them.

## Read before touching

When making changes that affect the developer environment:
- Read `.editorconfig` to confirm formatting rules.
- Read `.vscode/extensions.json` to confirm what tooling humans expect.
- Read `.vscode/settings.json` to confirm format-on-save and language settings.
- Read any language-specific config files (`.eslintrc`, `.prettierrc`, `pyproject.toml`, etc.) that the workspace settings reference.

## Out of bounds

- Modifying `.editorconfig`, `.vscode/extensions.json`, or `.vscode/settings.json` without human approval. These affect every contributor's environment.
- Adding extensions that introduce telemetry, network calls, or external dependencies without review.
- Adding workspace settings that override globally-applied formatting rules silently.

## References

- VS Code documentation: https://code.visualstudio.com/docs
- EditorConfig: https://editorconfig.org/
