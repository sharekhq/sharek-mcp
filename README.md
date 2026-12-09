<p align="center">
  <img src="assets/logo.png" alt="Sharek" width="120" height="120">
</p>

# Sharek MCP server

Lets Claude Code and other AI agents schedule and publish social media posts to your channels through Sharek.

[Sharek](https://sharek.app) is an AI-powered social media scheduling and publishing platform for creators, teams and businesses. This repository holds the setup guide, ready-made client configurations and the server's [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/app.sharek%2Fsharek/versions/latest) entry.

## Endpoint

Sign in with Sharek (OAuth):

```text
https://dash.sharek.app/mcp-oauth-dynamic
```

API key, sent as `Authorization: Bearer <key>`:

```text
https://dash.sharek.app/mcp
```

Some clients take a URL and nothing else, with no way to set a header. For those, the key can go in the address instead: `https://dash.sharek.app/mcp/<your-api-key>`. That address holds your key in full, so never paste it anywhere shared.

## Transport

Streamable HTTP. Sharek hosts the server, so there is nothing to install or run.

## Authentication

**Sign in with Sharek (OAuth, the default).** Your client opens Sharek in your browser. You sign in, check the organization the page names, and press **Authorize**. Sharek supports dynamic client registration, so there is no client ID to enter, and no key is stored in a file. It works on every Sharek plan, the trial included.

**API key.** Use it for clients that can't sign in, and for scripts and agents that run unattended. The key is in Sharek under **Settings → Developers → Sharek API**. That tab is on every Sharek plan, the trial included, though not on an account without a plan, and only the organization's admins see the key. The key acts as your whole organization, so treat it like a password and keep it out of files you commit.

You need a Sharek account. See [plans](https://sharek.app/pricing).

## Tools

The sign-in address gives your assistant these tools. You never call them by name: your assistant picks them, and often chains several for one request.

**Channels and brands**
- `integrationList`: lists your connected channels.
- `groupList`: lists your brands.
- `integrationConnectTool`: gives you a link to connect a new channel.

**Platform rules**
- `integrationSchema`: reads what a channel type requires before posting, such as length limits and required settings.
- `triggerTool`: looks up ids a channel's settings need, such as a Pinterest board or a Discord channel.

**Posts**
- `integrationSchedulePostTool`: creates posts as drafts, scheduled for a date, or published now, with comments and threads. One call can carry many posts.
- `postsListTool`: lists your posts between two dates.
- `postSettingsTool`: changes the settings of a post that isn't published yet.
- `postAttachmentsTool`: replaces the media of a post that isn't published yet.
- `deletePostTool`: deletes a post.

**Analytics**
- `integrationAnalyticsTool`: reads a channel's analytics.
- `postAnalyticsTool`: reads a published post's analytics.

**Media**
- `uploadFromUrlTool`: brings an image or video from a public URL into your media library.
- `mediaListTool`: lists the media already in your library.
- `uploadWidgetTool`: shows an upload box for files on your device, in clients that show interactive widgets, such as Claude and ChatGPT.
- `uploadWidgetStatusTool`: lists the files uploaded through that box.
- `uploadWidgetTicketTool`: used by the upload box itself, not by your assistant.

**AI images and video**
- `generateImageTool`: generates an image for a post.
- `generateVideoOptions`: lists the ways a video can be generated.
- `videoFunctionTool`: fetches options a video generator needs, such as voices.
- `generateVideoTool`: starts generating a video.
- `videoStatusTool`: checks on a video being generated.

Generating images and video uses the same AI credits as in the Sharek app.

The API key address has all of these tools, plus `ask_sharek`, which puts a question to the Sharek agent. The ChatGPT plugin has its own set, with names like `list_channels` and `schedule_post`. It covers channels, brands, posting rules, posts, AI images and media, but not video, analytics, connecting channels or replacing a post's media.

The [tool reference](https://docs.sharek.app/mcp/tools) describes each tool's inputs and results.

## Example prompts

- "Post 'Our new pricing is live' to X tomorrow at 9am."
- "Post about the launch on LinkedIn, and make an image for it."
- "Post this to X, LinkedIn and Threads at 9am."
- "Announce the release in our Discord."

[More examples](https://docs.sharek.app/mcp/examples) show the tool calls behind each request.

## Privacy

- **Nothing posts on its own.** A post goes out only when you ask your assistant to schedule or publish it. A draft stays in your Sharek calendar until you schedule it. The tools that post or delete are marked as destructive, so clients that ask before running such tools ask you first.
- **One organization.** A sign-in reaches only the organization you chose when you pressed **Authorize**: its channels, posts and media. An API key reaches the organization that owns it.
- **Disconnect** from your client's own list of connectors or MCP servers.
- **Revoke** a client's access in Sharek under **Settings → Apps → Approved apps**. To cut off an API key, rotate it under **Settings → Developers → Sharek API**.

See Sharek's [privacy policy](https://sharek.app/privacy-policy) and [terms of service](https://sharek.app/terms-of-service).

## Connect your client

Each section gives the sign-in version first, then the API key version. Put your key in place of `your-api-key`. Ready-made files are in [`examples/`](examples/).

Admins can also copy most of these blocks from the Sharek app: open **Settings → Developers → Sharek API**, pick your client on the **MCP client configuration** card and press **Copy**.

### Claude (web, desktop and mobile)

Add Sharek as a custom connector with the sign-in address:

```text
https://dash.sharek.app/mcp-oauth-dynamic
```

- **Personal plans:** go to **Customize → Connectors**, select **Add**, then **Add custom connector**. Enter a name and the address, select **Continue**, then **Add**. Select **Connect** to sign in.
- **Team and Enterprise plans:** an Owner opens **Organization settings → Connectors**, selects **Add**, then **Custom** (and **Web** if Claude asks). They enter a name and the address, then select **Add**. Members then find Sharek under **Customize → Connectors** and select **Connect**.

When you select **Connect**, sign in to Sharek and press **Authorize**. If Claude asks for authentication settings, keep the ones it marks **Detected**. For the OAuth client, **Register automatically** works with Sharek.

### Claude Code

Sign in with Sharek:

```bash
claude mcp add sharek --transport http "https://dash.sharek.app/mcp-oauth-dynamic"
```

Then start Claude Code, run `/mcp`, select `sharek` and choose **Authenticate**. You can also run `claude mcp login sharek` in your terminal.

API key:

```bash
claude mcp add --transport http sharek https://dash.sharek.app/mcp --header "Authorization: Bearer your-api-key"
```

To share the server with a project, add it to `.mcp.json` in the project root, like [the one in this repository](.mcp.json).

### ChatGPT

Sharek is in ChatGPT's plugin directory, and installing it needs no address or key:

1. In ChatGPT, open **Plugins** in the sidebar and search for **Sharek**, or open [Sharek in ChatGPT Plugins](https://chatgpt.com/plugins/plugin_asdk_app_6ae8e266b4648191a53587ef68adfccb).
2. Select **Install plugin**. If ChatGPT asks, select **Connect**.
3. When ChatGPT sends you to Sharek, sign in and press **Authorize**.
4. In a chat, type `@` and select Sharek, or just ask.

Your ChatGPT plan, region and workspace decide which plugins you can install. The plugin has its own set of tools (see [Tools](#tools)).

**As a custom MCP server.** If the plugin isn't available to you and your ChatGPT plan allows custom MCP servers, add Sharek by its address instead. This way gets the same tools as the other sign-in clients.

1. Go to **ChatGPT Plugins**, select the plus button, then **Add custom MCP server**.
2. Enter a name, such as Sharek, and paste `https://dash.sharek.app/mcp-oauth-dynamic` as the **Server URL**.
3. Choose **OAuth** for authentication, read the warning, select **I understand and want to continue**, then **Create as a plugin**.
4. Install the plugin from your personal plugins, or from the workspace where you created it.
5. When ChatGPT sends you to Sharek, sign in and press **Authorize**.

### Cursor

Add to `.cursor/mcp.json` in your project root.

Sign in with Sharek:

```json
{
  "mcpServers": {
    "sharek": {
      "url": "https://dash.sharek.app/mcp-oauth-dynamic"
    }
  }
}
```

API key:

```json
{
  "mcpServers": {
    "sharek": {
      "url": "https://dash.sharek.app/mcp",
      "headers": {
        "Authorization": "Bearer your-api-key"
      }
    }
  }
}
```

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json` in your project root.

Sign in with Sharek:

```json
{
  "servers": {
    "sharek": {
      "type": "http",
      "url": "https://dash.sharek.app/mcp-oauth-dynamic"
    }
  }
}
```

API key:

```json
{
  "servers": {
    "sharek": {
      "type": "http",
      "url": "https://dash.sharek.app/mcp",
      "headers": {
        "Authorization": "Bearer your-api-key"
      }
    }
  }
}
```

### Windsurf (Devin Desktop)

Devin Desktop was called Windsurf. Add to `~/.codeium/windsurf/mcp_config.json`, which Devin Desktop imports by default.

Sign in with Sharek:

```json
{
  "mcpServers": {
    "sharek": {
      "serverUrl": "https://dash.sharek.app/mcp-oauth-dynamic"
    }
  }
}
```

API key:

```json
{
  "mcpServers": {
    "sharek": {
      "serverUrl": "https://dash.sharek.app/mcp",
      "headers": {
        "Authorization": "Bearer your-api-key"
      }
    }
  }
}
```

Devin Desktop's own files are `.devin/mcp_config.json` in a project and `~/.config/devin/mcp_config.json` for all your projects. There a server takes `url` with `"transport": "http"`, plus `headers` for a key. If Sharek shows **Needs authentication**, click **Authenticate**.

### Kiro

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=sharek&config=%7B%22url%22%3A%22https%3A%2F%2Fdash.sharek.app%2Fmcp-oauth-dynamic%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

Or add it to `~/.kiro/settings/mcp.json` yourself.

Sign in with Sharek:

```json
{
  "mcpServers": {
    "sharek": {
      "url": "https://dash.sharek.app/mcp-oauth-dynamic"
    }
  }
}
```

Kiro opens your browser the first time it connects. Sign in to Sharek and press **Authorize**.

API key:

```json
{
  "mcpServers": {
    "sharek": {
      "url": "https://dash.sharek.app/mcp",
      "headers": {
        "Authorization": "Bearer your-api-key"
      }
    }
  }
}
```

To keep the key out of the file, write `"Bearer ${SHAREK_API_KEY}"` instead and set that environment variable. Kiro reads it only once you approve it under **Mcp Approved Env Vars** in its settings.

### Codex

Sign in with Sharek: add this to `~/.codex/config.toml`, then run `codex mcp login sharek`.

```toml
[mcp_servers.sharek]
url = "https://dash.sharek.app/mcp-oauth-dynamic"
```

API key:

```toml
[mcp_servers.sharek]
url = "https://dash.sharek.app/mcp"
http_headers = { "Authorization" = "Bearer your-api-key" }
```

To keep the key out of the file, Codex can read it from an environment variable instead: replace the `http_headers` line with `bearer_token_env_var = "SHAREK_API_KEY"`.

### Cline

Cline 3.37 and later can sign in to remote servers. Open the **MCP Servers** panel, go to **Configure**, and select **Configure MCP Servers** to open `cline_mcp_settings.json`.

Sign in with Sharek:

```json
{
  "mcpServers": {
    "sharek": {
      "type": "streamableHttp",
      "url": "https://dash.sharek.app/mcp-oauth-dynamic",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Save the file. Sharek appears in the MCP Servers list with an **Authenticate** button. Click it, sign in to Sharek in your browser and press **Authorize**.

API key:

```json
{
  "mcpServers": {
    "sharek": {
      "type": "streamableHttp",
      "url": "https://dash.sharek.app/mcp",
      "headers": {
        "Authorization": "Bearer your-api-key"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Keep `"type": "streamableHttp"`: without it, Cline uses the older SSE transport.

### Amp

Sign in with Sharek: run this in your terminal.

```bash
amp mcp add sharek https://dash.sharek.app/mcp-oauth-dynamic
```

API key: add to your Amp `settings.json`.

```json
{
  "amp.mcpServers": {
    "sharek": {
      "url": "https://dash.sharek.app/mcp",
      "headers": {
        "Authorization": "Bearer your-api-key"
      }
    }
  }
}
```

### Gemini CLI

Install Sharek as a Gemini CLI extension:

```bash
gemini extensions install https://github.com/sharekhq/sharek-mcp
```

The extension uses the sign-in address. Gemini CLI opens your browser to sign in the first time it connects. If no browser opens, run `/mcp auth sharek` in Gemini CLI.

### Other clients

Any client that supports remote MCP servers over Streamable HTTP can connect:

1. If it can sign in with OAuth, give it `https://dash.sharek.app/mcp-oauth-dynamic`. Sharek supports dynamic client registration, so there is no client ID to enter. Sign-in works for clients that return to your own computer after you press **Authorize**, which covers most desktop apps and command line tools. A client that returns through its own website is refused unless Sharek accepts that website, as it does for Claude, ChatGPT and VS Code.
2. If it can't, give it `https://dash.sharek.app/mcp` with the header `Authorization: Bearer your-api-key`.
3. If it takes only a URL, use `https://dash.sharek.app/mcp/your-api-key`.

The [setup guide](https://docs.sharek.app/mcp/setup) has exact blocks for Gemini CLI, Warp, Hermes, OpenClaw and NanoClaw too.

### Check that it worked

Ask your assistant to list your Sharek channels. A working connection answers with the channels you have connected, by name. The server shows up as **Sharek MCP** (the ChatGPT plugin shows up as **Sharek**).

## Links

- [Setup guide](https://docs.sharek.app/mcp/setup) and [tool reference](https://docs.sharek.app/mcp/tools)
- [sharek.app](https://sharek.app)
- [MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/app.sharek%2Fsharek/versions/latest) (`app.sharek/sharek`)
- [Sharek CLI](https://docs.sharek.app/cli/introduction), for agents that work from a terminal

## Support

For help connecting or using the server, email [support@sharek.app](mailto:support@sharek.app).

## License

The documentation and configuration snippets in this repository are under the [MIT License](LICENSE). Sharek itself is a hosted service with its own [terms](https://sharek.app/terms-of-service).
