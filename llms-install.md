# Installing the Sharek MCP server

These steps are for an AI agent, such as Cline, that adds the Sharek MCP server for a user.

Sharek's MCP server is hosted at `dash.sharek.app`. There is no package to install, nothing to build and no local process to run. You only add a remote server entry to the client's MCP settings. The transport is Streamable HTTP.

The user needs a Sharek account. If they don't have one, send them to [Sharek's plans](https://sharek.app/pricing).

## Option 1: Sign in with Sharek (recommended)

No API key is needed, and none is stored in a file.

1. Open the MCP settings file. In Cline, that is `cline_mcp_settings.json` (MCP Servers panel → **Configure** → **Configure MCP Servers**).
2. Add this entry under `mcpServers`, keeping any servers already there:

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

3. Save the file. Ask the user to click **Authenticate** next to `sharek` in the MCP Servers list. Their browser opens Sharek.
4. The user signs in to Sharek, checks that the page names the organization they want, and presses **Authorize**. The connection then works.

Sign-in to remote servers needs Cline 3.37 or later. Sharek supports dynamic client registration, so there is no client ID or secret to enter. Don't ask the user for an API key in this option.

## Option 2: API key

Use this when the user prefers a key, or when the sign-in can't be completed.

1. Ask the user for their Sharek API key. They find it in Sharek under **Settings → Developers → Sharek API**, on the **API key** card: they press **Reveal**, then **Copy**. Only the organization's admins see the key. If the user doesn't have that tab or card (an account without a plan, or a member who isn't an admin), use Option 1 instead.
2. Add this entry under `mcpServers`, with the key in place of `your-api-key`. Keep the `Bearer ` prefix.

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

3. Don't repeat the key back in the chat, and don't write it to any file other than the MCP settings file. The key acts as the user's whole Sharek organization.

## Check the connection

Call the `integrationList` tool. It returns the channels connected in the user's Sharek organization. An empty list means the connection works but the user hasn't connected a channel yet. The `integrationConnectTool` tool gives them a link to connect one.

## If it fails

- **`Missing Authorization header` or `Invalid API Key or OAuth token`** (API key option): the header is missing, or the key is wrong, incomplete or was rotated. Ask the user to copy the key again.
- **The server stays unauthenticated** (sign-in option): ask the user to click **Authenticate** again and finish the sign-in in the browser.
- **It doesn't connect at all:** check that `"type": "streamableHttp"` is set. Without it, Cline uses the older SSE transport, which these addresses don't serve.

## Other clients

The [README](README.md) has the setup for Claude, Claude Code, ChatGPT, Cursor, VS Code, Windsurf (Devin Desktop), Codex, Amp and other clients. Ready-made files are in [`examples/`](examples/).
