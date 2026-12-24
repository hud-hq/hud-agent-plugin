# Bugbot rules for the Hud agent plugin

This repo ships one plugin to Claude Code, Cursor and Codex/ChatGPT. It holds manifests, MCP configs and one skill, and no application code.

## Review posture

- Report a finding only with a concrete failing scenario and file and line evidence.
- Label severity Critical, High, Medium or Low, and suggest the smallest safe fix.
- Don't report problems that existed before the PR.
- Compare the change with the intent in the PR description.
- Don't re-raise a finding the author already explained.

## What to check

- **Versions:** the three `plugin.json` files carry the same `version`, bumped whenever shipped files change. Installed plugins are cached by version, so without a bump users never get the change.
- **MCP endpoint:** every agent's MCP config points to `https://mcp.hud.io/mcp`.
- **OAuth:** Claude Code and Cursor use the same public client ID. Codex must not pin one. A changed client ID or callback port breaks sign-in.
- **Paths:** every path in a manifest points to a file that exists in the repo.
- **Skills:** `hud-install` stays a short pointer to skills.hud.io. Flag install steps copied into it, or a fetch from any other domain.
- **File types:** no scripts, binaries or config files other than Markdown, text, JSON, YAML and images. The Anthropic directory refuses them.
- **Secrets:** no API keys, tokens or client secrets, including in examples. The public OAuth client ID is not a secret.
