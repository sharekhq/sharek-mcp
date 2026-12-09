# Example configurations

Ready-made files for each client. Files without `api-key` in their name use the sign-in address (`https://dash.sharek.app/mcp-oauth-dynamic`). The `api-key` files use `https://dash.sharek.app/mcp`: put your key in place of `your-api-key`, and don't commit them with a real key.

| Client | File | Where it goes |
|--------|------|---------------|
| Claude Code | [`claude-code/README.md`](claude-code/README.md) | Commands to run in your terminal |
| Claude Code | [`.mcp.json`](../.mcp.json), at the root of this repository | `.mcp.json` in your project root |
| Cursor | [`cursor/mcp.json`](cursor/mcp.json), [`cursor/mcp.api-key.json`](cursor/mcp.api-key.json) | `.cursor/mcp.json` in your project root |
| VS Code | [`vscode/mcp.json`](vscode/mcp.json), [`vscode/mcp.api-key.json`](vscode/mcp.api-key.json) | `.vscode/mcp.json` in your project root |
| Windsurf (Devin Desktop) | [`windsurf/mcp_config.json`](windsurf/mcp_config.json), [`windsurf/mcp_config.api-key.json`](windsurf/mcp_config.api-key.json) | `~/.codeium/windsurf/mcp_config.json` |
| Codex | [`codex/config.toml`](codex/config.toml), [`codex/config.api-key.toml`](codex/config.api-key.toml) | `~/.codex/config.toml` |
| Cline | [`cline/cline_mcp_settings.json`](cline/cline_mcp_settings.json), [`cline/cline_mcp_settings.api-key.json`](cline/cline_mcp_settings.api-key.json) | `cline_mcp_settings.json` (MCP Servers → Configure → Configure MCP Servers) |

If a file already exists in that place, add the `sharek` entry to it rather than replacing the file.

The [README](../README.md) has the steps for each client, including Claude, ChatGPT, Amp and Gemini CLI, which installs from this repository's [`gemini-extension.json`](../gemini-extension.json).
