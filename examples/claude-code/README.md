# Claude Code

Sign in with Sharek:

```bash
claude mcp add sharek --transport http "https://dash.sharek.app/mcp-oauth-dynamic"
```

Then start Claude Code, run `/mcp`, select `sharek` and choose **Authenticate**. You can also run `claude mcp login sharek` in your terminal.

API key, with your key in place of `your-api-key`:

```bash
claude mcp add --transport http sharek https://dash.sharek.app/mcp --header "Authorization: Bearer your-api-key"
```

To share the server with everyone on a project, put a copy of this repository's [`.mcp.json`](../../.mcp.json) in the project root. It uses the sign-in address, so no key goes into the repository.
